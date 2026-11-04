# Compallm documentation

Compallm helps individuals and teams use LLMs across providers, govern usage, and build shared knowledge in an organization workspace.

This Wiki is the source of truth for product documentation, feature architecture,
business rules, setup guides, and API references. The application repository owns
code, generated client contracts, and shared agent instructions. Documentation
changes are maintained here rather than in a repository documentation folder.

## Start here

- [Product overview](Product-overview)
- [Deployment and configuration](Setup)
- [Public API reference](API-reference)
- [Database schema](Database-schema)
- [Task board and roadmap](https://github.com/orgs/Midwess/projects/7)
- [Application code and pull requests](https://github.com/Midwess/compallm)

## Features

Each feature's architecture page owns its decisions and open questions. Focused pages describe behavior, contracts, and configuration. Published documentation includes planned work; consult each page's implementation status before relying on a capability.

### [Login](Login)

- [Architecture and open questions](Login)
- [Email login](Login-email)
- [GitHub login](Login-github)
- [GitLab login](Login-gitlab)
- [Authentication page integration](Login-interface)
- [Browser sessions](Login-session)

### [Mailing](Mailing)

- [Architecture and open questions](Mailing)

### [Organization](Organization)

- [Architecture and open questions](Organization)
- [Membership administration](Organization-members)
- [Organization settings](Organization-settings)

### [Models](Model)

- [Architecture and open questions](Model)
- [Models and model providers](Model-models-and-providers)

### [Providers](Provider)

- [Architecture and open questions](Provider)
- [Provider creation API contract](Provider-api-contract)
- [Managing LLM providers](Provider-management)

### [LLM Router](Llm-router)

- [Architecture and open questions](Llm-router)
- [Custom model routing](Llm-router-custom-model)

### [LLM Gateway](Llm-gateway)

- [Architecture and open questions](Llm-gateway)
- [API keys](Llm-gateway-api-keys)
- [Usage and spend limits](Llm-gateway-member-limits)

### [LLM Chat](Llm-chat)

- [Architecture and open questions](Llm-chat)

### [Interactive UI](Interactive-ui)

- [Architecture and open questions](Interactive-ui)

### [Plugins](Plugins)

- [Architecture and open questions](Plugins)

### [Notebook](Notebook)

- [Architecture and open questions](Notebook)

### [Usage and administration](Usage-administration)

- [Architecture and open questions](Usage-administration)
- [Usage accounting](Usage-administration-accounting)

### [Portal](Portal)

- [Architecture and open questions](Portal)
- [Account settings](Portal-account)
- [Provider configuration](Portal-add-provider)
- [Component library](Portal-components)
- [URL state and controller scope](Portal-url-state)

## API reference

The endpoint guides are generated from Rust/OpenAPI. Their request, response, and authentication descriptions are preserved here; Wiki publication changes navigation links only. Rust/OpenAPI remains the source for API documentation and generated TypeScript JSDoc.

- [POST /api/auth/signout](API-POST-api-auth-signout)
- [GET /api/auth/me](API-GET-api-auth-me)
- [POST /api/auth/signin/email](API-POST-api-auth-signin-email)
- [POST /api/auth/signin/email/confirmation/otp](API-POST-api-auth-signin-email-confirmation-otp)
- [POST /api/auth/signup/email](API-POST-api-auth-signup-email)
- [POST /api/auth/signup/email/confirmation/otp](API-POST-api-auth-signup-email-confirmation-otp)
