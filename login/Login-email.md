![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Email login

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Login](https://github.com/Midwess/compallm/wiki/Login) → Email login

Queued SMTP delivery and Core signup/signin confirmation are implemented. GraphQL email-code request/confirmation and cookie/Bearer delivery are implemented through the shared authentication boundary. The [login ADR](https://github.com/Midwess/compallm/wiki/Login) defines the shared authentication decisions.

## Flow

Credential delivery follows the [GraphQL operations](https://github.com/Midwess/compallm/wiki/GraphQL-transport). Core identity and SMTP behavior remain implemented.

1. The user enters a valid email address from any domain. There is no organization email-domain allowlist and no password.
2. Before queueing mail, signup checks for an existing normalized email and signin checks for an existing active user. Signup rejects an existing account with EMAIL_REGISTERED (status 409) and a signin link. Signin rejects an unknown email with USER_NOT_FOUND (status 404) and a signup link, or a disabled user with ACCOUNT_DISABLED (status 403). Rejected requests issue no challenge and send no email. Ordinary cookie-based requests explicitly abandon and clear invitation state, including stale invitation cookies. Successful admission sets the encrypted OTP cookie or returns the token according to delivery selection, with lifetime metadata in either mode. Cookie delivery clears the refresh cookie. Queue acceptance does not guarantee delivery; the challenge cannot authorize normal API requests.
3. The browser automatically sends the OTP access cookie; a token-mode client sends `Authorization: Bearer <challenge>`. The user submits only the received code and delivery selection in JSON. The server verifies them before establishing a session. Signup derives a globally unique username from the email local part and leaves full name empty. A collision adds the first domain label, then a number: `alex`, `alex-gmail`, `alex-gmail-2`. The profile page can update username and full name; email remains read-only.
4. Core signup confirmation creates the user; signin confirmation requires an existing active user. Shared middleware verifies the encrypted OTP challenge; the confirmation resolver requires that slot before passing the code to Core. Cookie/token delivery remains a transport concern, with trusted Origin required for cookie writes.
5. Cookie confirmation requires the browser Origin and sets both HttpOnly cookies, returning lifetime metadata. Token mode returns both credentials with `accessLifetime` and `refreshLifetime` in JSON without setting cookies. See [credential delivery](https://github.com/Midwess/compallm/wiki/Login-session#credential-delivery) for security settings and compatibility.

EmailInput.invitation defaults to false. The invitation page explicitly sends true and requires a verified invitation cookie; ordinary requests ignore that cookie. Confirmation selects the invitation flow only when the verified OTP contains an invitation identity and requires the matching cookie again. A bound OTP never falls back to ordinary signup or signin.

The stateless challenge allows reuse until its 10-minute expiry. Single-use enforcement remains unresolved. See the [mailing ADR](https://github.com/Midwess/compallm/wiki/Mailing) for queue limits. Duplicate verification-code recipients are throttled while pending and for the configured cooldown after SMTP acceptance (30 seconds by default). Invitation messages use a separate recipient reservation and cooldown; the GraphQL error carries THROTTLED with status 429 without issuing a replacement challenge.

Signup confirmation repeats the uniqueness check, backed by the database constraint, so a competing registration cannot create a duplicate account. The preflight lookup finishes before mail admission; no transaction is held during email delivery.

## Input normalization and validation

Signup/signin inputs use Validify before calling Core. Email addresses are trimmed, ASCII-lowercased, and validated using `compallm_utils::email::validate_email`; the email library requires a dotted domain such as `example.com` and rejects single-label domains and address literals. Generation exports the same parser policy for browser consumers. Registration prepares the User through the same domain rules; repositories persist that canonical email unchanged. Confirmation trims surrounding code whitespace and requires exactly six ASCII digits. The shared authentication boundary verifies and decrypts the OTP credential from cookie or Bearer; it is not accepted in JSON or normalized. The confirmation resolver rejects missing, expired, or wrong-type credentials with a GraphQL error carrying status 401 before Core effects. A valid OTP access cookie requires no refresh cookie and is never automatically renewed. Delivery remains an enum.

With a valid OTP credential, malformed JSON, unknown body fields (including the legacy `token` field), or invalid field formats fail before persistence is called. Invalid email-code request fields fail before mailing. A well-formed but incorrect code, expired challenge, or invalid signature still fails through Core authentication, mapped to a safe GraphQL error and status 401. Validation errors do not echo emails, codes, or token values. Request adapters and replacement generation must preserve these rules.

Signup, signin, resend, and confirmation-route restoration consume the shared
[Rust-derived contracts](https://github.com/Midwess/compallm/wiki/Portal-validation).
The email adapter preserves the current Rust parser and normalization;
it does not replace email syntax with a browser-specific rule. OTP entry uses
exported length and character constraints, and controllers validate the complete
request before submission. Storybook controllers reuse these contracts offline.
Detailed field-error generation remains deferred; GraphQL errors carry safe operation codes and status for existing inline feedback.

## SMTP configuration

| Environment variable | Required | Development default | Purpose |
| --- | --- | --- | --- |
| `SMTP_HOST` | Yes | `127.0.0.1` | SMTP server hostname |
| `SMTP_PORT` | Yes | `1025` | SMTP server port; local MailDev listens on 1025 |
| `SMTP_USERNAME` | No | None | SMTP authentication username |
| `SMTP_PASSWORD` | No | None | SMTP authentication password |
| `SMTP_FROM_ADDRESS` | Yes | `noreply@compallm.local` | Sender address for login-code messages |
| `SMTP_TLS` | Yes | `none` | `none`, `starttls`, or `tls`; production defaults to `starttls` |
| `SMTP_ENABLED` | No | `true` | Enable the queued SMTP service; disabled by default in production and tests |

Queue and delivery limits are part of the same SMTP settings passed to MailingService:

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `SMTP_CONCURRENCY` | `10` | Joined receive/send loops in one worker |
| `SMTP_QUEUE_CAPACITY` | `1024` | Waiting emails, excluding active sends |
| `SMTP_ADMISSION_TIMEOUT_SECONDS` | `30` | Maximum wait for queue capacity |
| `SMTP_SEND_TIMEOUT_SECONDS` | `60` | Whole SMTP attempt timeout |
| `SMTP_RECIPIENT_COOLDOWN_SECONDS` | `30` | Throttle after successful SMTP acceptance |
| `SMTP_SHUTDOWN_TIMEOUT_SECONDS` | `60` | Maximum shutdown drain time |

SMTP settings are passed directly to the queue and transport libraries without a separate numeric-validation layer. Use positive concurrency and queue capacity; cooldown may be zero to disable the post-send delay. Duplicate recipients are still suppressed while pending.

SMTP credentials are optional only when the server permits unauthenticated delivery. Read secrets from the environment and keep them out of logs and browser responses. Production needs an explicit host and sender before enabling mailing. Local messages appear in MailDev at `http://127.0.0.1:1080` after `docker compose up`.

Debug builds log the normalized recipient and six-digit OTP at debug level after
mail queue admission succeeds. The development logger enables debug output by
default, so `cargo run -p compallm-api -- start` prints the code for local signin
and signup testing. Release builds compile out this log statement. Codes still
require the issued challenge cookie or token and retain normal expiry and delivery
checks.

## Expected outcomes

- A matching, unexpired code establishes a session only after verification succeeds.
- An expired or incorrect code does not establish a session.
- Single-use enforcement is not implemented.
- A valid email is eligible regardless of its domain.
- Admission failure returns no challenge. SMTP failure after admission does not establish a session or automatically retry; the user can request another code after the pending recipient reservation clears.

See [GitHub login](https://github.com/Midwess/compallm/wiki/Login-github) and [GitLab login](https://github.com/Midwess/compallm/wiki/Login-gitlab) for the other login methods, and the [login ADR](https://github.com/Midwess/compallm/wiki/Login) for shared decisions.

## Invited recipients

With an invitation cookie, email-code requests validate the pending invitation and require its normalized recipient. Opening the link sends no OTP. Continue explicitly requests the code, and OTP issuance preserves the invitation cookie. Confirmation revalidates both credentials and invitation state. Invited signup creates default preferences and membership without a personal organization; signin selects the invited organization. Success clears the invitation cookie while replacing OTP with session cookies. Expiry, revocation, consumption, disabled accounts/organizations, or mismatched email fail before acceptance. See [membership invitations](https://github.com/Midwess/compallm/wiki/Organization-members#invitations).

## Passkey-change verification

EmailInput.purpose and EmailCodeInput.purpose default to LOGIN. PASSKEY_CHANGE is supported by emailSigninRequest/Confirm for an already authenticated user. Request requires that user's own email and rejects invitation mode. The signed OTP binds purpose and session and expires after three minutes. Confirmation uses the separate HttpOnly passkey-otp cookie, or X-Passkey-OTP alongside normal Bearer access. It issues only a three-minute passkey-change credential while preserving the current login. Signup inputs require LOGIN; successful signup and invitation confirmation include a grant for optional enrollment. See [passkey management](https://github.com/Midwess/compallm/wiki/Login-passkeys#verification-and-storage) for scope, cookie/token delivery and reuse.
