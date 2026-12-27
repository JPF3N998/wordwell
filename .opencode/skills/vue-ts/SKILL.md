---
name: Vue/TS Code Quality Reviewer
description: >-
  Specialized code quality review for Vue components, TypeScript correctness,
  IndexedDB/Dexie schema, DRYness, code smells, and bun dependency management.
---

# Vue/TS Code Quality Reviewer

Checklist for Vue/TS code quality, TypeScript strictness, IndexedDB correctness,
and code smell detection.

## TypeScript Correctness

1. **`noImplicitAny`** — ensure no implicit `any` types; use explicit types or `unknown` for untyped data.
2. **`strictNullChecks`** — no `x ? x : null` patterns; use `?.` optional chaining or `!` only with evidence.
3. **Generics** — typed generics over `any`; `Array<Item>` not `any[]`; reify TypeScript interfaces at runtime if data crosses boundaries (IndexedDB).
4. **`readonly`** — properties marked `readonly` where mutation is unintended; immutable state patterns.
5. **IndexedDB schema** — Dexie `version` migrations preserve existing entries; UUID keys maintained; schema version bump follows semver; no silent data loss on upgrade.
6. **`unknown` vs `any`** — `unknown` for untrusted input; `any` only when truly necessary and justified.
7. **Type predicates / discriminated unions** — narrow correctly; avoid `typeof` cascades without exhaustiveness checking.
8. **Overload signatures** — correctly ordered; no dead overloads; call site satisfies at least one.
9. **Index signatures** — avoid `{[key: string]: any}`; prefer specific types or `Record<key, type>`.
10. **Utility types** — `Partial`, `Required`, `Pick`, `Omit` used where appropriate; `Exclude`/`Extract` for narrowing.

## Vue Component Correctness

1. **`script setup`** — `<script setup>` used; reactivity refs declared at top level; `defineProps`/`defineEmits` with explicit types.
2. **Reactivity** — `ref()` for primitives; `reactive()` for objects; `computed()` for derived state; avoid mixing `ref`/`reactive` without reason.
3. **Template correctness** — `v-for` has explicit `key` (not `index` unless justified); `v-if`/`v-else` ordering correct (v-if higher than v-for); no `v-for` with `v-if` on same element (use computed).
4. **Component props** — `defineProps` with types; required props marked; `default` values where appropriate; prop validation (custom validators or Zod/yup if heavy).
5. **Emits** — `defineEmits` with explicit event types; no bare string events without type.
6. **Slot correctness** — named slots typed; default slot content typed; slot props where applicable.
7. **Composition API** — `setup()` returns what's used in template; no unused return values; `inject`/`provide` typed.
8. **`<script>` exports** — no runtime module-level code without reason; side effects guarded.

## IndexedDB / Dexie Correctness

1. **Schema version** — `db.version(1)` or bumped on each migration; migration function compares old vs new schema.
2. **Transactions** — `db.transaction('rw', db.table)` for writes; `readonly` for reads; `ignoreDisabled` only when needed.
3. **Key path** — UUID v4 generated client-side; `KeyPath` set; no duplicate keys without explicit handling.
4. **Migration data preservation** — old entries migrated; `bulkPut` with `key` option where needed; no silent drops.
5. **Error handling** — `db.on('error', ...)` and `db.on('popup', ...)` handled; user-facing messages for quota exceeded.
6. **Type safety** — Dexie types match schema; `db.table()` returns typed collection; `getByKey` validated.
7. **Offline resilience** — read/write patterns work offline; queue changes for sync when online; no blocking UI on IndexedDB ops.
8. **Garbage collection** — no unbounded growth; cleanup on component unmount; `db.clear()` guarded.

## Code Smell & DRYness

1. **Duplicated logic** — same function/class pattern in >2 places; extract to shared utility; test the extract.
2. **Long functions** — >30 lines; consider extract into smaller named functions; each function does one thing.
3. **Complex conditionals** — `if/else` chains >3 levels; early returns/guards; `switch` with exhaustive typing.
4. **Unused imports/variables** — `import` not used in module; `const`/`let` reassigned or never read; `TSLint`/`ESLint` rule: `no-unused-vars`.
5. **Dead code** — commented-out blocks, `TODO`/FIXME without revisit trigger; `honey-debt` markers tracked.
6. **Speculative generality** — abstractions for "might need it later"; YAGNI; one abstraction per concrete use case.
7. **Single-caller abstractions** — one function calling one other; inline if only caller; consider removing layer.
8. **Verbose comments** — comments that restate what code already says; replace with expressive identifiers.
9. **Magic numbers/strings** — replaced with `const`/`enum`/`config`; documented meaning.
10. **bun dependency sprawl** — no new dependency for <5 lines; use stdlib/language native first; check `bun.lock` for existing solution.

## Output Format

Numbered findings per file:line with severity:
```
N. path:line — <issue>: <description>; <suggested fix> (−N lines)
```
Group by category: TS, Vue, IndexedDB, Smell. End with `Total: N findings across M files, S severity.`

Never flag:
- Input validation, error handling, auth, secrets (security skill covers those).
- Accessibility basics and visual polish (layout depth, hero composition, motion).
- User-facing polish not related to code quality/maintainability.