# HANDOFF

## 2026-11-28 12:08 · claude · deps/security-updates-2026-11 · temporary fresh clone
- Done: cleared all production dependency advisories. `next` 16.4.6, `react`, `react-dom` and `react-server-dom-webpack` 19.3.1, `vite` 8.4.0, `wrangler` 4.169.0, `@cloudflare/vite-plugin` 1.70.2, `vinext` 1.4.7, `@vitejs/plugin-rsc` 0.5.39, `eslint-config-next` 16.4.6, `js-yaml` 4.3.2, `zod` within its range; overrides `postcss` 8.5.34 and `sharp` 0.35.5 under `next`. `action/dist/` rebuilt with `npm run build:action`. `tests/rendered-html.test.mjs` gives Node an empty stand-in for `cloudflare:workers`. The `start` script now runs `vite preview`.
- Validated: `npm ci` and `npm run verify` pass locally (action bundle up to date, 52 unit tests, 3 render tests, 0 production vulnerabilities). `vite preview` serves `/` with 200 and the expected title.
- Open / next: Dependabot PRs #12 to #19 are superseded by this change.
- Risk: the eight manual UI and API checks from AGENTS.md were not run, because no UI, API or contract code changed. Not validated on OpenAI Sites hosting: check a preview deploy before the next production deploy. `vinext start` no longer works under plain Node, because the built worker imports `cloudflare:workers`.
