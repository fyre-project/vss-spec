<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-light.svg" />
    <img alt="fyre" src="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-dark.svg" height="64" />
  </picture>
</p>

# View Style Sheets (VSS) Specification

Authoritative specification for **View Style Sheets (VSS)** — a **UI-framework-agnostic stylesheet language** pairing a CSS-standard outer cascade (`@layer`, `@media`, `@supports`, `@font-face`, `@import`, `&` nesting, selectors, inheritable `--custom-properties` + `var()`/one-way `attr()`) with **ordered native modifier statements** for any UI toolkit.

- **Read the full specification:** [SPEC.md](./SPEC.md)
- **Companion markup specification:** [View Markup Language (VML)](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md)
- **Shared Zig mock engine:** [`fyre-project/crane-mock`](https://github.com/fyre-project/crane-mock)
- **Client specification & generator skill:** [`fyre-project/client-spec`](https://github.com/fyre-project/client-spec)
- **Crane web engine:** [`crane-casa/crane`](https://github.com/crane-casa/crane)

## Responsibility Split

- **VSS Core Engine (Crane / `crane-mock`):** Owns stylesheet fetching & PWA caching, `@import`, `@layer`, `@media`, `@supports` orchestration, `@font-face`, `&` nesting, case-sensitive DOM selector matching, interactive pseudo-classes, two-pass cascade (Phase 1 inherited `--*` tokens, Phase 2 ordered modifier composition + `reset;` + `var()`/`attr()` substitution + unified inline `style="..."` folding), and interned `styleTable` diffs.
- **Native Dialect Renderer:** Owns only its native modifier syntax parser, modifier execution, `@supports (...)` capability probes, and dialect post-processing (§11).

## Registered Media Types & Reference Clients

| Media Type | Purpose | Reference Client |
| --- | --- | --- |
| `text/vss` | Framework-agnostic shared design tokens (`:root { --* }`, `@media`, `@font-face`) | All Fyre clients |
| `text/swiftui+vss` | SwiftUI modifier statements (Apple OS 26 and 27) | [`fyre-project/fyre-swiftui`](https://github.com/fyre-project/fyre-swiftui) |
| `text/jetpack+vss` | Jetpack Compose `Modifier` & Material 3 statements | [`fyre-project/fyre-jetpack`](https://github.com/fyre-project/fyre-jetpack) ([Dialect Reference](https://github.com/fyre-project/fyre-jetpack/blob/main/docs/vss-jetpack-dialect.md)) |
| `text/qt+vss` | Qt 6 / Qt Quick modifier statements | [`fyre-project/fyre-qt`](https://github.com/fyre-project/fyre-qt) |
| `text/gtk+vss` | GTK 4 / Libadwaita modifier statements | [`fyre-project/fyre-gtk`](https://github.com/fyre-project/fyre-gtk) |
| `text/iced+vss` | Iced GPU desktop modifier statements | [`fyre-project/fyre-iced`](https://github.com/fyre-project/fyre-iced) |
| `text/gpui+vss` | GPUI desktop modifier statements | [`fyre-project/fyre-gpui`](https://github.com/fyre-project/fyre-gpui) |
| `text/dear-imgui+vss` | Dear ImGui immediate-mode style statements | [`fyre-project/fyre-dear-imgui`](https://github.com/fyre-project/fyre-dear-imgui) |
| `text/lvgl+vss` | LVGL embedded / kiosk style statements | [`fyre-project/fyre-lvgl`](https://github.com/fyre-project/fyre-lvgl) |
| `text/ratatui+vss` | Ratatui terminal style & layout statements | [`fyre-project/fyre-ratatui`](https://github.com/fyre-project/fyre-ratatui) |
| `text/bubbletea+vss` | Bubble Tea / Lip Gloss v2 terminal style statements | [`fyre-project/fyre-bubbletea`](https://github.com/fyre-project/fyre-bubbletea) |

## Checks

`../vml-spec/scripts/check-grammar.py SPEC.md` checks that every example in the specification fits its grammar. It needs Python 3.8 or newer.

## Versioning

- `SPEC.md` on `main` tracks the active specification at a stable URL (`https://github.com/fyre-project/vss-spec/blob/main/SPEC.md`).
- Frozen point-in-time releases are published via git tags.
