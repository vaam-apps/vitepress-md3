# 1. Introduction and goals

vitepress-md3 is a Material Design 3 theme for [VitePress](https://vitepress.dev),
published to npm as `@vaam-apps/vitepress-md3`. It is the house style of every
vaam-apps documentation site, and this repository also builds the hub that lists
them all.

## Quality goals

| Goal       | What it means                                                                  | Checked by                                   |
| ---------- | ------------------------------------------------------------------------------ | -------------------------------------------- |
| Readable   | Every text role passes WCAG AA contrast, in light and dark, in both styles     | The contrast matrix in `test/tokens.test.ts` |
| Compatible | A fresh consumer site builds against VitePress 1.6 and 2                       | `scripts/smoke-consumer.sh`, in CI           |
| Themeable  | Theme CSS uses `--md-sys-*` and `--md-custom-*` tokens, never a literal colour | Review ([AGENTS.md](../../AGENTS.md))        |
| Additive   | It extends VitePress's default theme, so a site's `themeConfig` keeps working  | `pnpm docs:build` and the consumer build     |
| Short      | No Markdown page over 2,400 words, about a 10-minute read                      | `scripts/check-page-length.mjs`              |

## Stakeholders

- **Site authors**: the vaam-apps projects that build their docs with the theme.
- **Readers** of those sites and of the hub.
- **Contributors** to the theme ([CONTRIBUTING.md](../../CONTRIBUTING.md)).
