# Database schema: image usage

[Database schema](Database-schema) · [Constraints and types](Database-schema-Constraints)

Generated-image quantities, billing conditions, and image-rate snapshots.

Each diagram shows its own tables in full. Tables without columns are references to other schema views. See the [overview and notation](Database-schema#read-the-diagrams) for key and relationship symbols.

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


## Related views

- [Identity and membership](Database-schema-Identity-and-membership)
- [Models and routing](Database-schema-Models-and-routing)
- [Client requests](Database-schema-Client-requests)
- [Token usage](Database-schema-Token-usage)
- [Audio usage](Database-schema-Audio-usage)
- [Video usage](Database-schema-Video-usage)

[Full foreign-key mappings, indexes, and enum values](Database-schema-Constraints)
