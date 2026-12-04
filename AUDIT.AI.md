# Project Audit

Started: 2026-12-01
Last reviewed: 2026-12-04
Spec version: AI.md, 72,486 lines, SHA-256 `8a6e2feeb360d47cd2883f3973bedbfa63165ab9a137f4e62edbc30c193ba2fb`

## Issues Found

- [x] OpenAPI generation derived its operations from AI.md and IDEA.md rather
  than code annotations implementing their route contract; it now generates
  OpenAPI from the code-owned operation catalog.
- [x] Build, test, and CI generator commands wrote API artifacts into the
  checkout; they now generate temporary candidates and compare snapshots.
- [ ] MCP/OpenAPI request-body contracts remain incomplete. The committed
  snapshot still contains 18 `x-schema-incomplete` markers, and
  `src/swagger/generate.go` emits an unconstrained object whenever an operation
  has no request schema. This leaves tools without the input contract required
  by AI.md PART 11's MCP operation parity and PART 14's request/response schema
  contract.
- [x] MCP tool dispatch now re-enters the configured in-process request stack,
  preserving middleware before invoking the existing route handler.
- [x] GraphQL omitted the public security overview, policy, and researcher
  acknowledgment reads; schema, resolver, server callbacks, and snapshots now
  expose those reads. Candidate generation passes.
- [x] CLI, API, WebUI, and lifecycle restore flows consume the AI.md
  project-scoped backup password variables and carry the separately supplied
  scheduled password for encrypted restore.
- [ ] `RouteRegistry` is not the live route source. `NewRouteRegistry` is only
  called by its unit tests; production routes in `src/server/server.go` and
  other server files mount directly on `s.router`. This violates AI.md PART 14
  lines 23849-23850 and 29888-29926, which require one registered route value
  to drive mounting, OpenAPI, llms.txt, text serialization, and route drift.
- [x] Dynamic public user profiles are included in sitemap output with weekly
  frequency and priority 0.6. `ListPublicProfileUsernames` selects active,
  non-admin accounts whose visibility is public; sitemap generation path-escapes
  each username and applies the configured robots allow/deny rules.
- [x] CORS limits Tor responses to the active onion origin and narrows wildcard
  policy using configured domains and trusted-proxy hosts. Learned origins now
  persist, expire daily, share the resolved list with CSP `connect-src`, and
  are capped at 1,000 rows. Cluster-version propagation remains incomplete.
- [ ] Cluster node lifecycle is incomplete against the IDEA.md route contract
  and AI.md PART 34 lines 67784 onward. The API inventory requires secure join,
  bootstrap, heartbeat/capacity reporting, drain and leave. The current
  `src/server/cluster_nodes.go` and `src/node/handlers.go` provide worker-node
  registration and management, but there is no cluster join/bootstrap payload
  handler or leave handler for the lifecycle documented in IDEA.md.
- [ ] Configuration writes and cluster sync are documented as unfinished in
  `docs/configuration.md`, although AI.md PART 5 lines 8685 and 8759 and PART
  10 line 15856 require source-aware writes and database-backed shared-setting
  synchronization. The docs also say admin/API writes target named drop-ins
  without source selection, contrary to that contract.
- [x] The admin `/agents/{name}` route now renders an owner-scoped detail
  page with persisted peer IP, heartbeat uptime, interval-based sample health,
  connected duration, tag/token/removal controls, and ordered `/report`
  sample ingestion.
- [x] Agent install commands now use the validated request origin, honor the
  configured or trusted request base path, return no guessed origin when
  resolution fails, and pipe the token to `--token-file -` rather than expose
  it in process arguments. The agent rejects `--token`, reads a bounded token
  line from stdin or a private owner-checked file, and saves enrollment tokens
  in owner-only `agent.yml`.

## Sync Required

- [x] `docs/development.md` described removed Makefile targets, stale output
  paths, and an outdated coverage status.
- [x] `README.md` documented a Makefile target forbidden by PART 26; it now
  lists only the supported build and test commands.
- [ ] `docs/configuration.md` explicitly says its exhaustive key-by-key
  reference is incomplete. AI.md PART 5 lines 8661-8685 and PART 30 line
  54125 require every option, including type, default, restart behavior and
  meaning, plus the documented source-aware write and cluster-sync behavior.
  The current guide also describes those writes and synchronization as
  implementation limits instead of documenting the required operator behavior.
- [x] `docs/agents.md` and `docs/index.md` now document the current agent
  setup/configuration and provide the required Quick Start and Features
  sections.
- [x] `docs/admin.md` described missing node pages after settings/detail routes
  were added; the page and API limitations are now documented.

## Completed

- `Makefile`: removed the extra `dev` target and moved test temporary files to
  the private project-scoped `runs` directory.
- `docs/development.md`: synchronized the target list, artifact paths, and
  fixed coverage threshold.
- `README.md` and `docs/development.md`: removed the unsupported `make dev`
  target and kept the published target lists aligned with PART 26.
- `docs/configuration.md`: added the required configuration guide sections,
  platform/container paths, precedence example, environment tables, terminal
  output preferences, cluster key groups, and current implementation limits.
- `src/config/config.go`: changed backup password override to the
  project-scoped environment variable specified by AI.md.
- `src/config/config_test.go`: added a regression test for backup password
  override precedence.
- `src/config/config.go`: branding updates now write to `server.d/branding.yml`,
  startup detects legacy branding in `server.yml`, and server config rewrites
  omit branding. SEO configuration now feeds shared page metadata, canonical
  links, social tags, fail-closed per-route robots metadata, noindex headers,
  and validated branding image assets. Legacy server SEO settings migrate to
  `server.d/branding.yml`. Route directives also honor the
  configured robots allow/deny rules, the head emits Twitter site attribution
  and JSON-LD WebSite data, and verified search-engine/service tags are
  validated before rendering. The verification editor, secure remote image
  fetching and cache, local image limits, sitemap limits/splitting, and
  contrast-adjusted theme/accent runtime CSS are now implemented. Dynamic
  sitemap entries, sitemap image locations, public feed items, and image
  upload/scaling remain open.
  Regression tests cover canonical writes, legacy detection, assets, and pages.
- `src/server/server.go` and `src/graphql/`: added the public GraphQL security
  read callbacks and server integration; generated GraphQL snapshots pass the
  temporary candidate comparison.
- `src/swagger/`: made the code-owned operation catalog the OpenAPI source and
  moved the embedded JSON snapshot to `openapi.json` as specified.
- Singular package directories and `src/server/metrics/` now match AI.md's
  naming rules; import aliases preserve existing call-site identifiers.
- `src/client/main.go`: made `--color` default to `auto` while preserving
  environment and config fallback when the flag is not explicitly supplied;
  client login success output now applies the configured TTY color and emoji
  preferences while JSON responses stay plain.
