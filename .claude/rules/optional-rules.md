# Optional Feature Rules (PART 34-36)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never implement an optional PART unless IDEA.md defines it and SPEC.md activates it.
- Never treat a regular user as a server administrator or cross tenant boundaries.
- Never expose organization or custom-domain resources outside their owner scope.

## CRITICAL - ALWAYS DO
- Implement every activated optional PART completely and preserve its trust boundaries.
- Enforce user ownership for projects, credentials, builds, logs, and artifacts.
- Keep organization and custom-domain features disabled unless explicitly activated.

For complete details, see AI.md PART 34-36.
