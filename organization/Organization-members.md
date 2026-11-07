![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Membership administration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Organization](https://github.com/Midwess/compallm/wiki/Organization) → Membership administration

Membership records associate users with an organization, direct roles, and groups.
Role/group assignment relations and generated role identities follow
[role storage](https://github.com/Midwess/compallm/wiki/Authorization-role-storage).
Default labels confer no authority; policies and assignments do. Administration operations are planned; their authorization and persistence contracts remain unresolved.

Member queries operate within the current organization. Membership creation times and presence activity are not recorded; do not infer joined dates or last-seen activity from IDs.

## Membership lifecycle

Decision: active, left and removed membership states, voluntary leave, and reinvitation are accepted. Implementation: planned.

Retain the `(organization_id, user_id)` key and introduce a dedicated membership-status enum rather than reusing UserStatus. There is no suspension/restoration operation. Leave and administrative removal retain membership and accounting records, clear direct role/group assignments, and revoke affected organization sessions and API keys atomically. Other organizations remain unaffected. Rejoining requires an invitation and explicit new grants; old privileges and revoked credentials are not restored.

Protect the last active owner from leave/removal and authority changes, including concurrent role/group operations. The exact ownership-authority contract must be defined before these writes ship;
never infer ownership from a reserved ID or display name. Core update services enforce lifecycle and delegation rules. Session renewal, organization switching, machine authorization and sensitive background work must reject inactive memberships. Preserve usage attribution; do not implement removal as a cascading hard delete.

## Invitations

Proposed storage is `organization_invitations`: application-generated ID, organization ID, normalized recipient email, inviter user ID, unique token digest, expiration, optional accepted time/accepting user and revocation time. Store no plaintext invitation secret. Invitation role/group relations reference organization-scoped RBAC records. No generic timestamps are required.

Acceptance authenticates the recipient and checks the verified email, invitation state and permitted grants. Create or reactivate membership and apply explicit grants in a short transaction. Send email outside transactions. Proposed resend behavior rotates the secret and invalidates old links; final expiry, duplicate-invitation, resend and acceptance-time delegation checks remain to be agreed.

## APIs and shared queries

Planned member operations are GET `/api/organizations/{id}/members`, POST `/api/organizations/{id}/members/me/leave`, and POST `/api/organizations/{id}/members/{userId}/remove`. Invitation create/list/resend/revoke and authenticated acceptance contracts must be defined before implementation. Authorized read handlers can use scoped repositories directly; writes use Core services.

Core's `repositories` module owns reusable `PageQuery` and `Page<T>` shared by paginated repository interfaces and exported through Rust/OpenAPI to Portal. HTTP parameters are flat: `page` defaults to 1 with minimum 1; `page_size` defaults to 20. Responses contain items, page, page_size and total. Member queries use 20 records per page. A configurable shared maximum of 100 remains a proposal. Compose feature search/status filters with the shared query, apply authorization and organization scope before counting/pagination, and use deterministic ordering with a unique tie-breaker. Pages beyond the matching range return empty items.

## Remaining rules

Invitation authority and exact grants, acceptance-time authority revalidation, ownership transfer, member visibility, resource retention/transfer, budget behavior on rejoin, final invitation constraints and error contracts remain to be settled. Account/organization deletion has separate retention requirements. Audit evidence covers invitation, acceptance, leave/removal and grant changes without exposing invitation secrets.

Per-member usage budgets are governed by the [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway-member-limits), independently of membership role. See [organization architecture](https://github.com/Midwess/compallm/wiki/Organization).

The accepted [permission architecture](https://github.com/Midwess/compallm/wiki/Authorization)
includes custom roles and groups, scoped enforcement, and atomic invalidation of
affected sessions when grants or group membership change. Implementation is
planned. Exact delegation, role-assignment, private-resource, and last-owner
policies must be accepted before the corresponding management writes are exposed.
