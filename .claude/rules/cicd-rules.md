# CI/CD Rules (PART 28)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never expose repository secrets to fork workflows or untrusted code.
- Never weaken test, coverage, secret-scan, dependency, or release gates on any provider.
- Never use floating third-party workflow actions where pinned references are required.

## CRITICAL - ALWAYS DO
- Keep GitHub, GitLab, Gitea, Forgejo, and Jenkins workflows equivalent to the shared contract.
- Run tests and builds in the specified toolchain and use the shared Go caches.
- Verify workflow policy, security scanning, artifacts, and release checksums.
- Check the real provider CI result after a push.

For complete details, see AI.md PART 28.
