# Project Audit

Started: 2026-12-01
Last reviewed: 2026-12-04
Spec version: AI.md, 72,509 lines, SHA-256 `2d418d140b86ee3202ec0117d8a9321370859f7434a725d94463d99000dcd4ef`

## Issues Found

- [x] OpenAPI generation derived its operations from AI.md and IDEA.md rather
  than code annotations implementing their route contract; it now generates
  OpenAPI from the code-owned operation catalog.
- [x] Build, test, and CI generator commands wrote API artifacts into the
  checkout; they now generate temporary candidates and compare snapshots.
- [ ] MCP operations derive from OpenAPI and dispatch substitutes declared
  path parameters. The generator supports OpenAPI 3 request schemas and
  operation-specific media types, and the served document gets a request-
  specific `servers[0].url`; request-body schema coverage remains partial:
  19 of 205 body-bearing operations still have an explicit incomplete-schema
  marker. The generated snapshot was refreshed after adding verified schemas.
- [x] MCP tool dispatch now re-enters the configured in-process request stack,
  preserving middleware before invoking the existing route handler.
- [x] GraphQL omitted the public security overview, policy, and researcher
  acknowledgment reads; schema, resolver, server callbacks, and snapshots now
  expose those reads. Candidate generation passes.
- [x] CLI, API, WebUI, and lifecycle restore flows consume the AI.md
  project-scoped backup password variables and carry the separately supplied
  scheduled password for encrypted restore.
- [ ] Page conformance tests require registered pages to return HTTP 200 and
  render the shared HTML landmarks. PageRegistry exists, but RouteRegistry
  does not own route registration or shared discovery and text metadata; the
  HTML action registry is also incomplete.
- [x] CORS limits Tor responses to the active onion origin and narrows wildcard
  policy using configured domains and trusted-proxy hosts. Learned origins now
  persist, expire daily, share the resolved list with CSP `connect-src`, and
  are capped at 1,000 rows. Cluster-version propagation remains incomplete.
- [ ] Administrator node routes now exist. Settings persist identity and the remove page reports cluster state, but node list/detail still read the legacy worker-node schema, removal is not actionable, and cluster bootstrap, heartbeat data, and the AI.md cluster-node API lifecycle are incomplete.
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
- [ ] `docs/configuration.md` now has the required files, precedence,
  invalid-value, save-location, environment, cluster, and upgrade sections;
  it still lacks the complete key-by-key reference and accurately documents
  incomplete source-aware writes and Cluster Mode synchronization.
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
