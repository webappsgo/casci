# CASCI documentation

CASCI is a Go CI/CD application server under active development. These pages
describe the implementation in this repository; they distinguish available
routes and components from planned product capabilities.

## Start here

- [Install CASCI](installation.md) with the provided Docker Compose files or a
  locally built binary.
- Review [configuration](configuration.md) before exposing an instance.
- Use the [API reference](api.md) for the currently mounted HTTP routes.
- Read the [security notes](security.md) before running pipelines from
  untrusted repositories.

## Current application surface

The server exposes a public web shell, local and configured external sign-in,
user profile/security/preferences/help pages, user infrastructure and budget
pages, an admin dashboard and configuration sections, versioned API handlers,
health and readiness endpoints, Swagger UI, GraphQL, MCP, webhooks, and
Jenkins-shaped compatibility endpoints. It includes coordinated security
report intake and review. The browser shell has an installable PWA with
versioned static assets, offline fallback for eligible public pages, and an
update prompt only in installed apps. Browser tabs activate worker updates
without a prompt. Static installation instructions and the optional install
button appear only in the Help page. Several subsystems are
incomplete; consult the limitations below and the relevant reference pages
before relying on them.

## Current limitations

- The project is not yet a production-complete replacement for Jenkins or the
  other CI systems whose formats it parses.
- OpenAPI is generated from the route contract. GraphQL provides public,
  read-only health, security overview/policy/thanks, and visibility-filtered
  user-profile reads; writes and non-public reads use REST.
- Public abuse, DMCA, and privacy submissions use CAPTCHA, one-time form and
  review tokens, layered rate/content checks, and two-step confirmation. Delivery
  requires configured SMTP and sends one message to the selected contact role.
- Security reports are encrypted at rest and use the security report workflow;
  maintainer notification with per-admin PGP encryption and the AI.md-defined
  PGP-at-rest policy remain incomplete.
- MCP tool routing covers only a subset of the API and does not yet implement
  all required token scopes, rate limits, or audit integration.
- Build isolation, multi-user isolation, workload fairness, provider
  provisioning, and several security controls remain incomplete.
- Shell completion, native service lifecycle commands, and backup and restore
  maintenance commands are implemented. Windows service accounts cannot
  install updates; an elevated manual update can replace the binary and
  coordinate the service stop and restart. Automatic recovery after an
  unhealthy Windows service start remains unavailable. See the [CLI](cli.md)
  and [service](services.md) references for platform support.
- The configured test gate requires at least 60% statement coverage; run
  `make test` for the current result.

## Documentation pages

- [Installation](installation.md)
- [Configuration](configuration.md)
- [API reference](api.md)
- [API quick reference](api-quickref.md)
- [CLI reference](cli.md)
- [Agent management](agents.md)
- [Admin panel](admin.md)
- [Security](security.md)
- [Integrations](integrations.md)
- [Service installers](services.md)
- [Development](development.md)
- [Translation guidance](translating.md)

The official site is [https://casci.casapps.us](https://casci.casapps.us).

## Links

- [Repository](https://github.com/webappsgo/casci)
- [Official site](https://casci.casapps.us)
- Swagger UI route: `/server/docs/swagger`
- GraphiQL route: `/server/docs/graphql`

Runtime routes are shown as text because this documentation is hosted on
Read the Docs; a root-relative link would open on the documentation host.
