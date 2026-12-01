# Makefile Rules (PART 26)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never make CI call Makefile targets when the CI contract requires explicit commands.
- Never build Go code on the host.
- Never run concurrent make invocations for this project.

## CRITICAL - ALWAYS DO
- Run build, test, and lint commands through the documented Docker toolchain.
- Use stable project-scoped temp, module-cache, and build-cache paths.
- Keep Makefile targets, help, cleanup, and platform builds aligned with AI.md.

For complete details, see AI.md PART 26.
