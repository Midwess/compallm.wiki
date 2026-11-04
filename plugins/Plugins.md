[![Colorful city lights through raindrops](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-city-lights-e54345a5ebc8.jpg)](https://unsplash.com/photos/raindrops-on-window-with-city-lights-64tzklnRPf8)

# Organization plugins

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Plugins](https://github.com/Midwess/compallm/wiki/Plugins)

## Status

Implementation: Under development.

The following solution is planned; unresolved requirements are listed below.

## Solution

Extend what models can do through tools and integrations managed by the organization.

- Add, configure, enable, and disable plugins for the workspace.
- Declare each plugin's available tools, required credentials, and requested permissions.
- Control which members and conversations may use a plugin.
- Distinguish reading information from actions that change external systems.
- Support confirmation before sensitive external actions, according to organization policy.
- Show tool activity, results, failures, and action history.
- Manage plugin versions and revoke access when an integration is removed.

## Consequences

Enabling a tool does not grant every member permission to invoke it. External actions require the organization's permission and confirmation policies.

## Behavior examples

### Controlled plugin access
The system should restrict plugin invocation according to organization configuration, member access, and plugin permissions.

#### Example: Disabled plugin
- **WHEN** a conversation attempts to invoke a plugin disabled by its organization
- **THEN** the system rejects the invocation without executing the external tool

## Open questions

- Which plugin types are supported first?
- Which external actions require confirmation, and who defines the policy?
- Which plugin capabilities belong in the first release?

## Related pages

- [Product overview](https://github.com/Midwess/compallm/wiki/Product-overview)
