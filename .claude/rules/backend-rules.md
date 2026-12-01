# Backend Rules (PART 9, 10, 11, 32)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never interpolate untrusted values into SQL or shell commands.
- Never store raw passwords or tokens, weaken tenant boundaries, or expose secrets in logs.
- Never let build workloads access the host or unrestricted network resources.
- Never make Tor or I2P availability a hard startup dependency.

## CRITICAL - ALWAYS DO
- Use parameterized queries, transactions, bounded pools, and idempotent startup schema updates.
- Enforce authentication, authorization, audit, rate, and resource limits at backend boundaries.
- Use the documented security headers, CSRF, CORS, CSP, encryption, and retention rules.
- Keep cluster state and node-local configuration in their specified ownership boundaries.
- Implement graceful degradation for overlay services.

For complete details, see AI.md PART 9, 10, 11, 32.
