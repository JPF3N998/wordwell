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
