# Policy snapshot

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Policy snapshot

## Scope and status

PolicySnapshot packs an already-loaded OrganizationMember without length checks or membership validation. It compacts Cedar whitespace for token transport while preserving token boundaries; source that cannot be tokenized is retained unchanged. Role creation and future membership/group write workflows own their input and relationship rules. The caller establishes trusted identity, organization scope, and coherent data before construction. Refresh reads session and membership authority together; token issuance enforces its own compression and wire bounds.

## Payload

| Field | Meaning |
| --- | --- |
| cedar_source | Role Cedar sources compacted for transport and joined in deterministic order; repeated assignment paths for the same role and source appear once. |
| role_id | The member’s required direct-role ID. |
| group_roles | Sorted map of group ID to sorted distinct assigned role IDs; map keys establish group membership. |

Effective roles include the required direct role and all group-assigned roles. Construction preserves each distinct role/source pair without interpreting it; empty groups remain represented. Role/group metadata and display names are omitted.

User ID, organization ID, revocation, and the u32 authorization_version remain in
Session and are not duplicated in this bundle. Serialized token variants and their nested claim fields use short Serde keys to reduce wire size; Rust retains descriptive field names. The compressed wrapper uses v for dictionary version and d for data. The CWT envelope uses the standard integer claim keys 4 (expiry) and 6 (issued-at), with a private claim for the encoded token. The direct role and group map are always present; unknown snapshot fields are rejected on deserialization. No persisted
role/group revisions or extra snapshot version counter are introduced.

`MemberPermission::try_from(UserAccessToken)` derives user and organization IDs from the same Session, parses the compact Cedar policy set and builds the member, direct-role and group-role Cedar entities once. It must validate identity bounds and construct relationships within that organization. It does not verify signatures, expiry or session freshness: only an already-authenticated and freshness-checked boundary may supply it to protected services. It cannot be serialized into a token and adds no wire fields or database reads.

The request-local authorization context prepares this value lazily from verified, freshness-checked user access and reuses it within that request. Anonymous and authentication-only operations need not prepare it. Preparation failures remain distinct from missing or invalid credentials; constructing the context does not make a permission decision.

