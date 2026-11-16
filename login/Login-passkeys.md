# Passkeys

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Login](https://github.com/Midwess/compallm/wiki/Login) → Passkeys

Decision: accepted. Core services, GraphQL operations and Portal integration are implemented. Deployment requires the passkey migration. Live PostgreSQL verification remains pending.

## Flow

Signup verifies email with OTP and creates the account/session first. A separate Enhance your security step then offers Passkey and Skip for now before existing onboarding. Every invitation OTP confirmation also reaches this step, including existing accounts. Enrollment success or Skip continues; cancellation/failure leaves Retry and Skip available. Reload bypasses the optional step. Normal signin never presents this enrollment offer.

Signin asks for email first. Accounts with passkeys receive a browser passkey prompt and an explicit Use email code instead alternative. Other accounts use existing OTP. Cancelling or failing passkey verification sends no email automatically. Method discovery intentionally reveals the preferred authentication method before authentication, retaining existing unknown/disabled-account errors.

Settings lists the current user's passkeys and supports adding/removing them. Names are trimmed, 1–64 characters; an account can hold 20 credentials. Removing the last passkey is permitted because verified email remains available. Removing a credential preserves existing login sessions.

## Verification and ownership

Use webauthn-rs Passkey APIs with user verification required and account-bound authentication. A stable random UUID user handle is initialized before enrollment. Serialized library credentials are the authoritative verification representation; credential IDs are globally unique. Each passkey belongs to one user through user_identities. No private keys or independent counter/key copies are stored.

Adding/removing requires OTP or passkey verification in the current session within five minutes. Signup, invitation confirmation and signin record evidence. Refresh never advances evidence. Existing sessions without evidence reauthenticate. Dedicated email reauthentication preserves login cookies, uses a session-bound single-use five-minute challenge and permits five incorrect code attempts. Existing mail admission/resend throttling applies.

WebAuthn challenge state stays server-side, expires after five minutes, and is bound to its purpose and relevant user/session. A distinct signed ceremony token never grants ordinary API access. Successful challenge consumption and dependent writes commit together. PostgreSQL guards duplicate enrollment, repeated completion, credential-update/removal races and orphan cleanup. Core rechecks active user, session and membership before effects. Email delivery runs outside transactions; renewal remains read-only.

## API

POST /api/graphql exposes flat emailAuthenticationMethods(email), passkeys, passkeyRegistrationStart/Finish, passkeyAuthenticationStart/Finish, passkeyReauthenticationStart/Finish, emailReauthenticationRequest/Confirm and passkeyRemove(id). Operations use shared Payload/Collection outputs and safe native errors. Listing returns a complete bounded collection ordered by registration time and ID. Registration returns the new summary; removal returns its ID. Authentication returns existing credential-delivery results.

Rust owns typed WebAuthn envelopes, binary base64url fields and validation. Genql supplies Portal types. Ceremony tokens stay in request bodies and memory, outside URLs, logs and persistent browser storage. Portal cancels obsolete work, ignores late results, preserves drafts and never automatically replays authentication, invitation acceptance or uncertain writes.

Configure `PASSKEY_RP_ID` and `PASSKEY_ORIGIN` explicitly; production requires HTTPS. Development defaults to RP ID `localhost` and origin `http://localhost:3000`. Browse through that exact origin, or override it for the actual API port. An origin includes scheme and port; the RP ID is the hostname without either. Empty production values leave WebAuthn unavailable while email login remains supported. Passkey-only signup, username-free discovery/autofill, OAuth, application grants and broader session management are deferred.

## Acceptance

Verify signup and all invitation flows, Add/Skip/reload, OTP fallback, native cancellation and unsupported browsers. Cover expiry/replay, purpose/origin/RP/user-verification failures, foreign ownership, disabled users, revoked sessions and concurrent completion/removal. Denied business operations create no credentials or sessions. Apply migrations only with separate authorization.

## Persistence and operation results

The migration adds users.webauthn_user_handle (nullable unique UUID), user_identities, webauthn_credentials, webauthn_challenges and session_authentication_methods. V1 stores email/passkey identity providers only; external-provider contracts remain deferred. Business timestamps are exact Unix-second BIGINT values. Existing users receive email identities, while old sessions receive no fabricated verification evidence. An identity-deletion trigger removes its credential in the same transaction, including account cascades. A once-per-minute cleanup removes up to 1,000 expired challenges and orphan credentials per batch.

Authenticated passkey summaries include ID, credentialId, name, registeredAt and nullable lastUsedAt. credentialId is base64url verification metadata used to reconcile enrollment after a lost response. It grants no authority. Query.emailAuthenticationMethods returns Payload<Boolean>: true means prefer passkey, false means OTP. Passkey options contain typed challenge, RP/user, algorithms, descriptors and user-verification fields. Finish inputs carry token, id/rawId, clientDataJson and either attestationObject/transports or authenticatorData/signature/userHandle. Authentication supports existing COOKIE/TOKEN delivery; Portal uses COOKIE.

Sensitive management returns REAUTHENTICATION_REQUIRED when current-session evidence is missing or older than five minutes. PASSKEY_INVALID indicates failed verification; PASSKEY_CONFLICT indicates an existing credential; PASSKEY_LIMIT enforces 20 credentials; PASSKEY_UNAVAILABLE indicates missing configuration. Other errors retain the existing authentication contract. A lost enrollment/removal response is reconciled by an explicit read before retry. A confirmed or uncertain signin retries identity restoration before another ceremony.
