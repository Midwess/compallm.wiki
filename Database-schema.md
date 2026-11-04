# Database schema

The PostgreSQL 18 schema below converts the repository's [DBML definition](https://github.com/Midwess/compallm/blob/main/dbdiagram.dbml) into Mermaid ER diagrams. It includes all 15 tables, every column, and all 33 foreign-key constraints. It describes the schema design, not the state of a running database. Management, routing, and accounting behavior may remain planned as explained in the feature pages.

## Read the diagrams

`PK` marks primary-key columns, including the composite membership key; `FK` marks columns participating in foreign keys. Relationship ends express required or optional parents and zero-or-more children. A dotted line is non-identifying; a solid line identifies a child through primary-key columns. Column comments retain exact PostgreSQL types and nullability; names such as `numeric_20_8` represent `numeric(20,8)`.

Composite foreign keys are single constraints, not independent references for each column. Their exact column mappings and deletion behavior appear under [Foreign-key constraints](#foreign-key-constraints). Composite uniqueness is listed separately, rather than incorrectly marking each participating column as individually unique.

A membership may have zero or one usage-limit record, shown with an optional-one child end. Optional foreign-key columns on `model_usage` allow attribution without a user, API key, or model. Tables appearing without columns in a detailed diagram are cross-references; their complete definitions appear in another section.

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

## Identity and membership

```mermaid
erDiagram
    direction TB
    users {
        bigint id PK "bigint; required"
        text email "text; required"
        text display_name "text; required"
        user_status status "user_status; required; default active"
        timestamptz email_verified_at "timestamptz; required"
        timestamptz last_login_at "timestamptz; nullable"
    }
    organizations {
        bigint id PK "bigint; required"
        text name "text; required"
        organization_status status "organization_status; required; default active"
    }
    organization_members {
        bigint organization_id PK, FK "bigint; required"
        bigint user_id PK, FK "bigint; required"
        organization_role role "organization_role; required"
        user_status status "user_status; required; default active"
    }
    api_keys {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        bigint user_id FK "bigint; required"
        bytea value "bytea; required"
        text name "text; required"
        timestamptz expires_at "timestamptz; nullable"
        timestamptz revoked_at "timestamptz; nullable"
        timestamptz last_used_at "timestamptz; nullable"
    }
    user_sessions {
        bigint id PK "bigint; required"
        bigint user_id FK "bigint; required"
        bigint organization_id FK "bigint; required"
        timestamptz revoked_at "timestamptz; nullable"
    }
    model_usage_limit {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        bigint user_id FK "bigint; required"
        numeric_24_12 limit_usd "numeric(24,12); required"
        numeric_24_12 current_usage_usd "numeric(24,12); required"
    }
    organizations ||--o{ organization_members : "organization_id"
    users ||--o{ organization_members : "user_id"
    organization_members ||..o{ api_keys : "user_id"
    organizations ||..o{ user_sessions : "organization_id"
    users ||..o{ user_sessions : "user_id"
    organization_members ||..o| model_usage_limit : "user_id"
```

## Models and routing

```mermaid
erDiagram
    direction TB
    providers {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        text name "text; required"
        jsonb connection "jsonb; required"
        jsonb headers "jsonb; required; default {}"
        text credentials "text; required"
    }
    models {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        text name "text; required"
        text service_kind "text; required"
        boolean enabled "boolean; required; default true"
        jsonb capabilities "jsonb; required; default []"
        jsonb limits "jsonb; required; default {}"
        jsonb thinking "jsonb; nullable"
        jsonb pricing "jsonb; required"
    }
    provider_models {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        bigint provider_id FK "bigint; required"
        text name "text; required"
        text service_kind "text; required"
        boolean enabled "boolean; required; default true"
        text protocol "text; required"
        jsonb connection "jsonb; required"
        jsonb headers "jsonb; required; default {}"
        jsonb capabilities "jsonb; required; default []"
        jsonb limits "jsonb; required; default {}"
        jsonb thinking "jsonb; nullable"
        jsonb pricing "jsonb; required"
    }
    model_router {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        bigint model_id FK "bigint; required"
        bigint provider_model_id FK "bigint; required"
        integer priority "integer; required"
        boolean enabled "boolean; required; default true"
    }
    organizations ||..o{ providers : "organization_id"
    organizations ||..o{ models : "organization_id"
    providers ||..o{ provider_models : "provider_id"
    models ||..o{ model_router : "model_id"
    provider_models ||..o{ model_router : "provider_model_id"
```

## Client requests

Each typed provider table references `model_usage` directly. `attempt_id` correlates records for one upstream call; it is not a foreign key or a shared attempt table. Token usage is unique per organization/attempt; audio usage is unique per organization/attempt/direction. Image and video usage can have several rows per attempt.

```mermaid
erDiagram
    direction TB
    model_usage {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        bigint user_id FK "bigint; nullable"
        bigint api_key_id FK "bigint; nullable"
        bigint model_id FK "bigint; nullable"
    }
    organizations ||..o{ model_usage : "organization_id"
    users o|..o{ model_usage : "user_id"
    organization_members o|..o{ model_usage : "user_id"
    api_keys o|..o{ model_usage : "api_key_id"
    api_keys o|..o{ model_usage : "user_id / api_key_id"
    models o|..o{ model_usage : "model_id"
```

## Token usage

```mermaid
erDiagram
    direction TB
    provider_token_usage {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        bigint model_usage_id FK "bigint; required"
        bigint attempt_id "bigint; required"
        bigint model_router_id FK "bigint; required"
        bigint provider_model_id FK "bigint; required"
        bigint provider_id FK "bigint; required"
        text provider_request_id "text; nullable"
        provider_usage_status status "provider_usage_status; required; default in_progress"
        numeric_20_8 input_usd_per_million_tokens "numeric(20,8); nullable"
        numeric_20_8 output_usd_per_million_tokens "numeric(20,8); nullable"
        numeric_20_8 cached_usd_per_million_tokens "numeric(20,8); nullable"
        bigint input_tokens "bigint; nullable"
        bigint cached_input_tokens "bigint; nullable"
        bigint output_tokens "bigint; nullable"
        bigint reasoning_output_tokens "bigint; nullable"
    }
    model_usage ||..o{ provider_token_usage : "model_usage_id"
    model_router ||..o{ provider_token_usage : "provider_model_id / model_router_id"
    provider_models ||..o{ provider_token_usage : "provider_id / provider_model_id"
    providers ||..o{ provider_token_usage : "provider_id"
```

## Image usage

```mermaid
erDiagram
    direction TB
    provider_image_usage {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        bigint model_usage_id FK "bigint; required"
        bigint attempt_id "bigint; required"
        bigint model_router_id FK "bigint; required"
        bigint provider_model_id FK "bigint; required"
        bigint provider_id FK "bigint; required"
        text provider_request_id "text; nullable"
        provider_usage_status status "provider_usage_status; required; default in_progress"
        numeric_20_8 usd_per_image "numeric(20,8); nullable"
        bigint image_count "bigint; nullable"
        jsonb conditions "jsonb; required; default {}"
    }
    model_usage ||..o{ provider_image_usage : "model_usage_id"
    model_router ||..o{ provider_image_usage : "provider_model_id / model_router_id"
    provider_models ||..o{ provider_image_usage : "provider_id / provider_model_id"
    providers ||..o{ provider_image_usage : "provider_id"
```

## Audio usage

```mermaid
erDiagram
    direction TB
    provider_audio_usage {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        bigint model_usage_id FK "bigint; required"
        bigint attempt_id "bigint; required"
        bigint model_router_id FK "bigint; required"
        bigint provider_model_id FK "bigint; required"
        bigint provider_id FK "bigint; required"
        text provider_request_id "text; nullable"
        provider_usage_status status "provider_usage_status; required; default in_progress"
        numeric_20_8 usd_per_second "numeric(20,8); nullable"
        numeric_20_8 usd_per_million_characters "numeric(20,8); nullable"
        usage_direction direction "usage_direction; required"
        numeric_24_9 duration_seconds "numeric(24,9); nullable"
        bigint character_count "bigint; nullable"
    }
    model_usage ||..o{ provider_audio_usage : "model_usage_id"
    model_router ||..o{ provider_audio_usage : "provider_model_id / model_router_id"
    provider_models ||..o{ provider_audio_usage : "provider_id / provider_model_id"
    providers ||..o{ provider_audio_usage : "provider_id"
```

## Video usage

```mermaid
erDiagram
    direction TB
    provider_video_usage {
        bigint id PK "bigint; required"
        bigint organization_id FK "bigint; required"
        bigint model_usage_id FK "bigint; required"
        bigint attempt_id "bigint; required"
        bigint model_router_id FK "bigint; required"
        bigint provider_model_id FK "bigint; required"
        bigint provider_id FK "bigint; required"
        text provider_request_id "text; nullable"
        provider_usage_status status "provider_usage_status; required; default in_progress"
        numeric_20_8 usd_per_second "numeric(20,8); nullable"
        numeric_24_9 duration_seconds "numeric(24,9); nullable"
        jsonb conditions "jsonb; required; default {}"
    }
    model_usage ||..o{ provider_video_usage : "model_usage_id"
    model_router ||..o{ provider_video_usage : "provider_model_id / model_router_id"
    provider_models ||..o{ provider_video_usage : "provider_id / provider_model_id"
    providers ||..o{ provider_video_usage : "provider_id"
```

## Enum values

| PostgreSQL type | Values |
| --- | --- |
| `user_status` | `active`, `disabled` |
| `organization_status` | `active`, `disabled` |
| `organization_role` | `owner`, `admin`, `member` |
| `provider_usage_status` | `in_progress`, `succeeded`, `failed`, `cancelled`, `incomplete` |
| `usage_direction` | `input`, `output` |

## Indexes and uniqueness

The membership primary key is `(organization_id, user_id)`. Other tables use `id` as their primary key. The definitions below retain the DBML indexes, including expression-based email uniqueness and organization-scoped compound keys.

<details>
<summary>users</summary>

```text
`lower(email)` [unique, name: 'users_email_unique']
```

</details>

<details>
<summary>organizations</summary>

Primary key only; no additional indexes declared.

</details>

<details>
<summary>organization_members</summary>

```text
(organization_id, user_id) [pk, name: 'organization_members_pkey']
user_id [name: 'organization_members_user_id_idx']
organization_id [name: 'organization_members_organization_id_idx']
```

</details>

<details>
<summary>api_keys</summary>

```text
value [unique, name: 'api_keys_value_unique']
(organization_id, id) [unique, name: 'api_keys_organization_id_id_unique']
(organization_id, user_id, id) [unique, name: 'api_keys_organization_user_id_unique']
```

</details>

<details>
<summary>user_sessions</summary>

```text
(organization_id, user_id) [name: 'user_sessions_organization_user_idx']
```

</details>

<details>
<summary>providers</summary>

```text
(organization_id, id) [unique, name: 'providers_organization_id_id_unique']
(organization_id, name) [unique, name: 'providers_organization_id_name_unique']
organization_id [name: 'providers_organization_id_index']
```

</details>

<details>
<summary>models</summary>

```text
(organization_id, id) [unique, name: 'models_organization_id_id_unique']
(organization_id, name) [unique, name: 'models_organization_id_name_unique']
```

</details>

<details>
<summary>provider_models</summary>

```text
(organization_id, id) [unique, name: 'provider_models_organization_id_id_unique']
(organization_id, provider_id, id) [unique, name: 'provider_models_organization_provider_id_unique']
(organization_id, provider_id, name, service_kind, protocol) [unique, name: 'provider_models_org_provider_name_service_protocol_unique']
```

</details>

<details>
<summary>model_router</summary>

```text
(organization_id, provider_model_id, id) [unique, name: 'model_router_organization_provider_model_id_unique']
(model_id, provider_model_id) [unique, name: 'model_router_model_id_provider_model_id_unique']
(model_id, priority) [unique, name: 'model_router_model_id_priority_unique']
(provider_model_id, model_id) [name: 'model_router_provider_model_id_model_id_idx']
```

</details>

<details>
<summary>model_usage</summary>

```text
(organization_id, id) [unique, name: 'model_usage_organization_id_id_unique']
(organization_id, user_id, id) [unique, name: 'model_usage_organization_user_id_unique']
(organization_id, api_key_id) [name: 'model_usage_organization_api_key_idx']
(organization_id, model_id) [name: 'model_usage_organization_model_idx']
```

</details>

<details>
<summary>model_usage_limit</summary>

```text
(organization_id, user_id) [unique, name: 'model_usage_limit_organization_user_unique']
```

</details>

<details>
<summary>provider_token_usage</summary>

```text
(organization_id, attempt_id) [unique, name: 'provider_token_usage_attempt_unique']
(organization_id, model_usage_id) [name: 'provider_token_usage_model_usage_idx']
(organization_id, provider_model_id) [name: 'provider_token_usage_provider_model_idx']
(organization_id, model_router_id) [name: 'provider_token_usage_route_idx']
(organization_id, provider_id, provider_request_id) [name: 'provider_token_usage_request_idx']
```

</details>

<details>
<summary>provider_image_usage</summary>

```text
(organization_id, attempt_id) [name: 'provider_image_usage_attempt_idx']
(organization_id, model_usage_id) [name: 'provider_image_usage_model_usage_idx']
(organization_id, provider_model_id) [name: 'provider_image_usage_provider_model_idx']
(organization_id, model_router_id) [name: 'provider_image_usage_route_idx']
(organization_id, provider_id, provider_request_id) [name: 'provider_image_usage_request_idx']
```

</details>

<details>
<summary>provider_audio_usage</summary>

```text
(organization_id, attempt_id, direction) [unique, name: 'provider_audio_usage_attempt_direction_unique']
(organization_id, model_usage_id) [name: 'provider_audio_usage_model_usage_idx']
(organization_id, provider_model_id) [name: 'provider_audio_usage_provider_model_idx']
(organization_id, model_router_id) [name: 'provider_audio_usage_route_idx']
(organization_id, provider_id, provider_request_id) [name: 'provider_audio_usage_request_idx']
```

</details>

<details>
<summary>provider_video_usage</summary>

```text
(organization_id, attempt_id) [name: 'provider_video_usage_attempt_idx']
(organization_id, model_usage_id) [name: 'provider_video_usage_model_usage_idx']
(organization_id, provider_model_id) [name: 'provider_video_usage_provider_model_idx']
(organization_id, model_router_id) [name: 'provider_video_usage_route_idx']
(organization_id, provider_id, provider_request_id) [name: 'provider_video_usage_request_idx']
```

</details>

## Foreign-key constraints

Every relationship uses `ON UPDATE NO ACTION`. `CASCADE` deletes dependent rows; `RESTRICT` prevents deleting referenced rows. These database actions do not authorize application-level deletion.

| Constraint | Referencing columns | Referenced columns | On delete |
| --- | --- | --- | --- |
| `organization_members_organization_id_fkey` | `organization_members (organization_id)` | `organizations (id)` | CASCADE |
| `organization_members_user_id_fkey` | `organization_members (user_id)` | `users (id)` | CASCADE |
| `api_keys_membership_fkey` | `api_keys (organization_id, user_id)` | `organization_members (organization_id, user_id)` | CASCADE |
| `user_sessions_organization_fk` | `user_sessions (organization_id)` | `organizations (id)` | CASCADE |
| `user_sessions_user_fk` | `user_sessions (user_id)` | `users (id)` | CASCADE |
| `providers_organization_id_fkey` | `providers (organization_id)` | `organizations (id)` | CASCADE |
| `models_organization_id_fkey` | `models (organization_id)` | `organizations (id)` | CASCADE |
| `provider_models_provider_scope_fkey` | `provider_models (organization_id, provider_id)` | `providers (organization_id, id)` | CASCADE |
| `model_router_model_scope_fkey` | `model_router (organization_id, model_id)` | `models (organization_id, id)` | CASCADE |
| `model_router_provider_model_scope_fkey` | `model_router (organization_id, provider_model_id)` | `provider_models (organization_id, id)` | CASCADE |
| `model_usage_organization_fkey` | `model_usage (organization_id)` | `organizations (id)` | RESTRICT |
| `model_usage_user_fkey` | `model_usage (user_id)` | `users (id)` | RESTRICT |
| `model_usage_membership_fkey` | `model_usage (organization_id, user_id)` | `organization_members (organization_id, user_id)` | RESTRICT |
| `model_usage_api_key_scope_fkey` | `model_usage (organization_id, api_key_id)` | `api_keys (organization_id, id)` | RESTRICT |
| `model_usage_api_key_owner_fkey` | `model_usage (organization_id, user_id, api_key_id)` | `api_keys (organization_id, user_id, id)` | RESTRICT |
| `model_usage_model_scope_fkey` | `model_usage (organization_id, model_id)` | `models (organization_id, id)` | RESTRICT |
| `model_usage_limit_membership_fkey` | `model_usage_limit (organization_id, user_id)` | `organization_members (organization_id, user_id)` | RESTRICT |
| `provider_token_usage_model_usage_scope_fkey` | `provider_token_usage (organization_id, model_usage_id)` | `model_usage (organization_id, id)` | CASCADE |
| `provider_token_usage_route_scope_fkey` | `provider_token_usage (organization_id, provider_model_id, model_router_id)` | `model_router (organization_id, provider_model_id, id)` | RESTRICT |
| `provider_token_usage_provider_model_scope_fkey` | `provider_token_usage (organization_id, provider_id, provider_model_id)` | `provider_models (organization_id, provider_id, id)` | RESTRICT |
| `provider_token_usage_provider_scope_fkey` | `provider_token_usage (organization_id, provider_id)` | `providers (organization_id, id)` | RESTRICT |
| `provider_image_usage_model_usage_scope_fkey` | `provider_image_usage (organization_id, model_usage_id)` | `model_usage (organization_id, id)` | CASCADE |
| `provider_image_usage_route_scope_fkey` | `provider_image_usage (organization_id, provider_model_id, model_router_id)` | `model_router (organization_id, provider_model_id, id)` | RESTRICT |
| `provider_image_usage_provider_model_scope_fkey` | `provider_image_usage (organization_id, provider_id, provider_model_id)` | `provider_models (organization_id, provider_id, id)` | RESTRICT |
| `provider_image_usage_provider_scope_fkey` | `provider_image_usage (organization_id, provider_id)` | `providers (organization_id, id)` | RESTRICT |
| `provider_audio_usage_model_usage_scope_fkey` | `provider_audio_usage (organization_id, model_usage_id)` | `model_usage (organization_id, id)` | CASCADE |
| `provider_audio_usage_route_scope_fkey` | `provider_audio_usage (organization_id, provider_model_id, model_router_id)` | `model_router (organization_id, provider_model_id, id)` | RESTRICT |
| `provider_audio_usage_provider_model_scope_fkey` | `provider_audio_usage (organization_id, provider_id, provider_model_id)` | `provider_models (organization_id, provider_id, id)` | RESTRICT |
| `provider_audio_usage_provider_scope_fkey` | `provider_audio_usage (organization_id, provider_id)` | `providers (organization_id, id)` | RESTRICT |
| `provider_video_usage_model_usage_scope_fkey` | `provider_video_usage (organization_id, model_usage_id)` | `model_usage (organization_id, id)` | CASCADE |
| `provider_video_usage_route_scope_fkey` | `provider_video_usage (organization_id, provider_model_id, model_router_id)` | `model_router (organization_id, provider_model_id, id)` | RESTRICT |
| `provider_video_usage_provider_model_scope_fkey` | `provider_video_usage (organization_id, provider_id, provider_model_id)` | `provider_models (organization_id, provider_id, id)` | RESTRICT |
| `provider_video_usage_provider_scope_fkey` | `provider_video_usage (organization_id, provider_id)` | `providers (organization_id, id)` | RESTRICT |

## Configuration and integrity

- Primary keys and attempt IDs are positive application-generated Hero snowflake IDs. The schema defines no generic creation/update timestamps, sequences, views, or triggers.
- API keys store SHA-256 digests. Provider credentials store protected recoverable values; encryption format and rotation remain unresolved. Ordinary reads and logs must not expose credentials.
- Logical models and provider models independently own capabilities, limits, thinking, pricing, and enabled state. Provider-model connections are complete configurations. Provider connections have no provider-wide enabled flag.
- JSONB column types alone do not express their full contracts. Core validates typed configuration, supported service/protocol pairs, distinct capability flags, reasoning controls, and exact decimal pricing. See [models and providers](Model-models-and-providers).
- Usage measurements and applicable rates can be null. Unknown is not zero; explicit zero is known zero. Token rates are all present or all null; audio has at most one applicable rate. Cached-input and reasoning-output counts are subsets of known total counts. Exact decimal durations and nonnegative measurements preserve billing precision.
- Correlated usage rows must agree on organization, client request, route, provider, status, and provider request ID. Separate foreign keys do not enforce cross-table agreement. Media deduplication, charging, admission, retention, and reconciliation rules remain unresolved; see [usage accounting](Usage-administration-accounting).

## Related architecture

- [Organization and membership](Organization)
- [Browser sessions](Login-session)
- [API keys](Llm-gateway-api-keys)
- [Model management](Model)
- [Provider management](Provider)
- [Usage and administration](Usage-administration)
