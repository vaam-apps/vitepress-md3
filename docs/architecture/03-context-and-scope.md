# 3. Context and scope

```mermaid
flowchart LR
  author["Site author<br/>[Person]<br/>Writes a project's docs"]
  site["A docs site<br/>[VitePress site]<br/>Imports the config entry and the theme"]
  pkg["vitepress-md3<br/>[npm package]<br/>Config entry and client theme"]
  vp["VitePress<br/>[Peer dependency]<br/>1.6 or 2"]
  mcu["material-color-utilities<br/>[Library, bundled]<br/>Generates the colour scheme"]
  hub["The hub<br/>[GitHub Pages]<br/>Lists every vaam-apps project"]
  author -->|Configures md3: style, seed| site
  site -->|defineMd3Config, theme import| pkg
  pkg -->|Extends the default theme| vp
  pkg -->|Generates tokens at build time| mcu
  pkg -->|Builds| hub
```

| Neighbour                  | What crosses the boundary                                                                                                     |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| A consumer site            | `defineMd3Config` from `@vaam-apps/vitepress-md3/config` in `.vitepress/config.ts`; the theme from `@vaam-apps/vitepress-md3` |
| VitePress and Vue          | Peer dependencies: `vitepress` `^1.6.0 \|\| ^2.0.0-alpha.0`, `vue` `^3.5.0`                                                   |
| `material-color-utilities` | Patched for this repository and bundled into `dist/` for consumers                                                            |
| npm                        | The package, published by `release.yml` after release-please                                                                  |
| GitHub Pages               | The hub, built from `docs/` by `pages.yml`                                                                                    |
