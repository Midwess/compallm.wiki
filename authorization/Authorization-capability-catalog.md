# Permission capability catalog

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Capability catalog

## Status and boundary

This is a proposed enterprise capability vocabulary for review, not an accepted built-in-role grant matrix or implemented server catalog. It covers current Compallm feature plans, including features whose APIs remain planned. Task #55 must settle the exact action names, resource attributes, grants, delegation, last-owner protection, and private-content rules before enforcement or management writes ship.

Every capability is evaluated against the actual resource and active organization. A resource filter changes which capabilities are being inspected; filtering cannot add, revoke, or broaden authority. For the first release, model.read and model.use cover all models in the active organization. Individual-model grants are deferred. Selected plugin resources require explicit identity constraints. Conversations and notebooks retain ownership/sharing checks rather than granting access to every private record.

Provider management and credential replacement never expose stored credentials. There is no provider-secret read/export capability: decryption is an internal integration operation. API-key inspection returns non-secret metadata; key delegation cannot exceed the issuing membership.

## Naming prerequisite

The [controlled vocabulary](https://github.com/Midwess/compallm/wiki/Authorization-cedar-vocabulary)
owns new identifier spelling and operation meanings. The entries below remain
proposed and require reconciliation of plural subresources, scope suffixes,
`manage`/`configure` operations, and list actions before schema publication.
They are not an independently accepted naming registry.

## Proposed capabilities

### Models

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `model.read` | View models | All models |
| `model.use` | Use models | All models |
| `model.create` | Create models | Active organization |
| `model.update` | Edit models | All models |
| `model.delete` | Delete models | All models |
| `model.routes.manage` | Manage model routes | All models |
| `model.pricing.manage` | Manage model pricing | All models |

### Providers

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `provider.read` | View provider configuration | All providers |
| `provider.create` | Create providers | Active organization |
| `provider.update` | Edit providers | All providers |
| `provider.delete` | Delete providers | All providers |
| `provider.test` | Test provider connections | All providers |
| `provider.credentials.replace` | Replace provider credentials | All providers |

### Conversations

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `conversation.read` | View conversations | Owned or shared |
| `conversation.create` | Create conversations | Active organization |
| `conversation.update` | Edit conversations | Owned or shared |
| `conversation.delete` | Delete conversations | Owned or shared |
| `conversation.share` | Share conversations | Owned or shared |

### Notebooks

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `notebook.read` | View notebooks | Owned or shared |
| `notebook.create` | Create notebooks | Active organization |
| `notebook.update` | Edit notebooks | Owned or shared |
| `notebook.sources.manage` | Manage notebook sources | Owned or shared |
| `notebook.delete` | Delete notebooks | Owned or shared |
| `notebook.share` | Share notebooks | Owned or shared |

### Plugins

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `plugin.read` | View plugins | All plugins |
| `plugin.install` | Install plugins | Active organization |
| `plugin.configure` | Configure plugins | All plugins |
| `plugin.execute` | Use plugin tools | Selected plugins |
| `plugin.remove` | Remove plugins | All plugins |

### Usage & limits

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `usage.read.own` | View own usage | Own usage |
| `usage.read.organization` | View organization usage | Active organization |
| `usage.limits.manage` | Manage spending limits | Active organization |

### Members

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `member.read` | View members | Organization members |
| `member.invite` | Invite members | Active organization |
| `member.roles.assign` | Assign member roles | Organization members |
| `member.remove` | Remove members | Organization members |

### Roles

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `role.read` | View roles | Organization roles |
| `role.create` | Create roles | Active organization |
| `role.update` | Edit roles | Custom roles |
| `role.delete` | Delete roles | Custom roles |
| `role.assign` | Assign roles | Organization roles |

### Groups

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `group.read` | View groups | Organization groups |
| `group.create` | Create groups | Active organization |
| `group.update` | Edit groups | Organization groups |
| `group.members.manage` | Manage group members | Organization groups |
| `group.roles.assign` | Assign group roles | Organization groups |
| `group.delete` | Delete groups | Organization groups |

### API keys

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `api-key.read` | View API key metadata | Own membership |
| `api-key.create` | Create API keys | Own membership |
| `api-key.revoke` | Revoke API keys | Own membership |

### Organization

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `organization.read` | View organization settings | Active organization |
| `organization.update` | Edit organization settings | Active organization |
| `organization.delete` | Delete organization | Active organization |

### Audit log

| Action | Capability | Resource boundary |
| --- | --- | --- |
| `audit.read` | View audit events | Active organization |
| `audit.export` | Export audit events | Active organization |

## Publication constraints

Cedar source remains canonical. Accepted writes require Rust parsing, the application-owned schema, organization scope and delegation checks, concurrency guards, and atomic invalidation of affected sessions. A recognized capability or syntactically valid policy alone never authorizes publication. Unknown actions or resource constraints must fail closed in the implemented schema.

The capability vocabulary does not decide which built-in role receives any action. Private-resource access, invitations, credential provisioning/rotation, key scope semantics, destructive-operation retention, and audit export policy remain owning-feature gates. See [policy authoring](https://github.com/Midwess/compallm/wiki/Authorization-policy-authoring), [provider management](https://github.com/Midwess/compallm/wiki/Provider-management), and [membership administration](https://github.com/Midwess/compallm/wiki/Organization-members).
