[![Colorful city lights through raindrops](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-city-lights-e54345a5ebc8.jpg)](https://unsplash.com/photos/raindrops-on-window-with-city-lights-64tzklnRPf8)

# Database schema: token usage

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema) → Token usage

Upstream token measurements and immutable token-rate snapshots.

Each diagram shows its own tables in full. Tables without columns are references to other schema views. See the [overview and notation](https://github.com/Midwess/compallm/wiki/Database-schema#read-the-diagrams) for key and relationship symbols.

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

[Exact constraints and types](https://github.com/Midwess/compallm/wiki/Database-schema-Constraints)
