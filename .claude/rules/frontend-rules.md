# Frontend Rules (PART 16, 17)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO
- Never make JavaScript necessary for core page or form behavior.
- Never render private or authenticated pages from the public offline cache.
- Never omit CSRF protection from state-changing browser forms.
- Never create placeholder public or admin pages.

## CRITICAL - ALWAYS DO
- Use the shared responsive page shell, semantic HTML, theme tokens, and accessible controls.
- Register pages and derive hubs, navigation, and exclusions from the page registry.
- Provide server-rendered POST/redirect flows before optional JavaScript enhancements.
- Protect admin pages and actions with the required server-admin authorization.
- Keep PWA caching privacy-safe and guarantee a real offline/error response.

For complete details, see AI.md PART 16, 17.