`Action::check_permission(&member_permission)` evaluates an organization-scoped action with empty context against the member’s own organization. Actions targeting individual records or requiring context bind actual resources through `ForAction` and use the same `CheckPermission` trait. Checks can be composed with AND. The [Core condition contract](https://github.com/Midwess/compallm/wiki/Authorization-core-schema#composable-permission-checks) defines resource and context handling. A Cedar Deny returns a distinct forbidden error; construction, request-building and evaluation diagnostics fail closed even if Cedar's decision is Allow. Explicit forbids and group-inherited roles are preserved. Service integration, machine callers and shared caches remain separate work. MemberPermission stores the prepared Cedar representation, not raw snapshot text.

IDs are organization-local. Consumers must reconstruct principal entities using
verified Session scope and supply current resource ownership/availability/context.
This payload alone is not an authorization entry point.

Construction uses `PolicySnapshot::new(&OrganizationMember)` or `TryFrom<&OrganizationMember>` and rejects conflicting definitions of the same role. It sorts and packs role sources and assignment IDs, using Cedar tokenization to remove only unnecessary whitespace. It removes comments and preserves token boundaries; if tokenization fails it retains that source unchanged. Stored role source is never modified. PolicySet conversion parses the packed source when a consumer needs Cedar. Publication, organization-scope checks, and any role, group, or member limits belong to the relevant write workflows; a group currently supports at most 32 roles. A member has exactly one direct role and can join multiple groups.

The compact `r` field contains one integer role ID. Access tokens using the former
role-ID array fail decoding. Deploy the schema and application together; clients
must obtain a new access token through authentication or explicit refresh. Refresh
tokens carry no policy snapshot and retain their existing shape.

## Size budget

Compress every complete serialized authentication-token variant with the current shared LZ4 dictionary; never split, truncate, or replace authority with a reference token. Snapshot construction has no independent size limits; the codec and final signed-token limits still apply.

The final Base64URL-encoded CWT limit is 3,800 bytes for cookie and bearer modes alike.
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

The `lz4_dictionary` table stores human-reviewable dictionary items, one UTF-8 TEXT item per row. Each row has a dictionary type, positive 32-bit database-generated version, and TEXT content. The composite key `(type, version)` gives deterministic item ordering. Every inserted item receives its own sequence version automatically. The latest version is the greatest committed version for the type; publication must serialize writers so lower versions cannot commit later. Rows are immutable after publication.

For a requested version, read all items of that type with version less than or equal to it, ordered by version. Concatenate their UTF-8 bytes to form an LZ4 external dictionary. LZ4 has a 64 KiB match window, so only the most recent 64 KiB of the concatenated bytes can be referenced. Keep items and their ordering immutable; later versions do not change older dictionaries. LZ4 does not have dictionary training. Items contain no user or organization secrets.

Core DCompression uses lz4_flex block compression with an external dictionary, enabling its optimized unsafe implementation and checked decoding. Async compression and decompression execute on Tokio’s blocking pool. Compressed token payloads carry raw bytes containing the dictionary SHA-256 fingerprint, uncompressed size, and LZ4 block, with 256 KiB input/output bounds. They are encoded as CBOR byte strings, not Base64 within the CWT. Verify the COSE MAC before loading or decompressing tokens; the fingerprint is not authentication or a secret.

The concrete PostgreSQL repository caches immutable dictionaries by (type, version)
and returns references tied to its lifetime. Cache misses query the primary once and
concurrent misses are serialized; failures and missing versions are not cached.
The application repository uses a dedicated committed database context even when callers are inside a transaction, so uncommitted dictionary content never enters the shared cache. Repositories without a dedicated context reject transaction-scoped reads. Because borrowed entries cannot be evicted, cache memory grows with
the number and total size of distinct versions accessed over the repository lifetime.
No TTL is provided. Query the maximum version of the requested type to identify
the latest; exact-version entries stay cached. Latest selection is not cached across
requests, so newly committed versions are visible on the next lookup. Append-only/monotonic database writes
must be enforced before dictionary publication; editing an existing version breaks
correctness. Manually maintained dictionary migrations insert separate human-readable TEXT items for compact authentication keys, Cedar vocabulary, representative compact default policies, common email domains and suffixes. The initial CWT dictionary places escaped examples before plain examples and orders each group by length, followed by domain items; this ordering was measured against synthetic default-role CBOR tokens. Email addresses inside encrypted OTP claims do not match dictionary entries. New items use a new sequence-generated version; published versions remain unchanged. Future changes append
new migrations; there is no automatic vocabulary detection. AccessToken::compress consumes a token and wraps its serialized, dictionary-compressed form in the Compressed(CompressedToken) variant. AccessToken::encode authenticates the CBOR claims as a COSE_Mac0 CWT with HMAC-SHA-256 and Base64URL-encodes it for HTTP; AccessToken::decode first verifies the COSE MAC, then decompresses a Compressed variant using its referenced dictionary, decrypts an Encrypted variant, or validates a user or refresh variant directly. AuthService selects the latest committed dictionary and calls compress before encoding. Short keys are part of the signed token format; old token encodings are not accepted after a coordinated cutover. OTP tokens are encrypted before compression; token encryption is async and runs its cryptographic work on Tokio’s blocking pool. Nested compression and plaintext OTP issuance are rejected. Verify the COSE MAC and CWT expiry before loading the exact dictionary and decompressing; missing or invalid dictionaries fail closed. Previously published versions remain available for the lifetime of every issued token, including refresh tokens. OTP claims remain encrypted. No other token transport path performs compression or decompression. Decompression retains the 256 KiB bound. Fetch the latest dictionary before signup’s own write transaction; an enclosing caller transaction uses the separate committed dictionary connection. Never put uncommitted dictionary data in the cache. Dictionary activation performance benchmarks remain separate.

## Issuance

Signin/signup build the snapshot before session insertion; oversize creates no
login. Signup owns the transaction grouping account, organization and first-session
writes, joining an outer transaction when present. Local snapshot/signing failures
roll back all signup writes; email/HTTP never run inside it.
Refresh loads current session and membership coherently in one primary statement
built with SeaORM/SeaQuery joins and a lateral assignment union,
rebuilds the snapshot, and copies the current version into both tokens. Missing,
revoked, disabled, removed or foreign state fails; an old refresh version may renew.
Refresh starts no transaction or session write. It may join a caller's existing
transaction; returned credentials must be delivered only after that caller commits.

Organization switching validates target membership, builds and size-checks its
snapshot before conditional persistence, and signs both tokens for the target scope.
Unchanged fields cannot overwrite a concurrent version increment. Full coordination
of newly created/switched sessions with future role/group invalidation writers still
requires concurrency guards before complete end-to-end permission enforcement.

Issuance uses the versioned compressed wrapper. Decoding also accepts valid signed uncompressed user or refresh tokens and encrypted OTP tokens. A valid compressed refresh CWT remains snapshot-free and can rebuild access authority when its session and permissions fit. Renewal/issuance do not yet add
per-request Cedar enforcement or permission-version freshness checks. The snapshot
is signed plaintext and is not secret. Current-user responses keep their existing
projection and do not expose the script separately.
