# Policy snapshot

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Policy snapshot

## Scope and status

Core defines PolicySnapshot as a serializable derived authorization bundle containing
Cedar source and principal relationships. This step defines construction, compaction,
and Cedar policy-set reconstruction only. AuthService exposes `create_policy_snapshot(organization_id, user_id)` for internal
callers: require an existing active user and active-organization membership from
the scoped repository, verify returned identities, then call PolicySnapshot::new.
Missing membership, disabled users, repository failures, and invalid Cedar fail
without returning authority. This read-only method does not authenticate its caller,
start a transaction, write sessions, or sign credentials. Its caller must establish
trusted identity; it is not a public arbitrary-user permission endpoint. It does not
guarantee a coherent session-version read and must not be used for signed issuance
until the versioned rebuild contract is integrated.

It does not modify tokens, sessions,
middleware, policy publication, migrations, or role-management services.

Canonical source remains unchanged on Role. Snapshot source is an evaluation copy,
not an editor draft or replacement for stored comments/formatting. Building a bundle
from a supplied membership does not authenticate it or authorize publication; future
issuance must supply current verified membership and independently accepted source.

## Payload

| Field | Meaning |
| --- | --- |
| cedar_source | One compact Cedar script merging all effective roles, with structurally identical statements deduplicated globally. |
| role_ids | Sorted distinct direct-role IDs. |
| group_roles | Sorted map of group ID to sorted distinct assigned role IDs; map keys establish group membership. |

Effective roles include direct and group-assigned roles. Duplicate assignment paths
reuse the merged script; conflicting role definitions, group definitions, or foreign
organization relationships fail rather than choose arbitrary authority. Empty
roles/groups remain represented: membership can affect conditions even without a
permit statement. Role/group metadata and display names are omitted.

User ID, organization ID, revocation, and the u32 authorization_version remain in
Session and are not duplicated in this bundle. Serialized field names are snake_case,
consistent with existing internal token structs. Empty relationship collections may
be omitted; unknown snapshot fields are rejected on deserialization. No persisted
role/group revisions or extra snapshot version counter are introduced.

The numeric IDs are organization-local. Future consumers must reconstruct principal
entities using the matching verified Session scope; they cannot use this snapshot
with an arbitrary organization or principal. This step provides the relationship
data, not an authorization entry point. Current resource ownership, availability,
and request context still need to be supplied when evaluating an actual action.

Construction uses `PolicySnapshot::new(&OrganizationMember)`; `TryFrom` delegates to
that constructor. It automatically validates and compacts each distinct effective
role source. Independent roles run through Rayon parallel iterators using its shared
pool; sorted maps/sets retain deterministic output regardless of scheduling.
Compaction is a private associated function on PolicySnapshot. No per-snapshot
thread pool is created. Parallel execution does not itself establish a latency gain
for small memberships.

## Cedar compaction

Use Cedar's parser and schema validator, then its JSON policy representation and
renderer to obtain comment-free source. Use the official formatter tokenizer to
remove unnecessary whitespace, preserving separators whenever adjoining tokens
would change their tokenization. Never strip spaces or comments with regular
expressions. Quoted strings, escapes, Unicode, annotations, namespace delimiters,
conditions, and permit/forbid effects remain intact.

Reparse each compact statement and compare its Cedar JSON structure with the
original; mismatch rejects construction. Sort and deduplicate structurally identical statements
across all effective roles. Parse and strictly schema-validate the complete merged script. Do not merge action lists, flatten conditions, remove forbids,
replace membership tests, broaden resource scopes, or remove policies because they
appear redundant under current assignments. Policy order has no precedence, but
expression/condition order is retained.

Reconstructing a PolicySet parses the single complete script directly. Cedar uses
default deny and matching forbid overrides matching permit; keep both effects,
because applicability depends on runtime resource and context. Construction never
pre-resolves conditional conflicts or removes overlapping grants. The compact
string is ready to parse; reuse the parsed PolicySet in memory when integrating
evaluation rather than reparsing it on each request. It is a
fallible conversion and may be cached later by the complete content and compatible
schema. No parser/evaluator cache or per-request freshness behavior is added here.

## Verification and transport boundary

Tests compare original and compact policy structures and allow/deny/error outcomes,
including conflicts, own/foreign organizations, disabled models, context conditions,
annotations, quoted comment markers, escaped whitespace, empty authority, duplicate
assignment paths, and invalid source. Verify deterministic serialization and measure
source plus serialized-payload sizes for the current defaults. The tokenizer and
parser use compatible versions pinned by Cargo.lock.

Compaction does not guarantee a JWT fits browser cookie/header limits. Numeric input,
statement, snapshot, and encoded-token budgets remain required before issuance;
never truncate grants or forbids. Compression/encryption, transport choice, version
lookup, coherent rebuild, refresh authority, and replacement delivery belong to
[versioned sessions](https://github.com/Midwess/compallm/wiki/Authorization-sessions).
This bundle must not be placed into refresh claims merely because Session is shared.
