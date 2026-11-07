# Cedar RBAC implementation guide

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Cedar RBAC guide

This guide summarizes Cedar language behavior and official modeling guidance for
implementers. **Semantics** are fixed language behavior; **guidance** describes
recommended usage. It does not define application grants, persistence, sessions,
or ownership exceptions. Application decisions remain in the
[authorization architecture](https://github.com/Midwess/compallm/wiki/Authorization).

For application-specific spelling and operation meanings, use the
[controlled vocabulary](https://github.com/Midwess/compallm/wiki/Authorization-cedar-vocabulary).

## Evaluation and conflicts

| Topic | Convention | Basis |
| --- | --- | --- |
| Request | Supply principal, action, resource, and context (PARC). | Semantics |
| Default deny | Without a satisfied permit, deny. An empty policy set grants nothing. | Semantics |
| Explicit deny | Any satisfied forbid overrides every satisfied permit, including a more specific permit. | Semantics |
| Ordering | Policy-set order supplies no priority. First-match, last-match, and role ranks are not Cedar conflict rules. | Semantics |
| Multiple roles | Combine all applicable policies. Independently evaluating roles and OR-ing their decisions can bypass another role's forbid. | Guidance |
| No grant versus restriction | Absence of a permit is not an explicit forbid; another policy may grant access. | Semantics |
| Evaluation errors | Skip the erroneous policy and report diagnostics. The whole request is not automatically denied. Applications must choose how to handle these diagnostics. | Semantics |
| Exceptions | Narrow a forbid using its scope or conditions. Another permit cannot override it. | Guidance |
| Conditions | Scope must match, every when must be true, and every unless must be false. Conditions short-circuit in source order, affecting which errors appear. | Semantics |
| Diagnostics | Responses report determining policy IDs and evaluation errors. An implicit deny has no determining policy. | Semantics |

See [Authorization](https://docs.cedarpolicy.com/auth/authorization.html) and
[Policy syntax](https://docs.cedarpolicy.com/policies/syntax-policy.html).

## Roles, identity, and scope

| Topic | Convention | Basis |
| --- | --- | --- |
| Principal | Keep the requesting identity as principal; do not substitute its role. | Guidance |
| Roles | Represent roles as principal groups and scope policies with principal membership. Track assignments outside policy source. | Guidance |
| Membership | Entity `in` includes descendants transitively and the entity itself reflexively. It is distinct from set `contains`. | Semantics |
| Identity | Entity type plus ID identifies an entity. Use normalized, immutable, non-recycled IDs; editable names are unsafe identifiers. | Guidance |
| Naming | Use PascalCase entity types and camelCase attributes/context fields; choose consistent action identifiers. | Guidance |
| Policy head | Constrain principal, action, and resource where possible, enabling safe policy selection and indexing. | Guidance |
| Actions | Define fine-grained business operations. Aggregate them through action groups where appropriate. Changing group membership can expand existing grants. | Guidance |
| Containers | Authorize creation against the existing destination container; the new resource does not exist yet. | Guidance |
| Compound operations | Decompose operations spanning multiple resources into the required individual authorization checks. | Guidance |
| Context | Reserve context for request-specific facts; put stable principal/resource facts on their entities. | Guidance |
| Meta-permissions | Model who can modify permissions as permissions themselves. Protect changes to authorization-relevant ownership and membership data. | Guidance |

See [RBAC](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles.html),
[Scope](https://docs.cedarpolicy.com/bestpractices/bp-populate-policy-scope.html),
[Containers](https://docs.cedarpolicy.com/bestpractices/bp-resources-containers.html),
[Compound authorization](https://docs.cedarpolicy.com/bestpractices/bp-compound-auth.html),
and [Meta-permissions](https://docs.cedarpolicy.com/bestpractices/bp-meta-permissions.html).

## Validation, authoring, and runtime inputs

| Topic | Convention | Basis |
| --- | --- | --- |
| Schema | Declare entity types, allowed parent types, attributes, actions, and context shapes. Policy validation is separate from evaluation. | Guidance |
| Validation limits | Validated policies still require conforming requests and complete relevant entities. Missing entities and numeric overflow can still cause errors. | Semantics |
| Optional fields | Guard optional attribute access with `has` and short-circuiting conditions. | Guidance |
| Schema changes | Revalidate affected policies when the schema changes. | Guidance |
| Templates | Link principal/resource slots before evaluation. An unlinked template does not grant access. | Semantics |
| Generated source | Prefer templates or structured construction over concatenating unescaped values into policy syntax. | Guidance |
| Source versus JSON | Policy JSON does not preserve source comments or whitespace. Retain source separately when faithful editing matters. | Semantics |
| Annotations | Metadata annotations do not change authorization decisions. | Semantics |
| Policy/entity selection | Supply every potentially applicable policy and required entity; omitting a restriction can change the decision. Cedar does not query storage for missing data. | Guidance |
| Entity slicing | Level validation can bound entity dereferencing. The application implements the corresponding entity-data retrieval. | Guidance |
| Trust and limits | Authenticate separately, supply trustworthy normalized data, and bound input sizes. Cedar policies perform no I/O. | Guidance |

See [Validation](https://docs.cedarpolicy.com/policies/validation.html),
[Schema](https://docs.cedarpolicy.com/schema/schema.html),
[Templates](https://docs.cedarpolicy.com/policies/templates.html),
[JSON format](https://docs.cedarpolicy.com/policies/json-format.html),
[Level validation](https://docs.cedarpolicy.com/policies/level-validation.html),
and [Security](https://docs.cedarpolicy.com/other/security.html).

## Conflict examples

| Applicable results | Final Cedar decision |
| --- | --- |
| One permit, no forbid | Allow |
| One role permits; another grants nothing | Allow |
| Direct-role permit and group-role forbid | Deny |
| Broad forbid and specific permit | Deny |
| No satisfied permit or forbid | Deny |
| Permit succeeds; forbid errors | Allow, with error diagnostics, unless the application rejects it |

These results describe Cedar evaluation, not approval of any application's role
matrix. Match the SDK's supported language features and extensions across policy
authors, validators, and evaluators. Review the official
[best-practice index](https://docs.cedarpolicy.com/bestpractices/bp-overview.html)
when extending the model.
