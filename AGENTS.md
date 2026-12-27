# Agent guidance

Wordwell is a local-first, offline vocabulary dictionary PWA. Read `README.md` for product principles and roadmap, and `docs/software-factory.md` for the full workflow.

## Tooling

Use mise tasks for project commands instead of native CLI invocations. Bun is managed by mise (pinned in `mise.toml`) and may not be on `PATH` directly.

- Install dependencies: `mise run install`
- Start the dev server: `mise run dev`
- Typecheck + production build: `mise run build`
- Preview the production build: `mise run preview`
- Regenerate PWA icons: `mise run generate-pwa-assets`

For commands without a task, prepend `mise exec --` to run them with the pinned toolchain, e.g. `mise exec -- bun dev` or `mise exec -- bunx vue-tsc -b`.

In a fresh checkout or worktree, mise may refuse to run until the config is trusted: run `mise trust` once.

## Before working

- Only implement issues that are explicitly triaged: in the GitHub Project's **Ready** status and labeled `agent-ready`. If an issue is ambiguous or under-specified, stop and ask instead of guessing.
- Work in a dedicated git worktree on a new branch, not in the primary checkout. Do not touch unrelated files, staged changes, or another person's uncommitted work (including untracked files).
- Keep changes scoped to the issue and its acceptance criteria. Follow existing structure and style; do not invent broad architecture or dependencies the issue did not ask for.

## While working

- Preserve the product principles: local-first/offline, data in IndexedDB, portable schema (UUID keys, append-only change log where relevant), minimal features.
- Add or update tests with the change. Be especially careful with IndexedDB/Dexie schema upgrades, import/export validation, search behavior, and offline/service-worker behavior; see the testing concerns in `docs/software-factory.md`.
- Never commit secrets, tokens, or personal data. Do not request credentials beyond what is needed to push the branch and open a PR.
- Do not merge, enable auto-merge, approve PRs, or force-push shared branches. Only push your worktree branch and open/update a draft PR.

## Finishing

- Run available validation (lint, typecheck, tests, build). If tooling is not scaffolded yet, say so clearly.
- Open a draft PR using `.github/PULL_REQUEST_TEMPLATE.md`, link the issue (`Closes #N`), summarize how acceptance criteria are met, list validation run, and note data/offline implications.
- Report what changed, what was validated, and any follow-ups or open questions for human review.
