[![Colorful city lights through raindrops](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-city-lights-e54345a5ebc8.jpg)](https://unsplash.com/photos/raindrops-on-window-with-city-lights-64tzklnRPf8)

# Database schema: client requests

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema) → Client requests

Organization, member, API-key, and logical-model request attribution.

Each diagram shows its own tables in full. Tables without columns are references to other schema views. See the [overview and notation](https://github.com/Midwess/compallm/wiki/Database-schema#read-the-diagrams) for key and relationship symbols.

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

[Exact constraints and types](https://github.com/Midwess/compallm/wiki/Database-schema-Constraints)
