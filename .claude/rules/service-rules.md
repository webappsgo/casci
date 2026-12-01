# Service Rules (PART 24, 25)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never escalate privileges without the documented operator authorization.
- Never remove user data during service uninstall unless explicitly required and confirmed by the specified flow.
- Never leave service-owned processes, files, or runtime resources with unsafe ownership.

## CRITICAL - ALWAYS DO
- Install, start, stop, and update services through platform-native mechanisms.
- Drop runtime privileges after privileged setup and preserve service ACLs and ownership.
- Provide safe service recovery and explicit failure reporting on supported platforms.

For complete details, see AI.md PART 24, 25.
