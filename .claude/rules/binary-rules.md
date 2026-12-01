# Binary Rules (PART 7, 8, 33)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never enable CGO or require a host Go runtime.
- Never run builds or binaries directly on the host when AI.md requires the toolchain container.
- Never disclose setup or API tokens through logs, files, or non-interactive output.

## CRITICAL - ALWAYS DO
- Build static binaries with the specified version, commit, and build metadata.
- Keep CLI flags, maintenance actions, exit codes, and help output synchronized.
- Use the shared client/API models and documented authentication for the CLI and agent.
- Provide the required cross-platform binary targets.

For complete details, see AI.md PART 7, 8, 33.
