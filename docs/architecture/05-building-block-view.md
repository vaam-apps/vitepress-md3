# 5. Building block view

The package has two halves. `src/node/` is built by tsdown into
`dist/config.mjs` and loaded by Node from a site's `.vitepress/config.ts`.
`src/theme/` is shipped as Vue and TypeScript source and compiled by the
consumer's VitePress. `src/shared/` is imported by both.

| Path          | What                                                             |
| ------------- | ---------------------------------------------------------------- |
| `src/node/`   | `@vaam-apps/vitepress-md3/config` — token generation, built      |
| `src/shared/` | Options, shape, motion and type tokens, used by both halves      |
| `src/theme/`  | `@vaam-apps/vitepress-md3` — the client theme, shipped as source |
| `docs/`       | The vaam-apps docs hub, built with the theme                     |
| `test/`       | Unit tests, and the consumer site the smoke test builds          |
| `scripts/`    | Shape-CSS and logo generators, the consumer smoke test           |

## Inside the halves

| Block               | Path                                    | What it does                                                          |
| ------------------- | --------------------------------------- | --------------------------------------------------------------------- |
| Config entry        | `src/node/index.ts`                     | `defineMd3Config`, and the token exports                              |
| Colour              | `src/node/color.ts`                     | Light and dark schemes from one seed, and the contrast ratio          |
| CSS                 | `src/node/css.ts`                       | The tokens CSS, and the script that applies the saved style           |
| Options             | `src/shared/options.ts`                 | The `md3` options and their defaults                                  |
| Motion, shape, type | `src/shared/motion.ts`, `shape-type.ts` | Spring motion, the corner scale and the type tokens                   |
| Layout              | `src/theme/Layout.vue`                  | The default theme's layout, extended                                  |
| Components          | `src/theme/components/`                 | Project cards and grid, shapes, palette, motion demo, style switch    |
| Styles              | `src/theme/styles/`                     | Component restyles and Expressive-only CSS; `shapes.css` is generated |
| The hub             | `docs/`, `docs/.vitepress/projects.ts`  | The docs site, and the list of projects it shows                      |
