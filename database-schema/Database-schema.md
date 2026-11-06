![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Database schema

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema)

These PostgreSQL 18 schema views describe the repository's migration definitions,
grouped by domain. The 17 tables include global provider templates and their
model defaults alongside organization-owned application data. They describe the schema design, not the state of a running database. Management, routing, and accounting behavior may remain planned as explained in the feature pages.

## Schema views

| View | Contents |
| --- | --- |
| [Identity and membership](https://github.com/Midwess/compallm/wiki/Database-schema-Identity-and-membership) | Users, organizations, memberships, API keys, sessions, and member usage limits. |
| [Provider templates](https://github.com/Midwess/compallm/wiki/Database-schema-Provider-templates) | Global provider catalog defaults and provider-scoped model templates. |
| [Models and routing](https://github.com/Midwess/compallm/wiki/Database-schema-Models-and-routing) | Provider connections, logical models, provider models, and router bindings. |
| [Client requests](https://github.com/Midwess/compallm/wiki/Database-schema-Client-requests) | Organization, member, API-key, and logical-model request attribution. |
| [Token usage](https://github.com/Midwess/compallm/wiki/Database-schema-Token-usage) | Upstream token measurements and immutable token-rate snapshots. |
| [Image usage](https://github.com/Midwess/compallm/wiki/Database-schema-Image-usage) | Generated-image quantities, billing conditions, and image-rate snapshots. |
| [Audio usage](https://github.com/Midwess/compallm/wiki/Database-schema-Audio-usage) | Input/output audio, duration or character measurements, and applicable rates. |
| [Video usage](https://github.com/Midwess/compallm/wiki/Database-schema-Video-usage) | Video duration, billing conditions, and per-second rate snapshots. |
| [Constraints and types](https://github.com/Midwess/compallm/wiki/Database-schema-Constraints) | Enum values, indexes, all foreign-key column mappings, deletion rules, and integrity requirements. |

## Relationship overview

This overview emphasizes membership, routing, and request ownership. Parallel constraints between the same tables are combined, and redundant usage-to-provider scope edges are omitted here. The detailed diagrams and constraint table retain every foreign key.

```mermaid
erDiagram
    direction TB
    organizations ||--o{ organization_members : "organization_id"
    users ||--o{ organization_members : "user_id"
    organization_members ||..o{ api_keys : "organization_id / user_id"
    organizations ||..o{ user_sessions : "organization_id"
    users ||..o{ user_sessions : "user_id"
    organizations ||..o{ providers : "organization_id"
    organizations ||..o{ models : "organization_id"
    providers ||..o{ provider_models : "organization_id / provider_id"
    models ||..o{ model_router : "organization_id / model_id"
    provider_models ||..o{ model_router : "organization_id / provider_model_id"
    organization_members o|..o{ model_usage : "organization_id / user_id"
    api_keys o|..o{ model_usage : "organization_id / api_key_id"
    models o|..o{ model_usage : "organization_id / model_id"
    organization_members ||..o| model_usage_limit : "organization_id / user_id"
    model_usage ||..o{ provider_token_usage : "organization_id / model_usage_id"
    model_usage ||..o{ provider_image_usage : "organization_id / model_usage_id"
    model_usage ||..o{ provider_audio_usage : "organization_id / model_usage_id"
    model_usage ||..o{ provider_video_usage : "organization_id / model_usage_id"
```

## Read the diagrams

`PK` marks primary-key columns, including the composite membership key; `FK` marks columns participating in foreign keys. Relationship ends express required or optional parents and zero-or-more children. A dotted line is non-identifying; a solid line identifies a child through primary-key columns. Column comments retain exact PostgreSQL types and nullability; names such as `numeric_20_8` represent `numeric(20,8)`.

Composite foreign keys are single constraints, not independent references for each column. Their exact column mappings and deletion behavior appear under [Foreign-key constraints](https://github.com/Midwess/compallm/wiki/Database-schema-Constraints#foreign-key-constraints). Composite uniqueness is listed separately, rather than incorrectly marking each participating column as individually unique.

A membership may have zero or one usage-limit record, shown with an optional-one child end. Optional foreign-key columns on `model_usage` allow attribution without a user, API key, or model. Tables appearing without columns in a detailed diagram are cross-references; their complete definitions appear in another schema view.

## Related architecture

- [Organization and membership](https://github.com/Midwess/compallm/wiki/Organization)
- [Browser sessions](https://github.com/Midwess/compallm/wiki/Login-session)
- [API keys](https://github.com/Midwess/compallm/wiki/Llm-gateway-api-keys)
- [Model management](https://github.com/Midwess/compallm/wiki/Model)
- [Provider management](https://github.com/Midwess/compallm/wiki/Provider)
- [Usage and administration](https://github.com/Midwess/compallm/wiki/Usage-administration)
