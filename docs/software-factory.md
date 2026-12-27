# Wordwell software factory

**Status:** proposed workflow specification. The repository is not scaffolded yet (no `package.json`, source code, or CI workflows). This document describes how work should flow once the stack lands; it is not a claim that automation exists today.

The goal is a small, human-directed loop:

> GitHub issues and Project plan the work → local AI coding agents implement explicitly triaged issues in isolated worktrees → agents open draft PRs → GitHub Actions verifies PRs → humans review and merge.

Keep it manual at first. No autonomous polling of GitHub, no agent execution in GitHub Actions, and no agent merge authority.

## Current guidance vs. future implementation

**Today (manual):**

- Issues are written and triaged by a human in GitHub Issues and the GitHub Project.
- A human explicitly marks an issue `agent-ready` and moves it to **Ready** in the Project before an agent works on it.
- Agents run only on a developer's machine, on an explicit issue, in a separate git worktree.
- Agents open draft PRs; humans review and merge.
- Validation is whatever can be run locally. Because the project is not scaffolded, there are no CI checks yet and no workflow files that would fail on missing scripts.

**Later (once the stack is scaffolded):**

- Add PR verification workflows that run the real package scripts (lint, typecheck, unit tests, build, browser tests).
- Consider branch protection on the default branch once checks are stable.
- Add a static PWA release workflow only when there is something to release; keep release separate from PR verification and require human approval.

Do not add placeholder CI workflows before the package scripts they call exist. A red check that only means "not set up" trains people to ignore CI.

## Principles

- **Local-first, offline, minimal:** match the product principles in `README.md`. Data lives in the browser (IndexedDB); features must earn their place.
- **Human in control:** humans plan, triage, review, and merge. Agents implement scoped work and report back.
- **Least privilege:** agents get no secrets, no merge authority, and no write access they do not need. Prefer a fine-grained GitHub token limited to the repository, with only the permissions required to push a branch and open/update a PR.
- **Explicit triage only:** an issue existing in the backlog is not permission to implement it.
- **Small, verifiable changes:** every issue has acceptance criteria; every PR is scoped to one issue and documents validation.
- **No autonomous loops initially:** no scheduled agents, no webhook-triggered agents, and no Actions job that executes untrusted issue/PR text with credentials.

## Workflow

### 1. Plan (issues + Project)

Create issues from the GitHub issue forms so they include a clear problem, scope, area, and acceptance criteria. Add issues to the GitHub Project and set a status:

| Status | Meaning |
| --- | --- |
| **Backlog** | Captured, not prioritized or specified enough for implementation. |
| **Ready** | Scope and acceptance criteria are clear; human triaged. |
| **In Progress** | Claimed by a human or an agent working in a worktree. |
| **In Review** | Draft or ready PR is open for human review. |
| **Done** | PR merged (or work explicitly closed). |

Basic labels:

- `type/feature`, `type/bug`, `type/chore`, `type/docs`
- `area/core`, `area/data`, `area/ui`, `area/pwa`, `area/tooling`
- `triage/needed` — default on new issues; remove when triaged
- `agent-ready` — human approval that a local agent may implement the issue as written

Create the labels in the repository before relying on the issue forms' automatic labels. New issues start with `triage/needed`; apply the appropriate `type/*` and `area/*` labels during human triage, then remove `triage/needed` when the issue is ready or intentionally deferred.

Only issues that are both in **Ready** and labeled `agent-ready` are eligible for agent implementation. If an issue is ambiguous or under-specified, the agent should stop and ask rather than guess.

#### Acceptance criteria

Every feature or bug issue must include testable acceptance criteria (checkboxes or Given/When/Then), plus an explicit out-of-scope note where useful. A bug's criteria should cover both the fixed behavior and a regression test. Issues touching data, persistence, import/export, search, or offline behavior should note the expected test coverage in the Wordwell testing concerns below.

### 2. Implement locally, in an isolated worktree

A developer or agent picks one `agent-ready` issue:

