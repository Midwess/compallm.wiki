# Database schema: models and routing

[Database schema](Database-schema) · [Constraints and types](Database-schema-Constraints)

Provider connections, logical models, provider models, and router bindings.

Each diagram shows its own tables in full. Tables without columns are references to other schema views. See the [overview and notation](Database-schema#read-the-diagrams) for key and relationship symbols.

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


## Related views

- [Identity and membership](Database-schema-Identity-and-membership)
- [Client requests](Database-schema-Client-requests)
- [Token usage](Database-schema-Token-usage)
- [Image usage](Database-schema-Image-usage)
- [Audio usage](Database-schema-Audio-usage)
- [Video usage](Database-schema-Video-usage)

[Full foreign-key mappings, indexes, and enum values](Database-schema-Constraints)
