---
name: Code Reviewer Router
description: >-
  Routes code review requests to specialized skills based on code vectors.
  Use when a review spans multiple areas (security, Vue, TypeScript, etc.).
  The router loads relevant sub-skills via the `skill` tool and aggregates findings.
---

# Code Reviewer Router

This skill dispatches code review work to specialized skills based on code vectors.

## Workflow

1. **Understand context** — read the diff, identify affected areas (security, Vue, TypeScript, etc.).
2. **Load sub-skills** — use the skill tool to load:
   - `@skill id security` for OWASP, web security, auth, secrets, IndexedDB exposure, service worker risks
   - `@skill id vue-ts` for Vue reactivity, template correctness, IndexedDB/Dexie schema, TypeScript strictness, code smell, DRYness
3. **Run checklists** — each loaded skill provides a concise checklist. Apply it to the changed code.
4. **Aggregate findings** — collect items from each skill, order by severity and location, produce a unified report.
5. **Report** — summarize key issues, reference affected files/lines, and suggest fixes.

## Vector Routing Rules

- **Security vectors**: auth, session management, secrets handling, XSS (v-html, innerHTML), CSP, input sanitization, IndexedDB data exposure, storage security, supply chain risks (bun), unsafe deserialization, third-party library vulnerabilities.
- **Vue/TS vectors**: Vue component structure, script setup, reactivity (ref/reactive/computed), template correctness (v-for keys, emit typing), Vue directives, IndexedDB/Dexie schema versioning, transaction patterns, TypeScript strictness (no implicit any, unknown for untyped), generics, code smell (duplication, DRY violations), bun dependency management.
- **Generic code smell**: duplicated logic, long functions, complex conditionals, speculative generality, dead code, verbose comments, unused imports/variables, non-idiomatic TypeScript, non-standard Vue patterns.

## Output Format

Consolidated report with:
- Key findings grouped by vector (security, Vue/TS, generic)
- Location: file:line for each finding
- Severity: critical, high, medium, low
- Suggested fix or improvement
- Total line count impact (if applicable)

Example finding:
```
1. src/components/HelloWorld.vue:23 — XSS via v-html; use v-text or template literals; potential script injection (−3 lines)
2. src/services/indexeddb.ts:45 — unsafe JSON.parse without reviver; validate data shape; potential prototype pollution (−2 lines)
```

Never flag:
- Input validation, error handling, auth, secrets, accessibility basics, visual polish on user-facing deliverables.
- Tests or asserts proving non-trivial logic.
- User-facing visual polish (layout depth, hero composition, motion).