![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Compallm documentation

Compallm is an organization workspace for using LLMs across providers, governing usage, and building shared knowledge.

## What do you want to do?

| Goal | Start here |
| --- | --- |
| Understand the product | [Product overview](https://github.com/Midwess/compallm/wiki/Product-overview) |
| Deploy and configure Compallm | [Setup guide](https://github.com/Midwess/compallm/wiki/Setup) |
| Understand permission enforcement and versioned sessions | [Permissions and authorization](https://github.com/Midwess/compallm/wiki/Authorization) |
| Understand Cedar decisions and database row filtering | [PostgreSQL row security](https://github.com/Midwess/compallm/wiki/Authorization-row-security) |
| Understand compact Cedar snapshot data | [Policy snapshot](https://github.com/Midwess/compallm/wiki/Authorization-policy-snapshot) |
| Understand code-owned Cedar definitions | [Core schema definitions](https://github.com/Midwess/compallm/wiki/Authorization-core-schema) |
| Find canonical Cedar names and operation meanings | [Naming and vocabulary](https://github.com/Midwess/compallm/wiki/Authorization-cedar-vocabulary) |
| Learn Cedar RBAC semantics and conventions | [Cedar RBAC guide](https://github.com/Midwess/compallm/wiki/Authorization-cedar-rbac-guide) |
| Review role/group schema and query indexes | [Role and group storage](https://github.com/Midwess/compallm/wiki/Authorization-role-storage) |
| Review proposed enterprise permission capabilities | [Capability catalog](https://github.com/Midwess/compallm/wiki/Authorization-capability-catalog) |
| Understand Defuse write durability | [Defuse architecture](https://github.com/Midwess/compallm/wiki/Defuse) |
| Diagnose Defuse flush and commit latency | [Defuse local benchmarks](https://github.com/Midwess/compallm/wiki/Defuse-benchmarks) |
| Understand a feature's behavior and architecture | [Feature guide](https://github.com/Midwess/compallm/wiki/Feature-guide) |
| Understand Router execution and plugins | [SEC execution](https://github.com/Midwess/compallm/wiki/Llm-router-sec) |
| Drive request chunks through ECS stages | [Byte-stream orchestration](https://github.com/Midwess/compallm/wiki/Llm-router-orchestration) |
| Understand body translation and replay boundaries | [Stream adaptation and replay](https://github.com/Midwess/compallm/wiki/Llm-router-stream-adaptation) |
| Translate OpenAI text requests incrementally | [OpenAI request codecs](https://github.com/Midwess/compallm/wiki/Llm-router-openai-request-codecs) |
| Translate compatible Chat tools and reasoning | [Compatible OpenAI requests](https://github.com/Midwess/compallm/wiki/Llm-router-compatible-openai-requests) |
| Translate upstream streaming settings | [Request streaming configuration](https://github.com/Midwess/compallm/wiki/Llm-router-request-streaming) |
| Translate JSON output schemas | [Structured output requests](https://github.com/Midwess/compallm/wiki/Llm-router-structured-output) |
| Translate Anthropic text requests incrementally | [Anthropic request codecs](https://github.com/Midwess/compallm/wiki/Llm-router-anthropic-request-codecs) |
| Retain original request bytes for fallback | [Request replay](https://github.com/Midwess/compallm/wiki/Llm-router-request-replay) |
| Enroll and sign in with passkeys | [Passkeys](https://github.com/Midwess/compallm/wiki/Login-passkeys) |
| Understand browser session state | [Session integration](https://github.com/Midwess/compallm/wiki/Portal-session) |
| Understand form ownership and commit behavior | [Form ownership](https://github.com/Midwess/compallm/wiki/Portal-form) |
| Keep growing collections responsive | [Bounded collection rendering](https://github.com/Midwess/compallm/wiki/Portal-rendering) |
| Share API and UI input rules | [Shared input validation](https://github.com/Midwess/compallm/wiki/Portal-validation) |
| Understand reusable provider defaults | [Provider templates](https://github.com/Midwess/compallm/wiki/Provider-templates) |
| Integrate with the application | [API reference](https://github.com/Midwess/compallm/wiki/API-reference) |
| Design efficient GraphQL contracts and operations | [GraphQL guidelines](https://github.com/Midwess/compallm/wiki/GraphQL-guidelines) |
| Explore tables and relationships | [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema) |

## Read implementation status

This Wiki contains implemented behavior and planned solutions. Read each feature's status and open questions before relying on a capability. Publishing a specification does not mean its feature is complete.

## Follow the work

[Project board and roadmap](https://github.com/orgs/Midwess/projects/7) · [Application code and pull requests](https://github.com/Midwess/compallm) · [Report a documentation issue](https://github.com/Midwess/compallm/issues/new)

The Wiki is the source of truth for product documentation, architecture, setup, and API references. Shared engineering and agent instructions remain in the application repository.
