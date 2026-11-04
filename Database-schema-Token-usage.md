# Database schema: token usage

[Database schema](Database-schema) · [Constraints and types](Database-schema-Constraints)

Upstream token measurements and immutable token-rate snapshots.

Each diagram shows its own tables in full. Tables without columns are references to other schema views. See the [overview and notation](Database-schema#read-the-diagrams) for key and relationship symbols.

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


## Related views

- [Identity and membership](Database-schema-Identity-and-membership)
- [Models and routing](Database-schema-Models-and-routing)
- [Client requests](Database-schema-Client-requests)
- [Image usage](Database-schema-Image-usage)
- [Audio usage](Database-schema-Audio-usage)
- [Video usage](Database-schema-Video-usage)

[Full foreign-key mappings, indexes, and enum values](Database-schema-Constraints)
