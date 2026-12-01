# Configuration Rules (PART 5, 6, 12)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never require hand-edited configuration for normal first-run operation.
- Never store credentials in server.yml or expose secret values in logs or API responses.
- Never let environment variables override persisted settings after their documented initialization phase.

## CRITICAL - ALWAYS DO
- Use the exact `server.*` configuration paths and documented defaults.
- Validate settings at load and update boundaries; preserve the last valid runtime configuration on reload errors.
- Store credentials in secrets.yml and protect it with restrictive permissions and encryption where specified.
- Keep application mode behavior and precedence consistent across CLI, environment, and config.

For complete details, see AI.md PART 5, 6, 12.
