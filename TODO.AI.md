# CASCI AI.md Alignment

Implementation order follows the dependencies in AI.md: foundation and configuration; identity and data boundaries; server/API and browser flows; pipeline execution and workers; operations and integrations; client/agent; docs and release verification.

## Critical (P0)

- [ ] Fix security and tenant-isolation defects in existing handlers, repositories, middleware, credential storage, build execution, logs, and artifacts against IDEA.md and AI.md PARTS 10, 11, 14, 16, and 34.
- [ ] Complete the first-run server-admin flow, setup-token lifecycle, authentication/session management, and admin-only route protection required by PART 17.
- [ ] Complete remaining build isolation requirements: enforce the configured scratch-disk limit on host-backed workspace/container writable storage, define how an owning user's stored credential is selected, named as a build environment variable, scoped to a pipeline, redacted from output, and revoked/cleaned up at build end (IDEA.md does not define this binding), and remove proxy containers/networks left behind by an unclean server termination. Proxy-only egress now uses a per-build internal network, a dedicated egress network for the isolated proxy sidecar, and `Proxy-Authorization`; it requires Docker Engine 28.0+ for the isolated bridge gateway option and fails closed on older daemons. Fair scheduling, artifact signing, SBOM generation, and default vulnerability/secret/license scans remain incomplete.
- [ ] Replace placeholder/incomplete API behavior with the required versioned REST surface, canonical response/error envelopes, authorization, request IDs, validation, rate limits, and synchronized OpenAPI/GraphQL/MCP routes from PART 14.
- [ ] Complete the server-rendered public and admin page flows, including no-JavaScript forms, CSRF, accessibility, shared shell, preferences/help hubs, page registry, and required admin pages from PARTS 16 and 17.

## High (P1)

- [ ] Complete the remaining exact PART 3 layout, including required client/common/mode/ssl/scheduler/service/admin packages and the server handler/service/model/store/template structure.
- [ ] Complete platform-aware path resolution, mode detection, static binary metadata, the full server/CLI/agent command interface, and runtime lifecycle from PARTS 4, 6, 7, 8, and 24.
- [ ] Implement the complete YAML configuration system, drop-in files, database-backed settings, environment/flag precedence, validation, hot reload, secret-file handling, and admin UI from PARTS 5 and 12. Branding and legacy `server.yml` SEO settings now target `yaml.d/branding.yml`; configured descriptions and SEO metadata reach shared pages, including fail-closed route robots metadata, validated verification tags, Twitter site attribution, JSON-LD WebSite data, sitemap URL limits and splitting, feed title/item-limit settings, secure remote image caching with local asset limits, and branding theme/accent configuration with contrast-adjusted runtime CSS. Dynamic public profile/organization sitemap entries, image-location support, public feed items, image upload/scaling, full area-file migration, and the remaining config requirements are still incomplete.
- [ ] Complete the embedded database schema, PostgreSQL cluster mode, migrations-by-idempotent-startup, connection management, and cluster node protocol from PART 10.
- [ ] Implement all required server security controls, security headers, CSRF/CORS, CSP, audit logging, secret redaction/encryption/rotation, compliance retention, blocklists, GeoIP, and vulnerability data management from PARTS 11, 20, and 34. Learned origins now persist from trusted proxy hosts, feed CORS and CSP `connect-src`, and are pruned daily with a 1,000-row cap; cluster-version propagation remains incomplete.
- [ ] Implement project-format detection and full required CI/CD format parsing/execution, Jenkins compatibility, webhook validation, pipeline scheduling, build logs, artifacts, cancellation, and status reporting from IDEA.md and PARTS 14, 19, and 33.
- [ ] Complete server-rendered pages and matching APIs for projects, builds, nodes, credentials, notifications, security, audit, compliance, preferences, and all admin configuration areas; add page-conformance and route-drift coverage. Project pages now support owner-scoped credential create/update/delete with write-only values. Required admin registry routes are mounted; security keypair controls, acknowledgment management, the standards/control compliance dashboard, tracking and web settings forms/previews, notification policy editing, and moderation activity history/API aggregates remain incomplete. The `/server/{admin_path}/nodes/add` GET page is mounted and localized; its Generate Token and Join Cluster HTML actions are not implemented because AI.md defines no method-specific action rows, tracked in `~/Projects/github/webappsgo/TODO.SERVER.md`. Cluster bootstrap, token lifecycle, heartbeat-backed detail data, self-removal, and user cryptographic credential pages also remain incomplete.
- [ ] Replace scattered direct HTTP registrations with the authoritative RouteRegistry and PageRegistry required by PART 14, including shared API/PAGE/INTERNAL metadata for routing, OpenAPI, llms.txt, text serialization, navigation, sitemap exclusions, and conformance checks.
- [ ] Implement email templates, SMTP detection and delivery, WebUI notification center, preferences, and required security/account messages from PART 18.
- [ ] Implement the scheduler and required periodic work, failure handling, and admin controls from PART 19.
- [ ] Complete maintenance mode from PART 14, including recoverable startup failures, configured self-healing retries, exhaustion audit/notification, disk-pressure cleanup, and successful-recovery checks.
- [ ] Implement system and build metrics, Prometheus output, admin views, and required health/readiness/liveness behavior from PARTS 13 and 21.
- [ ] Implement encrypted backup, restore validation, retention, scheduling, and UI/API management from PART 22.
- [ ] Complete PART 23 updates across platforms: service-aware Windows replacement and rollback with ACL preservation, pending-record owner validation, readiness finalization and rollback audit events, Server Admin failure notifications, and tests; Windows replacement currently fails closed.
- [ ] Implement native service installation and management for supported operating systems, privilege escalation prompts, and safe uninstall behavior from PARTS 24 and 25.
- [ ] Implement Let's Encrypt and local TLS certificate lifecycle, renewal, deployment, and UI/API management from PART 15.
- [ ] Implement Tor auto mode and opt-in I2P overlay behavior with graceful degradation from PART 32.
- [ ] Implement the required CLI client and the CASCI build-node agent, including shared API models, auth, translations, output modes, and cross-platform binaries from PART 33.
- [ ] Complete i18n and locale integrity for every user-facing string, language preferences, and WCAG 2.1 AA accessibility from PART 31; Tor/I2P admin pages and plural locale parity are implemented.
- [ ] Complete multi-user PART 34 because IDEA.md requires regular users, user-owned projects, scoped credentials, and per-user isolation; record the activation in SPEC.md.

