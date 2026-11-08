# Policy snapshot

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Policy snapshot

## Scope and status

Core defines a serializable Cedar bundle. AuthService::create_policy_snapshot
accepts an already-loaded OrganizationMember and returns only PolicySnapshot. It is
synchronous: no session lookup/creation/return, database access, signing or JWT-size
preflight. It validates membership authority through PolicySnapshot::new.
The caller establishes trusted identity and coherent data before calling it.

Refresh owns the primary single-statement read of active session, user, organization,
membership, direct roles and group roles. PostgreSQL's statement snapshot binds the
returned session version and authority; missing/revoked/disabled/foreign state or an
input version ahead of storage fails. An older refresh version can rebuild. Refresh
passes membership to snapshot construction and Session to token issuance separately.
JWT encoding enforces final wire size. A later commit can stale the complete pair;
never stamp old grants with a newer version. Delivery from caller-owned transactions
must await commit. Request freshness enforcement remains separate work.

Canonical Role source remains unchanged. Snapshot construction does not authenticate
membership or authorize policy publication.

## Payload

| Field | Meaning |
| --- | --- |
| cedar_source | One Cedar script merging all effective roles, with structurally identical statements deduplicated globally. |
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

IDs are organization-local. Consumers must reconstruct principal entities using
verified Session scope and supply current resource ownership/availability/context.
This payload alone is not an authorization entry point.

Construction uses `PolicySnapshot::new(&OrganizationMember)`; `TryFrom` delegates to
that constructor. It validates each distinct effective role source and renders the distinct policies without whitespace compaction. Independent roles run through Rayon parallel iterators using its shared
pool; sorted maps/sets retain deterministic output regardless of scheduling.
No per-snapshot thread pool is created. Parallel execution does not itself establish a latency gain
for small memberships.

## Cedar merging

Parse and strictly schema-validate each role and the complete merged script.
Deduplicate structurally identical policies, render each with Cedar, and separate
statements with newlines. Preserve permit and forbid semantics, annotations,
conditions, and resource scope. Do not compact whitespace, merge action lists,
or remove policies based on apparent overlap. Matching forbids override permits.

## Size budget

Compress every complete serialized authentication-token variant with the current shared Zstd dictionary; never split, truncate, or replace authority with a reference token. Application construction ceilings are 256 effective roles, 256 groups,
1,024 assignment edges, 256 KiB total distinct source, 1,024 merged statements, and
16 KiB serialized snapshot JSON. These are application work bounds, not AWS quotas.
Check counts/source before Cedar parsing and JSON size after merging.

The final signed token limit is 3,800 bytes for cookie and bearer modes alike.
Encode/decode reject larger credentials with a typed size error; API delivery
returns 422 without credential material. Access tokens contain policy_snapshot alongside the embedded Session, with no
legacy role label. Token constructors require the snapshot explicitly, with
no empty/default legacy fallback. Preflight uses the actual access-token serializer
and signer, measuring JSON escaping, base64url, envelope and signature. The actual serialized
Set-Cookie value must also fit 4,096 bytes. This leaves room for current cookie names
and attributes; it does not promise compatibility with every proxy or other cookies.

Check the actual compressed, signed token against the size budget; reject oversized credentials without removing grants or forbids.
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

## Dictionary storage

The `zstd_dictionary` table stores shared raw-content dictionary chunks. Each row
has a `type` from the PostgreSQL `zstd_dictionary_type` enum (initial value:
`access_token`), a database-generated `version` stored as PostgreSQL INTEGER in
`1..=2147483647`, and non-null `content` (TEXT). Each chunk is UTF-8 text; its bytes are
concatenated for the Zstd raw-content dictionary. The composite primary key
`(type, version)` supports type-scoped ordered retrieval up to a token's version.
Dictionaries are application-wide and contain no user or organization data.

Core uses u32; PostgreSQL INTEGER is signed, so versions above i32::MAX are not
representable. PostgreSQL assigns a globally increasing, non-cycling sequence number; the greatest
version for each type is latest. Gaps and interleaving types are valid. Sequence
allocation order alone does not guarantee transaction commit order; a writer must
serialize publication per type so a lower version cannot commit after a higher one.
The table does not prevent update/delete or explicit sequence overrides; deployment
permissions and publication controls must enforce immutability. The
reader confirms the requested version exists and reconstructs UTF-8 chunks in
ascending version order. Core DCompression owns the type, u32 version and prepared
Zstd raw-content encoder/decoder dictionaries. Async `compress(&str)` and `decompress(&str)` execute CPU-intensive work on Tokio’s blocking pool. `compress(&str)` prefixes the compressed frame with the SHA-256 fingerprint
of the exact dictionary bytes and returns unpadded URL-safe Base64 and `decompress(&str)` returns UTF-8, with 256 KiB limits on input
and decoded output. Invalid Base64, a mismatched dictionary fingerprint, incompatible compressed data
and invalid UTF-8 fail without a partial result. The fingerprint identifies dictionary
bytes; it is not authentication. Token consumers must verify signatures first. The dictionary is not a signing/encryption key.

The concrete PostgreSQL repository caches immutable dictionaries by (type, version)
and returns references tied to its lifetime. Cache misses query the primary once and
concurrent misses are serialized; failures and missing versions are not cached.
The application repository uses a dedicated committed database context even when callers are inside a transaction, so uncommitted dictionary content never enters the shared cache. Repositories without a dedicated context reject transaction-scoped reads. Because borrowed entries cannot be evicted, cache memory grows with
the number and total size of distinct versions accessed over the repository lifetime.
No TTL is provided. Query the maximum version of the requested type to identify
the latest; exact-version entries stay cached. Latest selection is not cached across
requests, so newly committed versions are visible on the next lookup. Append-only/monotonic database writes
must be enforced before dictionary publication; editing an existing version breaks
correctness. A manually maintained version-1 seed contains stable access-claim keys, Cedar
vocabulary and representative default-policy fragments. Future changes append
new migrations; there is no automatic vocabulary detection. AuthService serializes every token variant, compresses it with the newest committed access_token dictionary, and signs a wrapper containing its dictionary version and compressed payload. Verify the JWT signature and expiry before loading the exact dictionary and decompressing; missing or invalid dictionaries fail closed. Previously published versions remain available for the lifetime of every issued token, including refresh tokens. OTP claims remain encrypted. Token entities do not select or use dictionaries. Decompression retains the 256 KiB bound. Fetch the latest dictionary before signup’s own write transaction; an enclosing caller transaction uses the separate committed dictionary connection. Never put uncommitted dictionary data in the cache. Dictionary activation performance benchmarks remain separate.

## Issuance

Signin/signup build the snapshot before session insertion; oversize creates no
login. Signup owns the transaction grouping account, organization and first-session
writes, joining an outer transaction when present. Local snapshot/signing failures
roll back all signup writes; email/HTTP never run inside it.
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

Authentication requires the versioned compressed wrapper. Earlier uncompressed access, refresh, and OTP JWTs are rejected; users must sign in again. A valid compressed refresh JWT remains snapshot-free and can rebuild access authority when its session and permissions fit. Renewal/issuance do not yet add
per-request Cedar enforcement or permission-version freshness checks. The snapshot
is signed plaintext and is not secret. Current-user responses keep their existing
projection and do not expose the script separately.
