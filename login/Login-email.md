![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Email login

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Login](https://github.com/Midwess/compallm/wiki/Login) → Email login

Queued SMTP delivery and signup/signin confirmation with cookie or token delivery are implemented; protected APIs support cookie/Bearer authentication and automatic cookie renewal. The [login ADR](https://github.com/Midwess/compallm/wiki/Login) defines the shared authentication decisions.

## Flow

1. The user enters a valid email address from any domain. There is no organization email-domain allowlist and no password.
2. Before queueing mail, signup checks for an existing normalized email and signin checks for an existing active user. Signup rejects an existing account with 409 and a signin link. Signin rejects an unknown email with 404 and a signup link, or a disabled user with 403. Rejected requests issue no challenge, send no email, and leave cookies unchanged. Successful admission sets the encrypted OTP cookie or returns the token according to delivery selection, with lifetime metadata in either mode. Cookie delivery clears the refresh cookie. Queue acceptance does not guarantee delivery; the challenge cannot authorize normal API requests.
3. The browser automatically sends the OTP access cookie; a token-mode client sends `Authorization: Bearer <challenge>`. The user submits only the received code and delivery selection in JSON. The server verifies them before establishing a session. Signup derives the display name from the email; the user can edit it later.
4. Signup confirmation (`POST /api/auth/signup/email/confirmation/otp`) creates the user; signin confirmation (`POST /api/auth/signin/email/confirmation/otp`) requires an existing active user. Both require `RequireToken<EmailOtpAccessToken>` from middleware and accept only `code` and `delivery: "cookie" | "token"` in JSON, defaulting to cookies. Code requests use the corresponding `/signup/email` or `/signin/email` endpoint. Both steps independently choose delivery; the selection is not stored in a token. Cookie mode requires an allowed Origin at both steps.
5. Cookie confirmation requires the browser Origin and sets both HttpOnly cookies, returning lifetime metadata. Token mode returns both credentials with `accessLifetime` and `refreshLifetime` in JSON without setting cookies. See [credential delivery](https://github.com/Midwess/compallm/wiki/Login-session#credential-delivery) for security settings and compatibility.

The stateless challenge allows reuse until its 10-minute expiry. Single-use enforcement remains unresolved. See the [mailing ADR](https://github.com/Midwess/compallm/wiki/Mailing) for queue limits. Duplicate recipients are throttled while pending and for the configured cooldown after SMTP acceptance (30 seconds by default); the API returns 429 without issuing a replacement challenge.

Signup confirmation repeats the uniqueness check, backed by the database constraint, so a competing registration cannot create a duplicate account. The preflight lookup finishes before mail admission; no transaction is held during email delivery.

## Input normalization and validation

Signup and signin requests use Validify during extraction. Email addresses are trimmed, ASCII-lowercased, and validated using `compallm_utils::email::validate_email`; its sibling `validate_email_contract` exports the same parser policy for browser consumers. Registration prepares the User through the same domain rules; repositories persist that canonical email unchanged. Confirmation trims surrounding code whitespace and requires exactly six ASCII digits. The OTP access token, from cookie or Bearer, is verified and decrypted by middleware; it is not accepted in JSON or normalized. Missing, expired, or wrong-type credentials return 401 before the handler. A valid OTP access cookie requires no refresh cookie and is never automatically renewed. Delivery remains an enum.

With a valid OTP credential, malformed JSON, unknown body fields (including the legacy `token` field), or invalid field formats return 400 before persistence is called. Invalid email-code request fields return 400 before mailing. A well-formed but incorrect code, expired challenge, or invalid signature still returns 401 through Core authentication. Validation errors do not echo emails, codes, or token values. Request rules are also described in the generated API guide and TypeScript hover documentation.

Signup, signin, resend, and confirmation-route restoration consume the shared
[Rust-derived contracts](https://github.com/Midwess/compallm/wiki/Portal-validation).
The email adapter preserves the current Rust parser and normalization;
it does not replace email syntax with a browser-specific rule. OTP entry uses
exported length and character constraints, and controllers validate the complete
request before submission. Storybook controllers reuse these contracts offline.
Detailed field-error codes and messages remain deferred; the API error envelope
and existing inline feedback are unchanged.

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

## Expected outcomes

- A matching, unexpired code establishes a session only after verification succeeds.
- An expired or incorrect code does not establish a session.
- Single-use enforcement is not implemented.
- A valid email is eligible regardless of its domain.
- Admission failure returns no challenge. SMTP failure after admission does not establish a session or automatically retry; the user can request another code after the pending recipient reservation clears.

## API reference

- [Request a signup code](https://github.com/Midwess/compallm/wiki/API-POST-api-auth-signup-email).
- [Confirm signup with the code](https://github.com/Midwess/compallm/wiki/API-POST-api-auth-signup-email-confirmation-otp).
- [Request a signin code](https://github.com/Midwess/compallm/wiki/API-POST-api-auth-signin-email).
- [Confirm signin with the code](https://github.com/Midwess/compallm/wiki/API-POST-api-auth-signin-email-confirmation-otp).

See [GitHub login](https://github.com/Midwess/compallm/wiki/Login-github) and [GitLab login](https://github.com/Midwess/compallm/wiki/Login-gitlab) for the other login methods, and the [login ADR](https://github.com/Midwess/compallm/wiki/Login) for shared decisions.
