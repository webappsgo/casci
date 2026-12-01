# API Rules (PART 13, 14, 15)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never add an undocumented route or return an ad-hoc response envelope.
- Never include INTERNAL routes in OpenAPI, GraphQL, MCP, or llms.txt.
- Never serve an API document that describes disabled routes as available.

## CRITICAL - ALWAYS DO
- Use versioned routes, canonical JSON/error formats, request IDs, and documented middleware order.
- Keep route inventory, router, OpenAPI, GraphQL, MCP, and generated snapshots in sync.
- Enforce authentication, validation, rate limits, and ownership at each applicable route.
- Keep health, readiness, and liveness semantics distinct and accurate.
- Validate and manage TLS certificates according to the documented lifecycle.

For complete details, see AI.md PART 13, 14, 15.
