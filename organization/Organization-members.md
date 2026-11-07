![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Membership administration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Organization](https://github.com/Midwess/compallm/wiki/Organization) → Membership administration

Membership records associate users with an organization, direct roles, and groups.
Role/group assignment relations and protected built-in identities follow
[role storage](https://github.com/Midwess/compallm/wiki/Authorization-role-storage).
Owner assignments identify ownership; custom role names do not. Administration operations are planned; their authorization and persistence contracts remain unresolved.

Member queries operate within the current organization. Membership creation times and presence activity are not recorded; do not infer joined dates or last-seen activity from IDs.

Removing membership changes access to organization resources. Permissions, self-removal, owner removal, and the requirement to retain an owner must be defined before exposing removal operations. Invitations, role changes, member visibility, search, and activity tracking also remain unresolved.

Per-member usage budgets are governed by the [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway-member-limits), independently of membership role. See [organization architecture](https://github.com/Midwess/compallm/wiki/Organization).

The accepted [permission architecture](https://github.com/Midwess/compallm/wiki/Authorization)
includes custom roles and groups, scoped enforcement, and atomic invalidation of
affected sessions when grants or group membership change. Implementation is
planned. Exact delegation, role-assignment, private-resource, and last-owner
policies must be accepted before the corresponding management writes are exposed.
