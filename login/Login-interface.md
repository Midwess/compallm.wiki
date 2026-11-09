# Authentication page integration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Login](https://github.com/Midwess/compallm/wiki/Login) → Authentication page integration

`SignupPage` and `SigninPage` consume one root `AuthControllerContext`. The library owns reusable components and vanilla Zustand store factories; Portal owns network integration, navigation, and operation state. Components do not call APIs or create another authentication provider.

During transport cleanup, Portal renders these pages and retains editable form state, but code requests, confirmation, signout, and identity restoration report unavailable transport. They perform no network calls and never simulate success. Protected routes require verified identity. Offline Storybook controllers remain isolated examples and never send email or persist credentials.

The replacement integration must preserve admission-before-confirmation, distinct signup/signin behavior, canonical Rust-derived email/OTP validation, resend timing from server metadata, and cancellation of superseded work. Failed operations preserve user input and permit explicit retry; confirmation retries must not recreate an already committed session. Cookie-mode secrets remain outside JavaScript and persistent storage.

Controllers expose granular state and methods for changing email/code, requesting or resending codes, retrying, returning to email entry, checking identity, and signing out. Constructors have no request/timer side effects. Timers and subscriptions are disposed when their owner stops. Navigation callbacks preserve native modified-click behavior.

Authentication failures use safe server messages with sanitized links/inline markup. Failed identity restoration remains recoverable; it must not silently become successful signout. The exact GraphQL operation and error contracts remain planned in [application API](https://github.com/Midwess/compallm/wiki/API-reference).

See [email login](https://github.com/Midwess/compallm/wiki/Login-email), [browser sessions](https://github.com/Midwess/compallm/wiki/Login-session), and [shared input validation](https://github.com/Midwess/compallm/wiki/Portal-validation) for domain and credential rules.
