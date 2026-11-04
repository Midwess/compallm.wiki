[![Colorful city lights through raindrops](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-city-lights-e54345a5ebc8.jpg)](https://unsplash.com/photos/raindrops-on-window-with-city-lights-64tzklnRPf8)

# Database schema: models and routing

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema) → Models and routing

Provider connections, logical models, provider models, and router bindings.

Each diagram shows its own tables in full. Tables without columns are references to other schema views. See the [overview and notation](https://github.com/Midwess/compallm/wiki/Database-schema#read-the-diagrams) for key and relationship symbols.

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

[Exact constraints and types](https://github.com/Midwess/compallm/wiki/Database-schema-Constraints)
