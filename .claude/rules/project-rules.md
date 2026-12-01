# Project Rules (PART 2, 3, 4)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never add files or directories outside the allowed project structure.
- Never hard-code platform paths or assume a single operating system.
- Never add runtime dependencies that violate the single-binary requirement.

## CRITICAL - ALWAYS DO
- Preserve required licensing and third-party attribution.
- Resolve config, data, cache, log, backup, and database paths using the platform-aware path package.
- Keep package boundaries and naming consistent with the prescribed project layout.
- Support the documented operating systems and architectures.

For complete details, see AI.md PART 2, 3, 4.
