# Authentication page integration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Login](https://github.com/Midwess/compallm/wiki/Login) → Authentication page integration

`SignupPage` and `SigninPage` consume one root `AuthControllerContext`. The library owns reusable components and vanilla Zustand store factories; Portal owns network integration, navigation, and operation state. Components do not call APIs or create another authentication provider.

Portal connects these pages to the generated GraphQL client for code requests, confirmation, signout, and identity restoration. Form owns editable values while the root controller owns authenticated workflow state. Protected routes require verified identity. Offline Storybook controllers remain isolated examples and never send email or persist credentials.

The integration preserves admission-before-confirmation, distinct signup/signin behavior, canonical Rust-derived email/OTP validation, resend timing from server metadata, and cancellation of superseded work. Failed operations preserve user input and permit explicit retry; confirmation retries must not recreate an already committed session. Cookie-mode secrets remain outside JavaScript and persistent storage.

Form owns editable email and code values. Controllers accept an explicit email for code requests and an explicit code for verification; they retain challenge identity, resend timing, session state, and navigation. The email Form is button-only, and the code Form commits after a complete valid OTP. Retry is explicit and preserves the already-confirmed-session guard. See [Form ownership](https://github.com/Midwess/compallm/wiki/Portal-form). Constructors have no request/timer side effects. Timers and subscriptions are disposed when their owner stops. Navigation callbacks preserve native modified-click behavior.

Authentication API failures appear in error toasts using safe server messages with sanitized links/inline markup. Generated field validation appears beside the email or code control. Failed identity restoration remains recoverable; it must not silently become successful signout. The GraphQL operation and error contracts are defined in [application API](https://github.com/Midwess/compallm/wiki/API-reference).

See [email login](https://github.com/Midwess/compallm/wiki/Login-email), [browser sessions](https://github.com/Midwess/compallm/wiki/Login-session), and [shared input validation](https://github.com/Midwess/compallm/wiki/Portal-validation) for domain and credential rules.