1. Start from an up-to-date default branch in a dedicated git worktree (for example, `git fetch origin` then `git worktree add -b feat/<short-name> ../wordwell-<issue> origin/main`). Do not work directly in the primary checkout.
2. Do not stage, modify, or delete unrelated files or someone else's uncommitted work.
3. Keep the change scoped to the issue and its acceptance criteria. Follow the existing structure and style; do not scaffold broad architecture that the issue did not ask for.
4. Add or update tests alongside the change. If something cannot be tested yet (for example because test tooling is not scaffolded), say so explicitly in the PR.
5. Update the Project status to **In Progress** when work starts.

### 3. Open a draft PR

Open a **draft** PR early and keep it linked to the issue (`Closes #123`). Use the pull request template. The author is responsible for:

- summarizing the change and how it meets each acceptance criterion;
- listing the exact validation commands run and their results, or why a check was unavailable;
- calling out data-schema, offline/service-worker, or import/export implications;
- keeping the branch free of secrets, generated junk, and unrelated edits.

Mark the PR ready for review only when the author believes it is complete; a human moves the Project item to **In Review**.

### 4. Verify

Once the stack exists, GitHub Actions should verify pull requests with the repository's real scripts: lint, typecheck, unit tests, production build, and browser tests for critical flows. Verification workflows must:

- run on `pull_request` (and optionally pushes to the default branch), not on untrusted issue comments;
- use the minimum token permissions (`contents: read` by default);
- not expose secrets to PR code from forks;
- be required by branch protection only after they are stable.

Until those workflows exist, verification is manual: run whatever checks the repository currently provides and document them in the PR. Do not merge a PR with failing or missing checks unless a human explicitly accepts the risk.

### 5. Review and merge (humans only)

A human reviews the diff, acceptance criteria, tests, and risks, and requests changes if needed. Agents do not approve or merge PRs and must not be given merge credentials. After merge, a human moves the Project item to **Done** and closes/links follow-ups.

## AI agent guardrails

- Act only on an explicitly triaged, `agent-ready` issue; work in a separate worktree.
- No autonomous polling of GitHub, no long-running loops, and no execution from GitHub Actions for now.
- Use least-privilege credentials; never commit tokens, signing keys, or user data. Do not request secrets the task does not need.
- Do not merge, enable auto-merge, approve, or force-push shared branches. Push only the worktree branch and open/update a draft PR.
- Ask when requirements conflict with the issue or product principles; do not expand scope silently.
- Prefer boring, local-first implementations: UUID keys, portable schema, append-only changes where relevant.

## Wordwell-specific testing concerns (future requirements)

These are requirements for the test suite once tooling is scaffolded; they are not implemented yet.

- **IndexedDB/Dexie persistence and upgrades:** test repositories against a real browser IndexedDB (with unit-level coverage where practical). Include fixture databases from each prior schema version and assert upgrade paths preserve entries, UUID keys, and change-log history. Test fresh install, upgrade, and failure/rollback behavior.
- **Import/export validation:** round-trip export → import; reject or clearly report malformed JSON, wrong schema versions, missing required fields, duplicate/invalid UUIDs, and truncated backups. Test merging/replacing behavior and that unknown future fields do not silently corrupt data. Ensure exports do not include unintended device metadata.
- **Search:** test matching, ordering/ranking, and edge cases (case, Unicode normalization, punctuation, empty query). For Mandarin, cover hanzi, tone-marked pinyin, per-language senses, and tone-insensitive search.
- **Offline/service worker/PWA:** browser tests with offline mode: first load, cached navigation after going offline, update to a new service worker version, stale cache cleanup, and JSON import/export while offline. Verify the web manifest/installability basics and that the app does not require network calls.
- **Critical flows in a real browser:** capture → search → browse → export/import, using browser automation (for example Playwright) against the built app, with tests deterministic and network-free. Unit tests alone are not enough for IndexedDB, service worker, and storage-upgrade behavior.

## Release (later, separate)

Shipping the static PWA is a separate, human-triggered step once the MVP is ready. Build a static artifact from a merged, verified commit on the default branch, publish it to static hosting, and verify installability and offline use. Release automation, if added, stays separate from PR verification and requires human approval; it is out of scope for the initial workflow.
