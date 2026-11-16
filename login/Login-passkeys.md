# Passkeys

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Login](https://github.com/Midwess/compallm/wiki/Login) → Passkeys

Decision: accepted. Core services, GraphQL operations and Portal integration are implemented. Deployment requires the passkey migrations. PostgreSQL upgrade and local HTTP/Portal flows are verified with a browser virtual authenticator; real-device verification remains pending.

## Signin and enrollment

Login offers Continue with email and Continue with passkey. Email opens address entry and the existing OTP flow. Passkey immediately starts a discoverable WebAuthn ceremony without email or an account-specific credential list. The browser/password manager offers credentials available for this RP, including connected authenticators. Account labels originate from the email/name stored during enrollment, not an anonymous server account directory. The site identifies a candidate through the returned credential ID and opaque UUID user handle, then verifies the assertion before creating a session.

While the device prompt is open, the button reads Waiting for passkey. Cancellation, timeout and safe failures appear beneath it. Email remains an explicit alternative; no failure sends OTP automatically. Confirmed or uncertain signin retries identity restoration before another ceremony. Older credentials remain stored; nondiscoverable credentials require OTP recovery and enrollment of a discoverable passkey.

Signup verifies email and creates the account/session first. A separate Enhance your security step offers Passkey and Skip before onboarding. Every invitation OTP confirmation also reaches this step, including existing accounts. Reload bypasses the optional offer.

New passkey opens device enrollment first. After native verification, the browser holds its response in memory and asks for a name. Save submits name and response together; server verification and persistence happen then. Cancel creates no site credential. The authenticator may retain a credential created before cancellation. Expired challenges require device verification again while preserving the name draft. Names are trimmed, 1–64 characters; an account supports 20 passkeys.

Settings supports inline Rename with Save/Cancel, explicit revoke confirmation and success feedback. Renaming requires current user ownership and a passkey-change grant; it changes only the label. A current-session label is derived from Session.passkey, backed by the latest credential-specific verification evidence. Native duplicate-registration rejection explains that the account already has a passkey on that device; the user can choose another device or password manager. Removing the final passkey remains permitted because verified email login is available. Removal preserves sessions and clears deleted credential references.

## Verification and storage

Use webauthn-rs and its core verification library. A narrow core adapter generates modal discoverable authentication and resident-key-required registration with user verification required, no attestation requirement, synchronized authenticator support and exact RP/origin checks. Authentication and registration state remain server-side. Cryptographic verification stays in the library. A stable random UUID user handle is initialized under a user-row lock. Serialized library credentials are authoritative; credential IDs are globally unique and ownership comes through user_identities. No private keys or independent counter/key copies are stored.

Anonymous authentication state has no account binding. Completion requires a matching credential ID/user handle, reloads ownership after acquiring the user lock, verifies current credential state and account/membership availability, and commits counter updates, evidence, single-use challenge consumption and session creation atomically. No account list is returned by discovery.

Adding, renaming and removing passkeys requires a normal authenticated session plus a signed PASSKEY_CHANGE token valid for 180 seconds. Core verifies its signature, distinct token type, expiry, user ID and session ID locally, without a database or compression-dictionary lookup. Normal session freshness, account availability, credential ownership and persistence checks still apply. Session evidence timestamps describe verification history and credential attribution; they do not authorize management.

Email and passkey authentication accept purpose LOGIN (the default) or PASSKEY_CHANGE. The latter requires an existing authenticated session and binds the challenge to that user/session and purpose. Confirmation verifies fresh proof and returns only the restricted grant, without creating a session or replacing access/refresh credentials. A LOGIN challenge cannot be confirmed as PASSKEY_CHANGE, and management proof cannot sign in. Signup and every invitation OTP confirmation attach the grant to the newly established session for optional enrollment. Ordinary signin and refresh do not issue it. Enrollment itself does not renew it.

Cookie delivery uses a separate HttpOnly, SameSite=Lax, Path=/ passkey-change cookie, with Secure and __Host naming in secure deployments. Email management proof uses a separate passkey-otp cookie. Token delivery returns passkeyChangeToken and passkeyChangeLifetime; clients retain normal Bearer access and supply X-Passkey-Change for management or X-Passkey-OTP for email management confirmation. Grant-only results have null access/refresh tokens and lifetimes. The restricted token cannot authorize ordinary APIs or refresh. It can be reused for passkey changes until expiry; there is no grant revocation row or single-use enforcement. Signout clears browser grants, and a revoked normal session cannot use them. Expiry during enrollment requires fresh verification before Save.

Management email challenges reuse normal email admission/throttling and stateless OTP verification with a three-minute lifetime. They remain reusable until expiry; attempt counting and single-use OTP enforcement are not implemented. WebAuthn challenges remain server-side, single-use and valid for five minutes. Email delivery stays outside transactions.

The migration adds users.webauthn_user_handle, user_identities, webauthn_credentials, webauthn_challenges and session_authentication_methods, with nullable passkey_id evidence added by the forward session-passkey-evidence migration. Business timestamps use exact Unix-second BIGINT values. Existing users receive email identities; old sessions receive no fabricated evidence. An identity-deletion trigger removes its credential atomically, including account cascades. Cleanup processes up to 1,000 expired challenges/orphans per minute. All ceremony tokens have purpose-separated signatures and five-minute expiry, checked against persisted state; they never grant ordinary API access.

## API and configuration

POST /api/graphql exposes passkeys; passkeyRegistrationStart without name; passkeyRegistrationFinish(input, name); passkeyAuthenticationStart(purpose: LOGIN); passkeyAuthenticationFinish(input); emailSigninRequest/Confirm with input.purpose; passkeyUpdate(id, input: {name}); and passkeyRemove(id). Shared Payload/Collection outputs and safe native errors apply. Session.passkey is a nullable relationship available only for the verified current session. The former emailAuthenticationMethods query is removed.

Rust owns typed base64url WebAuthn envelopes and name validation; Genql supplies consumer types. Credential summaries contain id, credentialId, name, registeredAt and lastUsedAt. Names/credential IDs grant no authority. Ceremony tokens and pending responses stay outside URLs, persistent browser storage and logs. Uncertain enrollment/removal is reconciled by explicit reads before retry; unchanged records and drafts are retained.

Configure PASSKEY_RP_ID and exact PASSKEY_ORIGIN; production requires HTTPS. Development defaults to localhost and http://localhost:3000; override origin for the actual port. Blank production values disable WebAuthn while preserving email login. Apply migrations only with separate authorization. Conditional autofill, Google/SSO, passkey-only signup and broader session/application-grant management remain separate work.

## Database upgrades

Databases that already applied m20261116_000042_passkeys must also apply m20261116_000043_session_passkey_evidence before using the updated API. The forward migration adds nullable session_authentication_methods.passkey_id and its credential foreign key, preserving existing evidence and clearing the reference when a credential is deleted. It also accepts databases whose earlier passkey migration already included this column. Changing an applied migration file does not upgrade a database.

Without this column, OTP session evidence writes and passkey/session relationship reads fail. Apply pending migrations before deploying the matching API binary. Passkey persistence failures return SERVICE_UNAVAILABLE through the safe authentication error contract. CI exercises an earlier schema, runs the forward upgrade, and verifies evidence writes and passkey reads afterward in a disposable database.
