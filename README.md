# Wordwell

A local-first, offline vocabulary dictionary PWA. Data lives in the browser
(IndexedDB); features must earn their place.

## Tech stack

| Tool | Purpose |
| --- | --- |
| [mise-en-place](https://mise.jdx.dev/) | Toolchain management. Bun is pinned in `mise.toml` and installed/activated by `mise`. |
| [Vue 3](https://vuejs.org/) | UI framework, using `<script setup>` single-file components and TypeScript. |
| [Vite](https://vite.dev/) | Dev server and production build tool. |
| [vite-plugin-pwa](https://vite-pwa-org.netlify.app/) | Progressive Web App support: generates the web app manifest and a [Workbox](https://developer.chrome.com/docs/workbox/) service worker (auto-update strategy, offline precache) and registers it in the browser. |

## Requirements

- [mise-en-place](https://mise.jdx.dev/) — on first `cd` into the project, `mise`
  activates the pinned Bun version (see `mise.toml`).

## Getting started

```sh
mise install      # install the pinned toolchain (Bun)
bun install       # install dependencies

mise run dev      # start the dev server (alias of: bun dev)
```

## Production build

```sh
bun run build     # typecheck (vue-tsc) + production build
bun run preview   # serve the production build locally
```

The service worker (`sw.js`) and web app manifest (`manifest.webmanifest`) are
generated during the build. PWA features are active in production builds and
`preview` only; they are not enabled in the dev server.

## PWA assets

App icons are generated from `public/favicon.svg` with
[`@vite-pwa/assets-generator`](https://vite-pwa-org.netlify.app/assets-generator/)
(configured in `pwa-assets.config.ts`, minimal-2023 preset):

```sh
bun run generate-pwa-assets
```

Re-run after changing the source icon and commit the regenerated files in
`public/`.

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
