<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-light.svg" />
    <img alt="fyre" src="https://raw.githubusercontent.com/fyre-project/fyre-brand/main/svg/fyre-lockup-dark.svg" height="64" />
  </picture>
</p>

# View Style Sheets (VSS) Specification

Authoritative specification for **View Style Sheets (VSS) 1.0** — a **UI-framework-agnostic stylesheet language** pairing a CSS-standard outer cascade (`@layer`, `@media`, `@supports`, `@font-face`, `@import`, `&` nesting, selectors, inheritable `--custom-properties` + `var()`/`attr()`) with **ordered native modifier statements** for any UI toolkit.

- **Read the full specification:** [SPEC.md](./SPEC.md) (`v1.0.0-draft`)
- **Companion markup specification:** [View Markup Language (VML) 2.0](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md)
- **Shared Zig mock engine:** [`fyre-project/crane-mock`](https://github.com/fyre-project/crane-mock)
- **Client specification & generator skill:** [`fyre-project/client-spec`](https://github.com/fyre-project/client-spec)

## Responsibility Split

- **VSS Core Engine (Crane / `crane-mock`):** Owns stylesheet fetching & PWA caching, `@import`, `@layer`, `@media`, `@supports` orchestration, `@font-face`, `&` nesting, case-sensitive DOM selector matching, interactive pseudo-classes, two-pass cascade (Phase 1 inherited `--*` tokens, Phase 2 ordered modifier composition + `reset;` + `var()`/`attr()` substitution + unified inline `style="..."` folding), and interned `styleTable` diffs.
- **Native Dialect Renderer:** Owns only its native modifier syntax parser, modifier execution, `@supports (...)` capability probes, and dialect post-processing (§11).

## Registered Media Types & Reference Clients

| Media Type | Purpose | Reference Client |
| --- | --- | --- |
| `text/vss` | Framework-agnostic shared design tokens (`:root { --* }`, `@media`, `@font-face`) | All Fyre clients |
| `text/swiftui+vss` | SwiftUI modifier statements (Apple OS 18–26) | [`fyre-project/fyre-swiftui`](https://github.com/fyre-project/fyre-swiftui) |
| `text/jetpack+vss` | Jetpack Compose `Modifier` & Material 3 statements | [`fyre-project/fyre-jetpack`](https://github.com/fyre-project/fyre-jetpack) ([Dialect Reference](https://github.com/fyre-project/fyre-jetpack/blob/main/docs/vss-jetpack-dialect.md)) |
| `text/qt+vss` | Qt 6 / Qt Quick modifier statements | [`fyre-project/fyre-qt`](https://github.com/fyre-project/fyre-qt) |
| `text/ratatui+vss` | Ratatui terminal style & layout statements | [`fyre-project/fyre-ratatui`](https://github.com/fyre-project/fyre-ratatui) |
| `text/bubbletea+vss` | Bubble Tea / Lip Gloss v2 terminal style statements | [`fyre-project/fyre-bubbletea`](https://github.com/fyre-project/fyre-bubbletea) |

## Versioning

- `SPEC.md` on `main` tracks the active specification at a stable URL (`https://github.com/fyre-project/vss-spec/blob/main/SPEC.md`).
- Frozen point-in-time releases are published via git tags (starting at `v1.0.0-draft`).