## Medium (P2)

- [ ] Complete all required server pages and admin sections to AI.md PARTS 16 and 17, including About, Privacy, Contact, Help, MCP help, Terms, DPO, security policy/thanks, login/setup, dashboard, settings, logs, branding, pages, SSL, network, email, scheduler, backup, metrics, audit, and user security flows. The SEO verification editor is implemented; remaining page gaps are tracked in this item.
- [ ] Replace stale or incomplete public pages, admin pages, templates, static assets, and JavaScript with the shared page shell, theme tokens, responsive layout, semantic markup, and accessible controls specified in PART 16.
- [ ] Complete PWA manifest, service worker, offline shell, update lifecycle, install behavior, and privacy-safe cache rules from PART 16.
- [ ] Complete the required root project files, licenses and dependency attribution, `.gitignore`, `.dockerignore`, scripts, and exact allowed directory structure from PARTS 2 and 3.
- [ ] Complete Makefile targets, version metadata, all eight OS/architecture builds, release checksums/SBOM/provenance, Docker production/development/test images, Compose files, and entrypoint behavior from PARTS 7, 26, and 27.
- [ ] Complete GitHub, GitLab, Gitea, Forgejo, and Jenkins CI/CD definitions, security scanning, pinned actions, workflow policy checks, release flows, and provider-specific parity from PART 28.
- [ ] Expand the existing container, Incus, and browser end-to-end suites to cover every IDEA.md feature; complete missing regression, security, conformance, i18n, API, and compatibility tests from PART 29. The browser runner now preserves failure artifacts under project temp storage and is manually triggerable in GitHub, Gitea, and Forgejo CI.
## Low (P3)

- [ ] Bring README.md, MkDocs navigation, ReadTheDocs configuration, and every docs page current with implemented behavior; add all required docs and translation guidance from PART 30.
- [ ] Synchronize OpenAPI, GraphQL, MCP, CLI help, templates, translations, and docs with the final implemented routes and behavior.
- [ ] Verify the full FINAL CHECKPOINT, all eight build targets, Docker images, documentation build, CI workflow graphs, security gates, and post-push provider run.
