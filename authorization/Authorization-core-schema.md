# Core Cedar schema definitions

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Core schema

## Contract and scope

Core depends directly on `cedar-policy`. Resource entities implement
`SystemPolicy { fn policy() -> SchemaFragment }` in their struct definition file.
Default-role Cedar source literals live on Role in its definition file. Membership
Cedar conversion lives with OrganizationMember; no separate organization cedar.rs
or .cedar source files are used. Each policy() method documents what every action
does, protects, targets, and additionally requires. Schema fragments declare vocabulary, never permit/forbid grants.

The authentication concern has its own `UserAuth` schema-definition struct and
implementation in `auth/policy.rs`. Its Cedar resource is `UserAuthentication`;
it is not a persisted credential record. Keep User identity/profile, private
authentication state, and account deletion distinct.

Each domain uses its typed `Policy::new(EntityType::...)` definition, converted once into a Cedar JSON schema fragment and cached with LazyLock. Invalid
application-owned declarations fail initialization. `authorization::all_policies()`
assembles and caches the complete schema, rejecting duplicate/unresolved definitions.
Untrusted role source remains separately fallible. Role management services, runtime
authorization/publication checks, browser export, and token revalidation remain
separate work. This increment defines the schema and entity conversions only.

## Typed policy vocabulary

Core defines a Rust `Policy` model covering each current Cedar entity and action, with typed resource and principal kinds, parent relationships, attributes and required action context. Convert it to Cedar JSON and `SchemaFragment` using `cedar-policy`; the same action values convert to Cedar action IDs for permission checks. Enum values cover the existing schema exactly and never create grants. `SystemPolicy` domain implementations use these typed definitions as their sole schema source; semantic parity with the earlier schema is verified before migration. existing permit/forbid role source remains separately parsed and schema-validated. Keep role source editable and preserve policy IDs, ownership boundaries and contextual assignment safeguards.

## Protected actions

All actions use namespace `Compallm` and principal type `User`. A declaration is
not a grant. The [controlled vocabulary](https://github.com/Midwess/compallm/wiki/Authorization-cedar-vocabulary)
owns the names. Creation/listing target existing containers.

| Definition | Actions and target |
| --- | --- |
| User | `user.profile.update`, `user.account.delete` target User |
| Role | `role.list`, `role.create` target Organization; `role.metadata.read`, `role.policy.read/update`, `role.metadata.update`, `role.delete`, `role.assign/unassign` target Role |
| Group | `group.list`, `group.create` target Organization; `group.metadata.read/update`, `group.member.add/remove`, `group.role.assign/unassign`, `group.delete` target Group |
| UserAuth | `user.authentication.read`, `user.authentication.update` target UserAuthentication |
| Organization | `organization.settings.read`, `organization.settings.update`, `organization.delete` target Organization |
| OrganizationMember | `member.list`, `member.invite` target Organization; `member.metadata.read`, `member.remove`, `member.role.assign`, `member.role.unassign` target Member |
| Provider | `provider.list`, `provider.create`, `provider.connection.test` target Organization; `provider.configuration.read`, `provider.configuration.update`, `provider.delete`, `provider.credential.replace` target Provider |
| ProviderModel | `provider.model.list`, `provider.model.create` target Provider; `provider.model.configuration.read`, `provider.model.configuration.update`, `provider.model.delete`, `provider.model.pricing.update` target ProviderModel |
| Model | `model.list`, `model.create` target Organization; `model.metadata.read`, `model.configuration.update`, `model.delete`, `model.use`, `model.route.add`, `model.route.update`, `model.route.remove`, `model.pricing.update` target Model |
| Session | `session.list` targets User; `session.metadata.read`, `session.revoke` target Session |

Role assignment requires typed `context.role`; route changes require typed
`context.providerModel`. References identify the other endpoint, not proof of
existence, organization consistency, or delegation authority. Services verify both
ends. Unsaved connection testing targets Organization and performs no persistence.

## Public profiles and private operations

User profiles and organization profiles are readable by everyone without an RBAC
permission. Do not declare user.read, user.profile.read, organization.read, or
organization.profile.read, and do not add broad permit policies for them. Public
response projections must exclude authentication state, secrets, membership
administration, and organization settings. An ID lookup supplies no access to
those private operations. Public profile visibility does not grant enumeration,
profile updates, account deletion, or authentication changes.

Member listing and member.metadata.read protect membership enumeration and administration details such
as assignments and state, not the public user profile. No friend-only profile rule
is introduced. Application endpoint integration and precise public/private output
contracts remain owning-feature work.

Own profile updates, authentication-method metadata, and own-session management
remain baseline account capabilities independent of organization roles. Authentication
updates are separate sensitive operations requiring verified ownership and the
relevant reauthentication/recovery flow. The authentication resource exposes a
`user` reference; reading it means method/status metadata, never secret material.
Profile updates cannot change authentication settings, account status, or roles.
User/account and organization deletion keep their destructive-flow safeguards.

Customer-editable policies must not govern protected account baseline decisions.
Choose that path separately at runtime: another permit cannot override a custom
forbid. Fixtures verify the intended boundary; no production baseline authorizer
is introduced here.

Provider configuration reads exclude credentials and secret-header values; updates
exclude key replacement. Upstream model costs and organization-facing model prices
use separate pricing actions. Complete replacements require every relevant action.
Model metadata reads exclude internal routes/provider costs. Disabled models can
be inspected/managed; invocation still checks availability, limits, and routing.
First-release model grants cover all models in the active organization.

## Entity data and verification

Organization-owned Core resources expose organization references and ancestry.
Member/Session reference user; ProviderModel references provider and enabled state;
Model exposes enabled state. User has Role, Group, and Organization parents; Group
has Role and Organization parents. Neither Role nor Group can parent another Group. Role/Group
are domain entities owning their schema fragments; runtime entity builders supply verified-active memberships.
Schema validation does not establish tenant isolation or authentic relationships.

Configuration/value objects and tokens are not resources. Domains without Core
entities remain excluded. Existing preview source is not silently renamed or
aliased. Default Owner/Admin/Member policy definitions follow
[record-backed roles](https://github.com/Midwess/compallm/wiki/Authorization-role-storage#role-and-group-integration).
Ownership recovery remains separate. Tests validate action targets, absent profile-read actions, sensitive
field boundaries, contexts, baseline ownership, inheritance, conflicts, and disabled
model behavior. Verify formatting, Clippy, Rustdoc, and focused tests without
starting the application or applying migrations.

## New identities

Core entities own generation of their own IDs through Hero distributed_id. User,
Organization, Session, Role and Group creation constructors are async/fallible and
accept no self ID. Role::defaults accepts only organization_id, creates its role
records internally, and renders Cedar with their generated IDs. Parent/user IDs
remain relationship inputs, not IDs for the new record.

Provider, ProviderModel and logical Model retain complete entity inputs. Entity-owned
async initialization generates fresh IDs; Provider delegates model initialization
and supplies trusted organization/provider references. Services validate business
input, invoke these entity methods before writes, then persist. No generic ID trait
or duplicate DTO is added. Rehydration through PostgreSQL conversions and explicit
record fixtures preserves stored IDs and never initializes them again. Membership
and join records retain their composite parent keys without a synthetic identity.
