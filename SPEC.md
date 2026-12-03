# Project-specific AI.md overrides

## Optional PART activation

- PART 34 Multi-User is enabled in full. IDEA.md requires regular user accounts, user-owned projects, user-managed infrastructure connections, and isolation of user data and workloads.
- PARTS 35 Organizations and 36 Custom Domains are not enabled; IDEA.md does not define organization-owned resources or user/org branded domains.

## User-owned artifact storage contract

- A project may select one storage connection owned by its user. An empty
  selection stores artifacts in the server's local artifact directory.
- A remote artifact records the exact storage connection ID used at write
  time. Reads and deletes resolve that connection under the build owner's
  account; they never substitute the project's current selection.
- A project may change its selected connection. A storage connection cannot
  be updated or revoked while any project is bound to it or any retained
  artifact references it. Once projects are unbound and artifacts are deleted
  or expire, the connection can be changed or revoked.
- Connection credentials remain encrypted and write-only. Remote storage
  endpoints must use HTTPS and reject loopback, private, link-local, and
  metadata-service destinations.
