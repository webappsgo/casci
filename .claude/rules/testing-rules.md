# Testing Rules (PART 29, 30, 31)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never treat compilation or a local workflow graph as proof that the application is complete.
- Never run Go tests or builds on the host.
- Never leave test artifacts, logs, screenshots, or generated candidates in the repository.
- Never ship untranslated user-facing text or inaccessible controls.

## CRITICAL - ALWAYS DO
- Add regression coverage for new behavior and run the required test/lint gate.
- Maintain the specified coverage threshold and separate unit, basic, OS, and E2E tiers.
- Use project-scoped temp storage and shared caches; preserve failure artifacts as specified.
- Keep docs and ReadTheDocs navigation current and build docs with strict validation.
- Meet locale integrity and WCAG accessibility requirements.

For complete details, see AI.md PART 29, 30, 31.
