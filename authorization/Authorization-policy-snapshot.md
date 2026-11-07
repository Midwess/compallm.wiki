# Policy snapshot

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Policy snapshot

## Scope and status

Core defines a serializable compact Cedar bundle. AuthService now prepares it for
an existing persisted session through `create_policy_snapshot(&Session)`, returning
`(Session, PolicySnapshot)`. The caller must authenticate the supplied identity;
this method does not authenticate arbitrary IDs or deliver credentials.

The repository reads active session, user, organization, membership, direct roles,
and group roles in one PostgreSQL statement on the primary. Its single MVCC
[statement snapshot](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED) binds grants to the returned session version, even when another
transaction commits during loading. Missing/revoked/disabled/foreign state fails.
An input version ahead of storage fails; an older input version can rebuild.
Construction, strict validation, and size preflight run after the read, without
opening a transaction or locking rows. The method rejects an enclosing transaction:
prepared authority must not escape uncommitted changes or an old transaction view.
Future authority writes must commit together with session invalidation. A change
after the read can make the whole returned pair stale; it must never be stamped
with a later version. Request freshness enforcement remains separate work.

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

## Size budget

Keep plain Cedar; no compression, cookie splitting, reference-token fallback, or
truncation. Application construction ceilings are 256 effective roles, 256 groups,
1,024 assignment edges, 256 KiB total distinct source, 1,024 merged statements, and
16 KiB serialized snapshot JSON. These are application work bounds, not AWS quotas.
Check counts/source before Cedar parsing and JSON size after compaction.

The final signed token limit is 3,800 bytes for cookie and bearer modes alike.
Encode/decode reject larger credentials with a typed size error; API delivery
returns 422 without credential material. Access tokens require policy_snapshot alongside the embedded Session and
compatibility role label. Token constructors require the snapshot explicitly, with
no empty/default legacy fallback. Preflight uses the actual access-token serializer
and signer, measuring JSON escaping, base64url, envelope and signature. The actual serialized
Set-Cookie value must also fit 4,096 bytes. This leaves room for current cookie names
and attributes; it does not promise compatibility with every proxy or other cookies.

For the test session (organization 84, one default role, Unicode/quoted name),
assembled JWT sizes are Owner 4,323, Admin 4,597, and Member 1,160 bytes.
The plain Owner/Admin snapshots exceed the token budget. Reject them
explicitly; never remove a forbid/grant or silently fall back. Default Owner/Admin
signin, signup and renewal are consequently unavailable under the plain-token
budget until a separate representation/budget decision resolves their size.
Tests measure defaults and boundary cases. Infrastructure deployment must verify its
smallest request/response header limit, including both authentication cookies.
Refresh claims never carry the snapshot.

[AWS STS guidance](https://aws.amazon.com/blogs/security/aws-sts-simplifies-session-token-size-limits-and-adds-session-token-size-monitoring/)
uses an assembled-token budget and reports size/utilization; its current 4,096-byte
limit does not define a browser cookie budget or this application's token format.
[AWS ALB quotas](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-limits.html)
separately limit a single header to 16 K, request headers to 64 K, and response headers
to 32 K. [RFC 6265 §6.1](https://www.rfc-editor.org/rfc/rfc6265#section-6.1)
recommends at least 4,096 bytes per cookie counting name, value, and attributes.
These justify checking actual wire sizes rather than copying the STS input-policy
limit. AWS AssumeRole session restrictions intersect role authority; our merged role
policy union is not that restriction mechanism.

## Issuance

Signin/signup construct a snapshot from the selected membership before session
insertion and fail without creating a login session when the token is oversized.
Refresh loads current session and membership coherently in one primary statement,
rebuilds the snapshot, and copies the current version into both tokens. Missing,
revoked, disabled, removed or foreign state fails; an old refresh version may renew.
Refresh starts no transaction or session write. It may join a caller's existing
transaction; returned credentials must be delivered only after that caller commits.

Organization switching validates target membership, builds and size-checks its
snapshot before conditional persistence, and signs both tokens for the target scope.
Unchanged fields cannot overwrite a concurrent version increment. Full coordination
of newly created/switched sessions with future role/group invalidation writers still
requires concurrency guards before complete end-to-end permission enforcement.

Legacy access JWTs missing the required snapshot fail deserialization. A valid
refresh JWT remains snapshot-free and can rebuild access authority without signing
in again when its session and permissions fit. Renewal/issuance do not yet add
per-request Cedar enforcement or permission-version freshness checks. The snapshot
is signed plaintext and is not secret. Current-user responses keep their existing
projection and do not expose the script separately.
