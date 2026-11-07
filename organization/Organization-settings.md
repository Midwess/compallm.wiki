# Organization settings

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Organization](https://github.com/Midwess/compallm/wiki/Organization) → Organization settings

Decision: accepted. Implementation: planned.

## Storage

Organization identity stays in `organizations`. Retain `id BIGINT PRIMARY KEY`, `name TEXT` and the existing status enum. Add `slug TEXT UNIQUE NOT NULL`, `logo_url TEXT NULL` and `revision BIGINT NOT NULL DEFAULT 1 CHECK (revision > 0)`. Names are trimmed and nonempty. The slug is the canonical URL identifier; changing the name does not implicitly change it. Logo URLs are stable absolute delivery URLs without upload signatures. Status changes remain lifecycle operations, not ordinary settings edits.

Add `organization_settings` with `organization_id BIGINT PRIMARY KEY REFERENCES organizations(id) ON DELETE CASCADE`, non-null JSONB columns `reporting`, `welcome`, `announcements` and `navigation`, and `revision BIGINT NOT NULL DEFAULT 1 CHECK (revision > 0)`. Each JSONB column must be an object matching its Rust schema. Use Rust-defined field defaults; concrete initialization values must be specified before migration implementation. No generic creation/update timestamps are added. Deployment region is read-only deployment configuration, not an editable organization column.

## Shared JSONB schemas

Reuse preference schemas from [account settings](https://github.com/Midwess/compallm/wiki/Portal-account#preference-storage-and-contracts) when semantics and validation match. `navigation` reuses `HomeDestination` and the applicable navigation schema. `reporting` composes reusable `FiscalCalendar` with a typed fiscal start month. `welcome` and `announcements` compose reusable `MessageContent` (enabled state and text), retaining their own delivery/publication rules. Reuse `Visual`, `ColorPalette` and `Font` for actual shared presentation fields when needed; do not introduce unused styling configuration or one generic object filled with optional fields.

Rust owns named types, defaults, normalization, validation and domain invariants. Rust/OpenAPI exports shared named schemas and constraints into the API/TypeScript contract, retaining JSDoc. Portal consumes these generated types rather than repeating models or rules. PostgreSQL owns JSONB serialization, conversions, queries and concurrency guards.

## API and responsibilities

APIs address stable organization IDs; Portal URLs use the canonical slug.

| Method | Endpoint | Contract |
| --- | --- | --- |
| GET | `/api/organizations/{id}` | Identity, logo URL and identity revision |
| PATCH | `/api/organizations/{id}` | Update name, slug, or attach/remove an authorized logo |
| GET | `/api/organizations/{id}/settings` | Settings, settings revision and read-only deployment information |
| PATCH | `/api/organizations/{id}/settings` | Update supplied settings fields |
| POST | `/api/organizations/{id}/logo/upload-authorization` | Return presigned POST URL, signed fields and upload reference |

Updates pass through Core services for permissions, business rules and validation. Read handlers may query the repository directly after establishing authorized organization scope; no otherwise-empty read service is required. Repositories enforce scope rather than trusting an arbitrary requested organization ID.

PATCH requires the expected revision and conditionally writes the new revision. Concurrent conflicts return 409 without overwriting another update. Omitted fields remain unchanged; a null logo explicitly removes it. Return canonical saved values and the new revision. Final nested-null/reset semantics and field limits must be defined in Rust before implementation.

Logo bytes upload directly to S3-compatible storage using the Hero presigned POST capability and size policy defined for [avatars](https://github.com/Midwess/compallm/wiki/Portal-account#profile-and-direct-avatar-uploads). Verify organization ownership, upload purpose and completion before attaching the URL. Test the storage integration against RustFS through the agreed mocker workflow. Preserve the current logo on failure, clean up abandoned/replaced objects, and keep storage calls outside database transactions.

## Behavior and remaining contracts

Fiscal start month controls fiscal reporting boundaries, not budget resets or historical charges. Organization default navigation applies only without a personal override and must resolve to a supported, permitted destination. Keep usage budgets in the [Gateway contract](https://github.com/Midwess/compallm/wiki/Llm-gateway-member-limits).

Welcome delivery frequency, a single announcement versus a feed, acknowledgement storage, slug validation/reserved names and old-slug redirects still require explicit decisions. Changing from current signed organization-name routes to slug routes requires corresponding routing and session-contract changes; existing names cannot silently become a new source of authorization. Exact permissions reuse the RBAC contract. Organization-wide sidebar defaults require a concrete supported behavior before adding storage.

Deletion and audit-log behavior belong to their separate contracts. Organization deletion's proposed confirmation phrase is `I want to delete <organization name>`; authorization, ownership, retention and recovery remain unresolved. No deletion API is established here.

Acceptance covers authorized readback, denied cross-organization access, generated contract parity, validated updates preserving unrelated fields, revision conflicts without lost updates, logo size-policy rejection, and correct navigation after identity updates. Publishing this contract does not implement APIs or execute migrations.
