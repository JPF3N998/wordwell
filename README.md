# Vue 3 + TypeScript + Vite

This template should help you get started developing with Vue 3 and TypeScript in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about the recommended Project Setup and IDE Support in the [Vue Docs TypeScript Guide](https://vuejs.org/guide/typescript/overview.html#project-setup).

## OpenCode GitHub Agent PR Reviews

This project configures automatic PR reviews via the OpenCode GitHub App.

### Workflow

A GitHub Actions workflow at `.github/workflows/opencode-review.yml` runs on `pull_request` events (`opened`, `synchronize`, `reopened`, `ready_for_review`). It uses the OpenCode GitHub App (installed via OIDC token exchange) to post reviews as `opencode-agent[bot]`, ensuring all agent activity is attributed to the app identity rather than a personal GitHub account.

### Setup Steps

1. **Install the OpenCode GitHub App**: Visit https://github.com/apps/opencode-agent and install the app on this repository (org-level install preferred for future repo coverage).

2. **Add the workflow file**: The workflow file `.github/workflows/opencode-review.yml` is already included in this repository.

3. **Configure the API key secret**: Add a repository secret named `OPENROUTER_API_KEY` under **Settings → Secrets and variables → Actions**. This should contain your OpenRouter API key (starts with `sk-or-v1-...`). **No personal GitHub token or PAT should be added to secrets.**

4. **Optional: Pin action version**: For supply-chain safety, you can pin `anomalyco/opencode/github` to a specific commit SHA instead of `@latest`.

### Permissions

The workflow declares the minimum required permissions:
- `contents: read` — for checking out code
- `pull-requests: read` — for reading PR state
- `issues: write` — for posting review comments
- `id-token: write` — required for the GitHub App OIDC-to-installation-token exchange

### Identity

All review activity is posted under the GitHub App identity `opencode-agent[bot]`. If the app-token exchange is unavailable, reviews post as `github-actions[bot]` — still not a personal account, but without the `opencode-agent` identity.

### Acceptance Criteria (for triage)

- [ ] OpenCode GitHub App is installed on this repository (or the org).
- [ ] `.github/workflows/opencode-review.yml` exists on the default branch.
- [ ] `OPENROUTER_API_KEY` is configured as a secret; no personal `GITHUB_TOKEN`/`PAT` is used for posting
- [ ] Workflow declares `id-token: write` and does not override the app-token exchange
- [ ] A test PR receives a review from `opencode-agent[bot]`, not from a human account
- [ ] Workflow permissions are limited to the minimum listed above
- [ ] (Optional) Workflow action version is pinned to a SHA