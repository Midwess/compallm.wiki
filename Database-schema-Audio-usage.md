# Database schema: audio usage

[Database schema](Database-schema) · [Constraints and types](Database-schema-Constraints)

Input/output audio, duration or character measurements, and applicable rates.

Each diagram shows its own tables in full. Tables without columns are references to other schema views. See the [overview and notation](Database-schema#read-the-diagrams) for key and relationship symbols.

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


## Related views

- [Identity and membership](Database-schema-Identity-and-membership)
- [Models and routing](Database-schema-Models-and-routing)
- [Client requests](Database-schema-Client-requests)
- [Token usage](Database-schema-Token-usage)
- [Image usage](Database-schema-Image-usage)
- [Video usage](Database-schema-Video-usage)

[Full foreign-key mappings, indexes, and enum values](Database-schema-Constraints)
