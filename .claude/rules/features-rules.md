# Feature Rules (PART 18-23)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never send notification content or credentials to an unconfigured provider.
- Never allow scheduled work to overlap without its specified concurrency guard.
- Never expose private metrics, backups, logs, or security findings to public users.
- Never apply an update without validation, readiness checks, and rollback handling.

## CRITICAL - ALWAYS DO
- Use the documented email templates, SMTP detection, delivery, and preference rules.
- Make scheduled work bounded, observable, and recoverable.
- Apply GeoIP and metrics privacy and access controls.
- Encrypt backups, validate restores, and enforce retention.
- Preserve update recovery state and audit outcomes.

For complete details, see AI.md PART 18-23.
