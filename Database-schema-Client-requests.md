# Database schema: client requests

[Database schema](Database-schema) · [Constraints and types](Database-schema-Constraints)

Organization, member, API-key, and logical-model request attribution.

Each diagram shows its own tables in full. Tables without columns are references to other schema views. See the [overview and notation](Database-schema#read-the-diagrams) for key and relationship symbols.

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


## Related views

- [Identity and membership](Database-schema-Identity-and-membership)
- [Models and routing](Database-schema-Models-and-routing)
- [Token usage](Database-schema-Token-usage)
- [Image usage](Database-schema-Image-usage)
- [Audio usage](Database-schema-Audio-usage)
- [Video usage](Database-schema-Video-usage)

[Full foreign-key mappings, indexes, and enum values](Database-schema-Constraints)
