# Docker Rules (PART 27)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never require a host Go installation or persist build artifacts in the image runtime layer.
- Never run application workloads with broader privileges than required.
- Never make optional overlay daemons mandatory for startup.

## CRITICAL - ALWAYS DO
- Use multi-stage builds, static binaries, minimal runtime dependencies, and health checks.
- Keep production, development, test, and all-in-one images consistent with their documented roles.
- Preserve correct volume paths, ownership, signals, and graceful shutdown behavior.
- Pin image digests where required and keep Compose files current.

For complete details, see AI.md PART 27.
