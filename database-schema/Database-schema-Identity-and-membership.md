[![Colorful city lights through raindrops](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-city-lights-e54345a5ebc8.jpg)](https://unsplash.com/photos/raindrops-on-window-with-city-lights-64tzklnRPf8)

# Database schema: identity and membership

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema) → Identity and membership

Users, organizations, memberships, API keys, sessions, and member usage limits.

Each diagram shows its own tables in full. Tables without columns are references to other schema views. See the [overview and notation](https://github.com/Midwess/compallm/wiki/Database-schema#read-the-diagrams) for key and relationship symbols.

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

[Exact constraints and types](https://github.com/Midwess/compallm/wiki/Database-schema-Constraints)
