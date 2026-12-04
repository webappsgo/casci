# Project SPEC

Project: tachyonci
Role: Efficient loader for AI.md

⚠️ **THIS FILE IS AUTO-LOADED EVERY CONVERSATION. FOLLOW IT EXACTLY.** ⚠️

Purpose:
- This file is a short loader for the most important project rules.
- AI.md is the implementation source of truth.
- IDEA.md defines product behavior; SPEC.md activates optional AI.md PARTs.
- For full details, read the relevant sections in those files.

## FIRST TURN - MANDATORY

On every new conversation or after a context-compacted message:
1. Read the relevant `.claude/rules/*.md` for the current task.
2. Read the applicable AI.md PART and IDEA.md product requirements.
3. Never assume or guess; verify against the specs and current code.

## Asking Questions

- Continue through work already authorized; do not ask permission to continue.
- Ask only when a material product decision is missing, multiple approaches change behavior, an action is destructive, or AI.md requires confirmation.
- Search AI.md, IDEA.md, and repository state before asking.
- Never guess product behavior or invent features.

## Before ANY Code Change

1. Read the relevant AI.md PART and current file.
2. Search for reusable code and existing tests.
3. Match the specification and preserve existing user changes.
4. Add no stubs, TODO comments, or commented-out code.
5. Update affected docs and TODO.AI.md in the same change.

## Source and Scope

- AI.md is the implementation source of truth; never edit it after project initialization.
- IDEA.md defines the product WHAT and compatibility requirements; do not put implementation mechanics there.
- Optional PARTs are active only when declared in SPEC.md. PART 34 is enabled; PARTS 35 and 36 are disabled.
- Log AI.md defects or contradictions only in the designated SERVER template tracker after searching it.
- Use TODO.AI.md only for unfinished project implementation work.
- Keep project sources and documentation inside this repository unless explicitly directed elsewhere.

## Build and Verification

- Go builds, tests, and binaries run in Docker with `casjaysdev/go:latest`; never run them on the host.
- Use the documented test/lint gate wrapper and shared project-scoped Go caches.
- Test new behavior, run all required gates, and verify actual output before reporting completion.
- Tests and failure artifacts belong in the project temp structure, never in the checkout.
- Keep docs, routes, OpenAPI, GraphQL, MCP, translations, and server pages synchronized.

## Binary Terminology

- Server: `tachyonci`, the main service binary.
- Client: `tachyonci-cli`, the required companion client.
- Agent: `tachyonci-agent`, the build-node agent.
- Server Admin: application administrator, not an operating-system administrator.
- Regular User: owner-scoped account enabled by PART 34.

For complete details, see AI.md PART 0 and the relevant PART for the task.
