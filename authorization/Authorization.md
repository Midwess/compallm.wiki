# Permissions and authorization

[Home](https://github.com/Midwess/compallm/wiki/Home) → Permissions and authorization

## Status and outcome

Decision status: Proposed for discussion. The work currently authorized is to
agree on the permission model, its boundaries, and observable acceptance criteria.
The proposed policies below require explicit decisions before implementation.
Implementation status: Organization roles and access-token guards exist; the
enterprise authorization service, configurable permissions, and audit contracts
are not implemented.

## Problem

Compallm serves several organizations, each with provider connections, logical
models, members, usage, and shared or private content. A valid login must not
implicitly authorize every operation in that workspace.

Current access JWTs carry a cached owner, administrator, or member role.
Session revocation and membership changes are checked during renewal; a valid
access token can retain its previous authority until expiry. Provider creation
also relies on its caller to authorize access. These boundaries need an agreed
solution before more management operations become available.

## Proposed solution

Use explicit action permissions scoped to an organization or resource, with
roles grouping those permissions. Deny requests without an applicable grant.
Resolve an authenticated actor, the requested action, and the actual resource
scope for every protected operation. Never accept caller-submitted identity or
organization ownership as proof of authority.

Start by evaluating the existing owner, administrator, and member roles against
a named permission catalog. Whether custom roles, groups, or team-specific model
access belong in the initial release remains undecided. Role membership alone
must not bypass organization isolation or resource-sharing rules.

Axum verifies credentials and constructs trusted execution context. A focused
Core authorization service evaluates the action and scope before the domain
operation. PostgreSQL owns scoped queries, persisted grants when required, and
concurrency guards. Core entities remain business inputs; actor context is
separate. Lists, searches, exports, internal calls, and background jobs require
the same authorization coverage as individual-resource endpoints. Frontend
capabilities reflect server decisions without replacing them.

Recommended freshness is to check current session, user, organization, and
membership state on protected operations, reusing the result within a request.
A shared cache would require explicit invalidation and a maximum revocation
delay. Long-running work needs a reauthorization boundary before sensitive
external actions; revocation cannot undo an already-dispatched provider call.
The exact guarantees for concurrent policy changes remain undecided.

## Permission examples

These names illustrate the proposed catalog; they do not establish grants.

| Area | Example actions and scope |
| --- | --- |
| Providers | `provider.read`, `provider.create`, `provider.update`, `provider.delete` within an organization |
| Models | `model.use` for eligible models; separate model and route management |
| Usage | `usage.read.own` and `usage.read.organization` |
| Members | Invite, remove, assign roles, and transfer ownership as separate actions |
| Content | Read, edit, and share specific conversations or notebooks |
| Audit | Read security events under an explicit organization permission |

Using a model must not expose its provider credential. The proposed management
permissions do not grant plaintext credential export. Recommended private-content
policy gives administrators no automatic content-reading privilege; sharing and
exceptional access need a deliberate decision.

API-key permissions should be bounded by both the key's scopes and its owner's
current permissions. Expired or revoked keys cannot authorize work. Machine
identities, service accounts, and worker delegation require an explicit contract.

## Consequences and completion

The design affects Core service entry points, membership and grant persistence,
JWT authorization semantics, Gateway credentials, and consumer capability data.
Existing session and provider documentation must be updated when decisions are
accepted. Exact tables and migration compatibility follow the agreed role and
scope model; this proposal authorizes no schema changes or migrations.

Complete the design by recording the permission matrix, enforcement contracts,
revocation guarantees, delegation rules, and audit requirements here or in
focused authorization pages. Acceptance scenarios must cover allowed actions,
missing grants, cross-organization access, removed membership, expired or revoked
keys, and alternate entry points. Implementation work follows accepted decisions.

## Decisions to resolve

- Initial permission matrix; custom roles, groups, and team/model restrictions.
- Private-resource access, sharing, and exceptional administrative access.
- Revocation delay, concurrent changes, in-flight work, and storage-failure behavior.
- Delegation ceilings, administrator assignment, ownership transfer, and last-owner protection.
- API-key scopes, machine identities, and background-job authority.
- Audit events, durability, access, retention, and verification evidence.

## Related features

- [Organization and membership](https://github.com/Midwess/compallm/wiki/Organization)
- [Browser sessions](https://github.com/Midwess/compallm/wiki/Login-session)
- [Provider management](https://github.com/Midwess/compallm/wiki/Provider-management)
- [Gateway API keys](https://github.com/Midwess/compallm/wiki/Llm-gateway-api-keys)
