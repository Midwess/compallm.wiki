![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Database schema: constraints and types

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema) → Constraints and types

Exact enum values, indexes, and all 34 foreign-key mappings complement the individual table diagrams.

## Enum values

| PostgreSQL type | Values |
| --- | --- |
| `user_status` | `active`, `disabled` |
| `organization_status` | `active`, `disabled` |
| `organization_role` | `owner`, `admin`, `member` |
| `provider_usage_status` | `in_progress`, `succeeded`, `failed`, `cancelled`, `incomplete` |
| `usage_direction` | `input`, `output` |

## Indexes and uniqueness

The membership primary key is `(organization_id, user_id)`. Global model templates
use `(provider_template_id, id)`; other tables use `id`. Template IDs are stable
text keys; application-owned IDs remain numeric. The definitions below retain
expression-based email uniqueness and organization-scoped compound keys.
See [template columns](https://github.com/Midwess/compallm/wiki/Database-schema-Provider-templates).

<details>
<summary>users</summary>

```text
`lower(email)` [unique, name: 'users_email_unique']
username [unique, name: 'users_username_unique']; required; check username = lower(username)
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

<details>
<summary>provider_templates and provider_model_templates</summary>

`provider_templates` uses primary key `id`. `provider_model_templates` uses primary
key `(provider_template_id, id)`; its leading column indexes provider-detail reads.
Neither table has ownership keys or extra indexes.

</details>

## Foreign-key constraints

Every relationship uses `ON UPDATE NO ACTION`. `CASCADE` deletes dependent rows; `RESTRICT` prevents deleting referenced rows. These database actions do not authorize application-level deletion.

| Constraint | Referencing columns | Referenced columns | On delete |
| --- | --- | --- | --- |
| `provider_model_templates_provider_template_id_fkey` | `provider_model_templates (provider_template_id)` | `provider_templates (id)` | CASCADE |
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

- Organization-owned primary keys and attempt IDs are positive application-generated Hero snowflake IDs. Global templates use stable text IDs and have no owner. The schema defines no generic creation/update timestamps, sequences, views, or triggers.
- API keys store SHA-256 digests. Provider credentials store protected recoverable values; encryption format and rotation remain unresolved. Ordinary reads and logs must not expose credentials.
- Logical models and provider models independently own capabilities, limits, thinking, pricing, and enabled state. Provider-model connections are complete configurations. Provider connections have no provider-wide enabled flag.
- JSONB column types alone do not express their full contracts. Core validates typed configuration, supported service/protocol pairs, distinct capability flags, reasoning controls, and exact decimal pricing. See [models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers).
- Usage measurements and applicable rates can be null. Unknown is not zero; explicit zero is known zero. Token rates are all present or all null; audio has at most one applicable rate. Cached-input and reasoning-output counts are subsets of known total counts. Exact decimal durations and nonnegative measurements preserve billing precision.
- Correlated usage rows must agree on organization, client request, route, provider, status, and provider request ID. Separate foreign keys do not enforce cross-table agreement. Media deduplication, charging, admission, retention, and reconciliation rules remain unresolved; see [usage accounting](https://github.com/Midwess/compallm/wiki/Usage-administration-accounting).

## Related architecture

- [Organization and membership](https://github.com/Midwess/compallm/wiki/Organization)
- [Browser sessions](https://github.com/Midwess/compallm/wiki/Login-session)
- [API keys](https://github.com/Midwess/compallm/wiki/Llm-gateway-api-keys)
- [Model management](https://github.com/Midwess/compallm/wiki/Model)
- [Provider management](https://github.com/Midwess/compallm/wiki/Provider)
- [Usage and administration](https://github.com/Midwess/compallm/wiki/Usage-administration)
