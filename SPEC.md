# View Style Sheets (VSS) Specification

**Version:** 1.2.0  
**Status:** Authoritative Specification (supersedes VSS 1.0 Draft)  
**Media Types:** `text/<dialect>+vss` (`text/swiftui+vss`, `text/jetpack+vss`, `text/qt+vss`, `text/gtk+vss`, `text/iced+vss`, `text/gpui+vss`, `text/dear-imgui+vss`, `text/lvgl+vss`, `text/ratatui+vss`, `text/bubbletea+vss`; generic `text/vss`)  
**Companion Specifications:** [View Markup Language (VML) 2.2.0](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md) · [Fyre Native Client Specification v2.0.0](https://github.com/fyre-project/client-spec/blob/main/SPEC.md)

---

## Abstract

View Style Sheets (VSS) is a **UI-framework-agnostic stylesheet language** for styling live native user interface trees (such as VML documents rendered via SwiftUI, Jetpack Compose, Qt 6 Quick, GTK 4, Iced, GPUI, Dear ImGui, LVGL, Ratatui, Bubble Tea, WinUI, or other native toolkits) running inside a web engine (such as [Crane](https://github.com/crane-casa/crane)).

VSS combines two proven ideas without forcing native UI toolkits into an HTML/CSS box model:

1. **A CSS-Standard Outer Layer (Framework-Agnostic):** Case-sensitive selectors, cascade layers (`@layer`), media queries (`@media`), capability queries (`@supports`), web font declarations (`@font-face`), nesting (`&`), interactive pseudo-classes (`:hover`, `:active`, `:focus`, `:disabled`), and inheritable design tokens (`--custom-properties` + `var()`).
2. **Ordered Native Modifier Bodies (Dialect-Defined):** Inside rule blocks, instead of CSS `property: value;` declarations, rules contain **ordered modifier statements** written directly in the target UI framework's native modifier syntax.

Because the outer layer is 100% framework-agnostic, a single browser engine (Crane) can fetch, PWA-cache, parse, match, cascade, resolve tokens, and expose DevTools inspection for **any** native UI framework — while each native client executes only its own real platform modifiers.

---

## Table of Contents

- [Summary of Changes](#summary-of-changes)
1. [Architecture & Design Principles](#1-architecture--design-principles)
2. [Conformance & Security](#2-conformance--security)
3. [Media Types, Loading & PWA Caching](#3-media-types-loading--pwa-caching)
4. [Lexical & Structural Overview](#4-lexical--structural-overview)
5. [Selectors & Case Sensitivity](#5-selectors--case-sensitivity)
6. [Rule Bodies: Tokens vs. Native Modifier Statements](#6-rule-bodies-tokens-vs-native-modifier-statements)
7. [Cascade, Ordering & Composition Semantics](#7-cascade-ordering--composition-semantics)
8. [Custom Properties (`--*`), `var()`, and `attr()` Substitution](#8-custom-properties----var-and-attr-substitution)
9. [At-Rules (`@layer`, `@media`, `@supports`, `@font-face`, `@import`)](#9-at-rules-layer-media-supports-font-face-import)
10. [CSS Nesting (`&`)](#10-css-nesting-)
11. [Dialect Post-Processing Contracts](#11-dialect-post-processing-contracts)
12. [Engine / Renderer Runtime Contract & DevTools](#12-engine--renderer-runtime-contract--devtools)
13. [Error Handling & Recovery](#13-error-handling--recovery)
14. [Formal Core Grammar (EBNF)](#14-formal-core-grammar-ebnf)
15. [Multi-Framework Examples (Non-Normative)](#15-multi-framework-examples-non-normative)

---

## Summary of Changes

### From VSS 1.1.0 to 1.2.0

1. **`attr()`:** Without a type, a number, `true` and `false` stay what they are, and only other values become a text. The type can be written without angle brackets. The type `<url>` is gone: a value from `attr()` is never part of an address. `attr()` and attribute selectors do not see passwords and nonces. An argument that takes the name of an attribute gets the name (§8.3).
2. **Inline styles** behave the same with and without a stylesheet on the page (§7.1, §11).
3. **`@media`:** Every parameter of the client profile is a media feature with the same name (§9.2).
4. **Addresses** are resolved first and checked afterwards, so `../tokens.vss` works. Only `https` is allowed (§2.3).
5. **The grammar** is complete, and all examples of this document are checked against it (§14).
6. **Selectors for forms:** `:required`, `:optional`, `:valid`, `:user-valid`, `:user-invalid`, `:read-only`, `:read-write`, `:in-range`, `:out-of-range` and `:default` are new. `:invalid` follows the checks of a form, and not `aria-invalid` (§5.1).
7. **An attribute holds data, and no code of a dialect.** The type `*` is gone, and `<color>` only takes a color as CSS writes it. The engine writes an `<ident>` as the dialect writes the value with this name, so a page writes `leading` and not `.leading`. An `<angle>` without a unit is a number of degrees (§8.3).
8. **An address in a modifier** is `url("…")`, or `URL(string: "…")` in SwiftUI. In a stylesheet, it is relative to the stylesheet, and the engine completes it before the client gets the statement (§6.2).

### From VSS 1.0 to 1.1.0

1. **Canonical `attr()` Types Unified with VML 2.1.0 (§8.3 & §14):** Added `<length>` and `<boolean>` so VSS 1.1 and VML 2.1 share the exact 8 canonical `attr()` types (`<string>`, `<number>`, `<integer>`, `<length>`, `<angle>`, `<color>`, `<boolean>`, `<ident>`), strictly as one-way downward attribute reads.
2. **Canonical 19 `target` Tokens & Expanded `@media` Features (§9.2):** Aligned `target` with the exact 19 canonical target tokens (`ios`, `ipados`, `macos`, `tvos`, `watchos`, `visionos`, `android`, `android-tv`, `wear-os`, `android-xr`, `linux`, `omarchy`, `windows`, `kiosk`, `automotive`, `watch`, `embedded`, `desktop-sim`, `terminal`; legacy unhyphenated aliases accepted on parse only), added `dynamic-type`, `theme`, `compositor`, `cols`, and `rows` to `@media`, and updated `prefers-color-scheme` to always evaluate concrete resolved `light` or `dark`.
3. **Strict `@media` vs. `@supports` Separation (§9.3):** Moved platform `target` queries out of `@supports` into `@media`, and aligned `@supports` with the boot-time frozen `DialectManifest` elements/modifiers contract.

---

## 1. Architecture & Design Principles

### 1.1 Why Not Plain CSS?

Standard CSS models styling as an **unordered map of `property: value` pairs** targeting an HTML box layout engine (`display`, `margin`, `border`, `padding`, `flex`). That model breaks down on native UI frameworks:

- **Modifier order is semantic, not commutative.** In SwiftUI and Jetpack Compose, applying `padding(16)` *before* `background(blue)` paints a blue background including the 16pt inset; applying `background(blue)` *before* `padding(16)` paints blue only behind the content with 16pt empty margin outside. An unordered CSS property map cannot represent this without inventing synthetic abstractions.
- **Native frameworks have rich, typed, expressive modifiers.** Modifiers accept enums, shapes, materials, gradients, spring animations, platform styles, named slots, and dynamic one-way `attr()` attribute reads that do not map cleanly onto flat CSS properties.
- **Native frameworks already ship first-class layout engines.** Wrapping SwiftUI or Compose in a CSS flexbox/grid re-implementation sacrifices native ergonomics, accessibility, Dynamic Type, haptics, and platform fidelity.

### 1.2 Why Keep CSS's Outer Shell?

While CSS's *property vocabulary* is HTML-specific, CSS's **stylesheet architecture** is battle-tested across the entire web ecosystem:

- Selectors (`#id`, `.class`, `[attr]`, combinators, `:hover`, `:focus`, `:disabled`, `:nth-child`, `:has`) decouple markup from presentation and work directly with every web framework (`class` / `className`, LiveView, htmx, Livewire, Hotwire, React, Svelte).
- `@layer` makes design systems and utility-class workflows deterministic.
- `@media` adapts cleanly to dark mode, reduced motion, dynamic type, orientation, and target device families.
- `@supports` enables clean feature detection across OS versions and platforms.
- `--custom-properties` (`var()`) provide inheritable, themeable, last-writer-wins design tokens.
- Standard HTTP caching, Service Workers, and Cache API cache stylesheets offline automatically.

### 1.3 Core Principles

1. **Framework-Agnostic Core:** The VSS parser, selector matcher, cascade engine, and `--var()` resolver MUST NOT hardcode SwiftUI, Jetpack Compose, or any other UI toolkit's modifier names.
2. **Ordered Functional Composition:** Modifier statements execute in deterministic order — never collapsed into an unordered property bag.
3. **Tokens Override, Modifiers Compose:** Values meant to be overridden across themes, breakpoints, or states use inheritable `--custom-properties`; modifier chains compose in cascade order.
4. **Zero Translation Tax:** Modifier calls inside VSS rule blocks use the exact same dialect grammar as inline `style="..."` attributes in the host markup language (e.g., VML).
5. **No Invented Web Paths:** Fetching, CORS, HTTP caching, Service Workers, `matchMedia`, pseudo-class state, and DevTools inspection flow through the browser engine's standard mechanisms.

### 1.4 Responsibility Boundary (VSS Engine vs. Native Dialect Renderer)

Everything not specific to a UI toolkit is owned by the browser engine (Crane); the native client owns only its own modifier syntax, execution, and platform capability answers:

| Layer | Owner |
|---|---|
| `<link rel="stylesheet">`, `<style>`, `@import`, CORS, HTTP/PWA cache, `Content-Type` dialect filtering | **VSS Engine (Crane)** |
| Outer lexing, `@layer`, `@media`, `@font-face`, CSS Nesting (`&`), brace disambiguation | **VSS Engine (Crane)** |
| Selector indexing, case-sensitive DOM matching, interactive pseudo-classes, incremental invalidation | **VSS Engine (Crane)** |
| Cascade sorting, `reset;`, `--*` inheritance, `var()` & `attr()` expansion, inline `style="..."` folding | **VSS Engine (Crane)** |
| Emitting pre-split / interned per-node modifier statements in `RenderCommit` + DevTools `CSS` domain | **VSS Engine (Crane)** |
| Parsing & applying dialect modifier statements + dialect ordering rules (e.g., SwiftUI `Text`/`Shape` partitioning) | **Native Dialect Renderer** |
| Publishing capability manifest & answering signature-level `@supports (...)` probes (memoized in engine) | **Native Dialect Renderer** |

---

## 2. Conformance & Security

### 2.1 Conformance Keywords

The key words `MUST`, `MUST NOT`, `REQUIRED`, `SHOULD`, `SHOULD NOT`, and `MAY` in this document are to be interpreted as described in RFC 2119.

### 2.2 Conformance Classes

- **VSS Engine (e.g., Crane):** Implements Sections 3–10 and 12–14: fetching, caching, parsing the outer VSS syntax, selector matching, `@layer`/`@media`/`@supports`/`@font-face`/`@import`, `--var()` inheritance & substitution, `attr()` DOM attribute substitution, inline `style="..."` folding, and producing a per-node ordered list of resolved modifier statements.
- **Dialect Renderer (e.g., SwiftUI client, Jetpack Compose client):** Parses and applies the resolved dialect modifier statements for its target UI framework, supplies its capability manifest / answers `@supports (...)` probes, and enforces any dialect post-processing rules (Section 11).

### 2.3 Security & Resource Bounds

Conformant VSS engines MUST enforce:

1. **Maximum `@import` depth:** MUST cap nested `@import` chains (RECOMMENDED: 8) and detect/break `@import` cycles.
2. **Addresses:** An engine MUST parse the address with the [WHATWG URL algorithm](https://url.spec.whatwg.org/), relative to the document or the stylesheet that it is written in, and check the result, not the text. `@import` allows only `https`, and `@font-face` `src: url(...)` only `https` and bounded `data:font/*`. `http` is allowed only if the document itself comes from `http` on the same computer. An address with a user name or a password is never allowed ([client-spec, Section 5.3](https://github.com/fyre-project/client-spec/blob/main/SPEC.md#53-safeattributes-sanitization-contract)). The console says why nothing loads, and does not show the password. The engine MUST check every redirect in the same way, and enforce standard same-origin / CORS policies and the page's Content Security Policy (`style-src` in item 5, and `font-src`). A font is loaded by the client through the engine, so the engine does all of this for it, too ([client-spec, Section 8.2](https://github.com/fyre-project/client-spec/blob/main/SPEC.md#82-standard-capability-ids-canonical-json-schemas--resource-fetchers)).
3. **Bounded parsing & expansion:** MUST enforce bounded nesting depth (RECOMMENDED: 64), bounded `var()` substitution depth/expansion size (preventing exponential "billion-laughs" `--a: var(--b) var(--b)` expansion!), and stylesheet byte budgets.
4. **Iterative evaluation:** Selector matching and stylesheet AST traversal MUST NOT risk call-stack overflow on deep DOM trees or deeply nested rules.
5. **What the Server of a Page Allows:** With the header `Content-Security-Policy`, a server says which styles of its page count. An engine MUST follow it as a browser does, with one difference:
   - **A stylesheet with an address,** in a `<link>` or an `@import`, needs `style-src-elem`, else `style-src`, else `default-src`, also after each redirect. A `<link>` whose `nonce` is in the policy needs nothing else.
   - **A `<style>`** needs `style-src-elem`, else `style-src`. **A `style` attribute** needs `style-src-attr`, else `style-src`, also if a script has set it with `setAttribute`. What counts there is the same as in a browser: `'unsafe-inline'`, or the nonce or the hash of a `<style>`. If a policy has a nonce or a hash, `'unsafe-inline'` does not count any more. The hash of an attribute also needs `'unsafe-hashes'`.
   - **`default-src` does not count for a `<style>` and a `style` attribute.** This is different from a browser on purpose. Many servers send `default-src 'self'` with all of their pages. Here, a `style` attribute holds the modifiers of an element, such as `padding(8)` or `font(.title)`. So a page would lose its whole look, and nobody would know why. It also protects nobody: a modifier cannot send anything to another website, because each address in it is checked by itself. A server that does not want such styles names `style-src`.
   - The console says once for each page what does not count, and which part of the header forbids it.

---

## 3. Media Types, Loading & PWA Caching

### 3.1 Media Types (RFC 6838 / RFC 6839)

VSS uses the `+vss` structured syntax suffix under `text/`:

| Media Type | Meaning |
|---|---|
| `text/swiftui+vss` | VSS stylesheet containing SwiftUI modifier statements |
| `text/jetpack+vss` | VSS stylesheet containing Jetpack Compose `Modifier` statements |
| `text/qt+vss` | VSS stylesheet containing Qt 6 / Qt Quick modifier statements |
| `text/gtk+vss` | VSS stylesheet containing GTK 4 / Libadwaita modifier statements |
| `text/iced+vss` | VSS stylesheet containing Iced GPU desktop modifier statements |
| `text/gpui+vss` | VSS stylesheet containing GPUI desktop modifier statements |
| `text/dear-imgui+vss` | VSS stylesheet containing Dear ImGui immediate-mode style statements |
| `text/lvgl+vss` | VSS stylesheet containing LVGL embedded / kiosk style statements |
| `text/ratatui+vss` | VSS stylesheet containing Ratatui terminal style & layout statements |
| `text/bubbletea+vss` | VSS stylesheet containing Bubble Tea / Lip Gloss v2 terminal style statements |
| `text/<dialect>+vss` | VSS stylesheet for any registered native UI dialect `<dialect>` |
| `text/vss` | Generic VSS stylesheet (dialect-agnostic token sheet such as `@font-face` + `:root { --* }`, or dialect inferred from the requesting document) |

Servers SHOULD serve `.vss` files with `charset=utf-8` (e.g., `Content-Type: text/swiftui+vss; charset=utf-8`).

### 3.2 Document Attachment

A host VML document loads external VSS stylesheets using the standard HTML/web `<link>` element (and MAY embed inline VSS using `<style>`):

```vml
<head>
  <!-- External VSS stylesheet (standard web <link> element) -->
  <link rel="stylesheet" type="text/swiftui+vss" href="/styles/app.vss"/>

  <!-- Inline VSS stylesheet -->
  <style type="text/swiftui+vss">
    .hero { font(.largeTitle); bold(); }
  </style>
</head>
```

> **Note:** VML 1.0's proprietary `<Style url="..."/>` element is dropped in favor of standard `<link rel="stylesheet" href="..."/>` and `<style>` so Crane, Service Workers, `<link rel="preload" as="style">`, and web framework asset helpers work natively with zero custom elements.

`media` on a `<link>` or a `<style>` says for which screens its rules are, wherever the element is. An element with `disabled` styles nothing until the attribute goes. The stylesheets of a page apply in the order in which their elements are written, a `<link>` and a `<style>` alike.

**Dialect Mismatch Rule:** If an external stylesheet declares a specific `Content-Type: text/<dialectA>+vss` that does not match the active renderer's dialect `<dialectB>` (and is not generic `text/vss`), the engine MUST skip applying its modifier rules (emitting an informational diagnostic) rather than feeding foreign modifiers into the wrong UI framework.

### 3.3 HTTP Caching & Progressive Web Apps (PWA)

External `.vss` resources are standard subresources fetched by the browser engine:

- They MUST participate in standard HTTP caching (`Cache-Control`, `ETag`, `Last-Modified`), Service Worker `fetch` interception, and Cache API offline storage.
- Stylesheet requests carry the engine's live `Accept` profile header (Section 4 of VML), enabling optional server-side negotiation when desired.
- Native clients MUST NOT build a separate ad-hoc `.vss` HTTP cache outside the browser engine.

---

## 4. Lexical & Structural Overview

- **Encoding:** UTF-8 (leading UTF-8 BOM ignored).
- **Comments:** Standard CSS block comments `/* ... */` are permitted anywhere whitespace is permitted and are stripped before rule parsing. Unclosed comments run to EOF. Line comments (`//`) are NOT part of VSS Core (preserving `https://...` unquoted URLs safely).
- **Whitespace:** ASCII spaces (`0x20`), tabs (`0x09`), and line breaks (`\n`, `\r`, `\f`) separate tokens. Whitespace inside modifier call arguments is permissive.
- **Case Sensitivity:**
  - **At-rule keywords** (`@media`, `@layer`, `@supports`, `@font-face`, `@import`), **pseudo-class names** (`:hover`, `:focus`), and **ASCII media feature names** (`prefers-color-scheme`, `target`) are ASCII case-insensitive (matching CSS).
  - **Type selectors** (`VStack`, `Button`, `LazyColumn`), **attribute names** (`systemName`, `isOn`), **class names** (`.CardPrimary`), **IDs** (`#MainNav`), **custom property names** (`--accentColor`), and **dialect modifier calls** (`foregroundStyle`, `fillMaxWidth`) are **strictly CASE-SENSITIVE**.

---

## 5. Selectors & Case Sensitivity

VSS adopts CSS Selectors Level 4 syntax with exact case-sensitive element and attribute matching:

### 5.1 Supported Selector Constructs

| Category | Syntax | Notes |
|---|---|---|
| **Type (Element)** | `VStack`, `Button`, `LazyColumn` | **Case-sensitive** exact match against DOM element tag name. |
| **Universal** | `*` | Matches any renderable element in `<body>`. |
| **Class** | `.card`, `.btn-primary` | Matches whitespace-separated tokens in the element's `class` attribute (case-sensitive). |
| **ID** | `#checkout-submit` | Matches element's `id` attribute (case-sensitive). |
| **Attribute** | `[disabled]`, `[role="destructive"]`, `[data-tier^="pro"]`, `[class~="active"]`, `[destination$=".pdf"]`, `[title*="sale" i]` | Exact attribute-name match; supports `=`, `~=`, `\|=`, `^=`, `$=`, `*=` and optional `i` / `s` value flags. |
| **Combinators** | `A B` (descendant), `A > B` (child), `A + B` (next-sibling), `A ~ B` (subsequent-sibling) | Standard CSS tree combinators over the live VML DOM. |
| **Logical** | `:is(...)`, `:where(...)`, `:not(...)`, `:has(...)` | Standard CSS specificity (`:where()` contributes `0`). |
| **Structural** | `:root`, `:first-child`, `:last-child`, `:only-child`, `:nth-child(An+B)`, `:nth-last-child(An+B)`, `:empty` | `:root` matches `<vml>`. A client does not get `<vml>`, so `:root` also matches `<body>`: `:root { bold(); }` makes the whole page bold. In fragment mode, it matches the first element. |
| **Interactive & State** | `:hover`, `:active`, `:focus`, `:focus-visible`, `:focus-within`, `:disabled`, `:enabled`, `:checked`, `:placeholder-shown` | Driven by live DOM state and native input events (`:checked` matches boolean controls whose active state is on, e.g. `isOn="true"` or `checked`. It follows the value of the control, also its `default_value`). Which attributes put an element into a state comes from the client ([client-spec, Section 3.4](https://github.com/fyre-project/client-spec/blob/main/SPEC.md#34-normative-dialectmanifest-schema-c-abi--fyre_wire_v2-binary-format)). `:disabled` also matches an element with `aria-disabled="true"`, and a control inside a disabled element. `:enabled` matches neither, because in VML both are disabled exactly as with `disabled`. It matches every other element, also a `<Text>`. In a browser, it only matches buttons and controls. |
| **Location** | `:target` | Matches the element that the fragment of the address names, such as `#prices`, once a link, a new page, a reload or a step through the history has led there ([client-spec, Section 9.1](https://github.com/fyre-project/client-spec/blob/main/SPEC.md#91-navigationcoordinator-history--covered-pages)). As in a browser, `pushState` and `replaceState` change nothing here. |
| **Forms** | `:required`, `:optional`, `:valid`, `:invalid`, `:user-valid`, `:user-invalid` | They match the controls of [VML, Section 6.5](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#65-forms) as in HTML, also without a form. The first two only match a control that can be empty. `:valid` and `:invalid` match a submit button, too, and a form, which is invalid if one of its controls is. The last two only match a control, once the user has changed its value or has tried to send the form. A control that is never checked, such as a read-only, a disabled or a hidden one, matches none of the last four. `aria-invalid="true"` says nothing about them, but `[aria-invalid="true"]` finds it. |
| **Forms, continued** | `:read-only`, `:read-write`, `:in-range`, `:out-of-range`, `:default`, `:indeterminate`, `:autofill` | As in HTML. `:read-write` matches a text and a date that the user can change, so without `readonly`, `disabled` and `hidden`. `:read-only` matches every other element, also a `<Text>`, so write `TextField:read-only`. `:in-range` and `:out-of-range` match a control that has a range and is checked. Only a text with `type="number"` can be outside, because every other control stays in its range. `:default` matches the submit button that the Return key presses, and a toggle whose attributes switch it on, whatever the user has done since. `:indeterminate` and `:autofill` are known, but match nothing: no toggle is in between, and no toolkit says what the system has filled in. |

### 5.2 Named Slot Pseudo-Element (`::slot(...)`) *(Optional Extension)*

Engines and dialects MAY support `::slot(slotName)` to target direct template-slot children of a host element without requiring extra wrapper classes:

```css
Section::slot(header) {
  /* Targets direct child(ren) with template="header" inside <Section> */
}
```

### 5.3 Specificity Calculation

Specificity follows CSS Selectors Level 4 identically as a 3-tuple `(A, B, C)`:

- `A`: count of ID selectors (`#id`)
- `B`: count of class selectors (`.foo`), attribute selectors (`[attr]`), and pseudo-classes (`:hover`, `:nth-child`)
- `C`: count of type selectors (`VStack`) and pseudo-elements (`::slot(...)`)
- `*`, combinators, and `:where(...)` contribute `(0, 0, 0)`.

---

## 6. Rule Bodies: Tokens vs. Native Modifier Statements

Inside any style rule block `{ ... }`, VSS allows exactly **four** constructs — with zero syntactic ambiguity:

1. **Custom Property Declaration** (begins with `--` followed by `:`):
   ```css
   --surface: #ffffff;
   --card-pad: 16;
   ```
2. **Modifier Statement** (one or more dialect modifier calls, terminated by `;` or closing `}`):
   ```css
   padding(var(--card-pad));
   background(var(--surface));
   /* Chained form is also valid as a single statement: */
   font(.headline).foregroundStyle(.primary);
   ```
3. **Reset Directive (`reset;`)** (clears modifier statements accumulated from lower-cascade rules before this rule; see Section 7.3):
   ```css
   .btn-unstyled {
     reset;
     buttonStyle(.plain);
   }
   ```
4. **Nested Rule or At-Rule** (starts with `&`, combinator, selector followed by `{`, or `@media`/`@supports`; see Section 10).

### 6.1 Unambiguous Tokenization Between Core and Dialect

The VSS Core parser does **not** need to understand SwiftUI or Jetpack Compose argument grammars to parse a `.vss` file:

- When inside a rule block and the next non-whitespace token is `--<ident>` followed by `:`, Core parses a **Custom Property Declaration** up to the balanced top-level `;` or `}`.
- When the next token is the standalone keyword `reset` followed by `;` or `}`, Core emits a **Reset Directive**.
- When scanning forward to the next balanced top-level `;` or `{` or `}`, if `{` is encountered first, Core parses a **Nested Rule**; otherwise Core captures the balanced token sequence up to `;` (or `}`) as an opaque **Dialect Modifier Statement** (recording any `var(...)` and `attr(...)` call spans inside it for Phase 2 substitution!).

**Brace Disambiguation Rule (`{ ... }`):** At statement level inside a rule body, `{` unconditionally opens a **Nested Rule** or nested at-rule block. Any dialect expression containing curly braces `{ ... }` (such as a dictionary literal or inline closure) MUST appear inside balanced parentheses `(...)` or brackets `[...]`; bare trailing-block syntax (e.g., `drawBehind { ... }`) is non-conforming inside VSS rule bodies so VSS Core never requires dialect-specific lookahead to distinguish a nested selector from a modifier call.

This design means **any new SwiftUI OS 27 modifier, Compose 2.0 modifier, or custom app modifier works in VSS with zero changes to Crane's VSS parser**.

### 6.2 Addresses in a Modifier

An address in a modifier is `url("…")` or `src("…")`, in upper or lower case, with one quoted text in it and nothing else. The text can have a label. So `url("logo.png")` is an address, and so is `URL(string: "/report.pdf")` of SwiftUI. A text alone, such as `"/report.pdf"`, is none.

A relative address in a stylesheet is relative to that stylesheet (Section 2.3). The client does not know which stylesheet a modifier comes from, so the engine MUST complete the address before the client gets the statement. This rule is in `https://cdn.example/css/app.vss`:

```css
.report { navigationDocument(URL(string: "/report.pdf")); }
```

The client gets `navigationDocument(URL(string: "https://cdn.example/report.pdf"))`, whatever the address of the page is.

1. **The stylesheet with the modifier counts,** also if an `@import` has loaded it. After a redirect, its last address counts. It does not matter which stylesheet sets a custom property, for a whole address as for a part of one: with `--doc: URL(string: "a.pdf")` in one stylesheet and `navigationDocument(var(--doc))` in another, the second one counts. The same is true for `--doc: "a.pdf"` and `navigationDocument(URL(string: var(--doc)))`, and for a property that the element sets in its `style` attribute.
2. **A `<style>` and a `style` attribute belong to the page.** The engine leaves an address in them as it is written, and the client reads it relative to the page, like one in any other attribute ([client-spec, Section 5.3](https://github.com/fyre-project/client-spec/blob/main/SPEC.md#53-safeattributes-sanitization-contract)).
3. **Some addresses need no stylesheet,** and the engine leaves them as they are written, too: a complete one, such as `https://app.example/a.png` or `data:image/png;base64,…`, an empty one, and one that starts with `#`. It also leaves one that is not valid, and the client refuses it.

---

## 7. Cascade, Ordering & Composition Semantics

This section defines the single most important behavioral difference between CSS and VSS.

### 7.1 Two-Phase Cascade Model

For each renderable element `E` in the DOM, the VSS engine computes its styles in two strictly ordered phases:

#### Phase 1 — Custom Properties (`--*`) (Last-Writer-Wins + Inheritance)

1. Start with the parent element's computed custom property map (for `:root`, start empty).
2. Collect all matching rules containing `--*` declarations and sort by standard CSS cascade precedence (lowest → highest):
   1. **Origin** (user-agent defaults < author stylesheets)
   2. **`@layer` order** (earlier declared layers < later declared layers < unlayered author rules)
   3. **Specificity** `(A, B, C)`
   4. **Source order** (earlier stylesheet/rule < later stylesheet/rule)
   5. **Inline custom properties** (`--*` declarations inside the element's inline `style="..."` attribute, if present)
3. Apply declarations in ascending order; **last declaration for the same `--name` wins**.
4. Replace `var(...)` and `attr(...)` (Section 8) in the values that the element itself sets. This happens on this element, as in CSS, and the elements inside of it inherit the finished value. So with `:root { --brand: red; --button: var(--brand); }`, `var(--button)` is `red` everywhere, also inside of an element that sets another `--brand`.

#### Phase 2 — Modifier Statements (Ordered Functional Composition)

1. Collect all matching rules containing modifier statements (or `reset;`) and sort by the **exact same ascending cascade order**:
   1. `@layer` order (earlier layers first → later layers → unlayered rules)
   2. Specificity `(A, B, C)` (lower specificity first → higher specificity)
   3. Source order (earlier rule first → later rule)
   4. **Inline `style="..."` attribute on the element** (always evaluated **last**, after all VSS rules)
2. Initialize an empty ordered list `M = []`.
3. For each matching rule in ascending cascade order:
   - For each statement in the rule in top-to-bottom source order:
     - If `reset;`: set `M = []` (clears prior accumulated modifiers from lower-cascade rules; does NOT clear `--*` custom properties).
     - Otherwise: perform `var(...)` and `attr(...)` substitution (Section 8) on the statement and **append** the resulting resolved modifier statement to `M`.
4. **Unified Inline `style="..."` Folding:** Process the element's inline `style="..."` attribute through the exact same Phase 2 pipeline (`reset;` handling, `var(...)` + `attr(...)` substitution, and statement splitting) and append its resolved modifier statements to `M` — **even when the document loads zero `<link rel="stylesheet">` or `<style>` blocks**. A chain such as `padding(8).bold()` counts as one statement for each modifier in it. The native dialect renderer receives one unified resolved list `M` per node and MUST NOT have to merge external stylesheets with raw inline `style="..."` attributes separately.

### 7.2 Why Append + Tokens Beats Implicit Deduplication

Consider a reusable card class paired with a compact variant:

```css
/* Recommended pattern: parameterize overrideable values with --tokens */
.card {
  padding(var(--card-pad, 16));
  background(var(--card-bg, .background), in: .rect(cornerRadius: var(--card-radius, 14)));
}

.card.compact {
  --card-pad: 8;
  --card-radius: 10;
}
```

- Because `.card.compact` overrides `--card-pad` and `--card-radius` in **Phase 1**, `.card` emits **one** `padding(8)` and **one** `background(..., cornerRadius: 10)` — exact order preserved, zero duplicate padding stacked!
- Meanwhile, additive modifiers compose naturally:
  ```css
  .card.highlighted {
    overlay(.rect(cornerRadius: var(--card-radius, 14)).stroke(.blue, lineWidth: 2));
  }
  ```
  The highlight border wraps cleanly *outside* the card's padding and background.

### 7.3 Explicit `reset;` Escape Hatch

When a rule intentionally wants to discard modifiers from earlier layers or base classes (for example, an unstyled button variant overriding a base `Button` rule):

```css
@layer base {
  Button {
    padding(12);
    background(.gray.opacity(0.2));
  }
}

@layer utilities {
  .unstyled {
    reset;
    buttonStyle(.plain);
  }
}
```

`reset;` clears only `M` (modifiers accumulated before that point in cascade order). Inline `style="..."` still applies after all VSS rules.

---

## 8. Custom Properties (`--*`), `var()`, and `attr()` Substitution

### 8.1 Declaration & Naming

- Custom property names MUST begin with `--` followed by one or more characters of an identifier (`--accent`, `--spacing-md`, `--cardRadius`). Names are **case-sensitive**.
- Custom property values are arbitrary balanced token sequences (numbers, dimensions like `16.dp`, colors like `#2563eb`, dialect enums like `.ultraThinMaterial`, strings, or expressions referencing other `var()`s or `attr()`s).

### 8.2 `var()` Syntax & Resolution

```text
var( --custom-property-name )
var( --custom-property-name , <fallback-tokens> )
```

- Substitution occurs at **computed-value time** inside the VSS engine (Crane): in a custom property on the element that sets it (Section 7.1, Phase 1), and in a modifier statement on the element that the rule matches, before the statement is handed to the dialect renderer.
- If `--name` is defined on the element (or inherited from an ancestor) and is valid (not cyclic): substitute its resolved token sequence.
- If `--name` is undefined (or cyclic):
  - If `<fallback-tokens>` is provided, substitute `<fallback-tokens>` (recursively resolving any nested `var()` / `attr()` inside the fallback).
  - If no fallback is provided, the **containing modifier statement is marked invalid and skipped** (logging a diagnostic warning), while all other valid modifier statements in the rule still apply.
- **Cycle & Expansion Protection:** Engines MUST detect cyclic references (`--a: var(--b); --b: var(--a);`). Only properties that the same element sets can be cyclic. None of them has a value then, whatever their fallbacks say. Engines MUST also enforce a maximum substitution depth (RECOMMENDED: 32) and maximum expanded byte length per statement (RECOMMENDED: 4,096 bytes).

### 8.3 `attr()` DOM Attribute Substitution (VSS Core)

Following CSS Values and Units Level 5, VSS Core (Crane) resolves `attr(...)` expressions alongside `var(...)` against the matched element's live DOM attributes as **strictly one-way downward reads** before delivering modifier statements to the native dialect renderer (two-way client-side data binding is FORBIDDEN):

```text
attr( <attr-name> )
attr( <attr-name> type(<type-token>) )
attr( <attr-name> [ type(<type-token>) ]? , <fallback-tokens> )
```

The type can be written with or without angle brackets: `type(<number>)`, as in CSS, or `type(number)`. In a `style="..."` attribute only the second form works, because the value of an attribute has no `<` in it ([VML, Section 2.2](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#22-document-conformance)).

Example:

```css
.badge {
  padding(attr(data-pad type(<number>), 8));
  background(attr(data-tint type(<color>), var(--brand-primary)));
}
```

Resolution rules (8 canonical types unified with VML). An attribute holds data, and never code of a dialect, such as `.leading` or `Color.red`:

1. **Exact Case Lookup (Same Element Only):** `<attr-name>` matches the element's live DOM attribute using exact case-sensitive lookup (never ancestors or siblings). In a custom property, that is the element that sets the property (Section 7.1).
2. **Type Serialization:**
   - Without a type: a number, `true` and `false` are put in as they are, and anything else as a quoted string. Numbers are written as in CSS (`12`, `-0.5`, `.5`, `1e3`), and the engine puts them in without an exponent and with a digit before the point (`0.5`, `1000`), because not every dialect reads the short forms. So `padding(attr(data-pad, 14))` gets a number, and `navigationTitle(attr(title))` gets a text. A parameter that takes a text MUST read such a number, `true` or `false` as the text that is written there, so a title of `2026` works, too. And one that takes `true` or `false` reads `1` and `0` like them.
   - `type(<string>)`: always a properly escaped quoted string literal (`"..."`).
   - `type(<number>)` / `type(<integer>)`: checks that the value is a finite number, or a whole number written only with digits and a sign, and puts it in, written out as described above.
   - `type(<length>)`: validates a finite number, alone or with a unit. `px` stands for the unit of length of the dialect, a point in SwiftUI and a dp in Jetpack, so the engine leaves it out: `12px` becomes `12`. A unit that only one dialect has, such as `16.dp`, is invalid in every other one.
   - `type(<boolean>)`: parses strictly per VML §3.4 boolean semantics (`""`, `"true"`, `"1"` or the name of the attribute → `true`; `"false"`/`"0"` → `false`; anything else is invalid) and substitutes the boolean literal.
   - `type(<angle>)`: a finite number with a unit of CSS, such as `45deg`. A number alone is one of degrees, as in every other attribute that holds an angle, so the engine writes `45` as `45deg`.
   - `type(<color>)`: a color as CSS writes it: a name, `#2563eb`, or a function such as `rgb(255, 0, 0)`. Every dialect MUST read these in a statement. The names also include `clear`, `mint`, `primary`, `secondary` and `accentcolor`, which stand for the colors of the dialect.
   - `type(<ident>)`: one word, such as `leading`. It stands for the value with this name, and the engine writes it as the dialect does: `.leading` in SwiftUI. So `multilineTextAlignment(attr(align type(<ident>)))` works with `align="leading"`.
3. **Missing or Invalid Attribute:** Substitutes `<fallback-tokens>` if provided (recursively resolving `var()`/`attr()` inside the fallback); otherwise marks only the containing modifier statement invalid and logs a diagnostic warning.
4. **Arguments That Take a Name:** Some modifiers need the name of the attribute and not its value, because they read it by themselves and send an event when the user changes it: `sheet(isPresented: attr(showSheet), content: :details)`. In SwiftUI, `navigationTitle(editing: attr(title))` is another one: the user can rename the page in its title bar, the element gets a `change` event with the new text, and the old title shows until the page changes the attribute. The client names these arguments in its manifest (client-spec §3.4). There the engine leaves the whole `attr(...)` as it is written. It can also stand in a custom property that the element itself sets, as in `sheet(isPresented: var(--shown))`. If the element only inherits the property, the argument gets the value, because the client reads no attribute of another element. The client applies the type and the fallback by itself. Without either, a missing attribute counts as false or empty, and the statement is not skipped.
5. **Never in an Address:** As in CSS, a value from `attr()`, or its fallback, MUST NOT be used as an address or as part of one, in `url(...)` or `src(...)` (Section 6.2). The statement is invalid then. Otherwise a stylesheet of somebody else could send data of the page to its own server.
6. **Secrets:** Neither `attr()` nor an attribute selector (Section 5.1) sees the text of a password field (the `value_attributes` of an element with `value_is_secret` in the manifest, such as `value` and `text` of `<SecureField>` in SwiftUI) or of an element with the `hidden` attribute, a `nonce` attribute, or the `content` of a `<meta>` element. To them these attributes do not exist.
7. **Automatic Reactivity:** Because VSS Core owns `attr()` expansion, mutating any attribute referenced by `attr(...)` on element `E` MUST automatically mark `E` dirty for incremental style recomputation, together with the elements inside of it if a custom property of `E` reads the attribute, without requiring the native renderer to parse `attr()` syntax or track attribute dependencies.

---

## 9. At-Rules (`@layer`, `@media`, `@supports`, `@font-face`, `@import`)

### 9.1 `@layer` (Cascade Layers)

Follows CSS Cascading and Inheritance Level 5 identically:

```css
/* Declare explicit layer order upfront (lowest -> highest priority) */
@layer tokens, base, components, utilities;

@layer utilities {
  .hidden { opacity(0); }
}

@layer components {
  .card { opacity(1); }
}
```

Unlayered rules ALWAYS have higher cascade priority than layered rules.

### 9.2 `@media` (Responsive & Platform Queries)

VSS has the syntax of CSS Media Queries Level 4: `and`, `or`, `not`, `min-` and `max-`, and comparisons such as `width >= 768px`.

Every parameter of the client profile ([VML, Section 4.2](https://github.com/fyre-project/vml-spec/blob/main/SPEC.md#42-the-client-profile)) is a media feature with the same name and the same values: `(target: watchos)`, `(h-size: compact)`, `(dynamic-type: accessibility3)`, `(theme: nord)`. Numbers can be compared (`cols >= 90`, `min-rows: 30`), and `os` is compared as a version (`os >= 26.0`). These features have the names and the values of CSS:

| Media Feature | Values | Comes from |
|---|---|---|
| `prefers-color-scheme` | `light`, `dark` | `color-scheme` |
| `prefers-reduced-motion` | `no-preference`, `reduce` | `reduced-motion` |
| `prefers-reduced-transparency` | `no-preference`, `reduce` | `reduced-transparency` |
| `prefers-contrast` | `no-preference`, `more` | `contrast` |
| `color-gamut` | `srgb`, `p3`, `rec2020`. A wide screen also matches the smaller ones. | `gamut` |
| `hover` | `hover` for the inputs `pointer` and `gaze`, `none` for all others | `input` |
| `pointer` | `fine` for `pointer`, `coarse` for `touch`, `gaze` and `crown`, `none` for `focus` and `keyboard` | `input` |
| `width`, `height` | A length in points or dp (`min-width: 768px`) | The size of the window |
| `orientation` | `portrait`, `landscape` | The size of the window |

A parameter that the client does not send has no value, so on a device without a theme `(theme: nord)` is false and `not (theme: nord)` is true. The one exception is `(spatial: none)`, which is true on a device that is not spatial. A name that is no media feature is never true, not even with `not`, as in CSS.

### 9.3 `@supports` (Native Capability & Modifier Queries)

Unlike CSS `@supports (property: value)`, VSS `@supports` queries the active dialect renderer's **boot-time registered element & modifier capabilities** — eliminating brittle OS-version checks:

```css
/* Check whether a modifier (or specific signature) is supported on the current OS & device */
@supports (glassEffect()) {
  .floating-bar {
    glassEffect(.regular.interactive(), in: .capsule);
  }
}

@supports not (glassEffect()) {
  .floating-bar {
    background(.regularMaterial, in: .capsule);
  }
}

/* Check whether a view element is registered in the active client */
@supports (element(GlassEffectContainer)) {
  .glass-group { padding(8); }
}

/* Combine @media (platform target) with @supports (native element/modifier capability) */
@media (target: ios) {
  @supports (element(GlassEffectContainer)) {
    .glass-group { padding(12); }
  }
}

/* Check whether a modifier supports a specific argument syntax */
@supports (tabViewStyle(.sidebarAdaptable)) {
  TabView.main { tabViewStyle(.sidebarAdaptable); }
}
```

Evaluation rules:
- `@supports (<modifier-call>)`: Returns `true` iff the active dialect renderer recognizes and genuinely executes that modifier call on the current platform & OS version (not merely as a no-op fallback or stub!).
- `@supports (element(<ElementName>))`: Returns `true` iff `<ElementName>` is registered and supported on the current platform & OS version.
- Supports `not (...)`, `(...) and (...)`, and `(...) or (...)` combinators.
- **No `@media` Features Inside `@supports`:** Platform targets (`target: ...`), themes (`theme: ...`), terminal dimensions (`cols`, `rows`), and other media features belong exclusively in `@media` and MUST NOT appear inside `@supports (...)`.
- Unknown or unparseable `@supports` conditions evaluate to `false` (never crash!).

**Capability Manifest & Memoization Contract:** To avoid synchronous bridge/FFI overhead during stylesheet parsing, the native dialect renderer publishes its frozen boot-time capability manifest (`DialectManifest` elements & modifiers, frozen at `engine.start()`) to the VSS engine at session initialization for O(1) local lookup. For argument-specific signature probes (such as `@supports (tabViewStyle(.sidebarAdaptable))`), the VSS engine MAY query the dialect renderer's lock-free capability oracle and MUST memoize the boolean result per `(dialect, OS profile, normalized query)` for the lifetime of the session.

### 9.4 `@font-face` (Web Fonts)

Uses standard CSS Fonts Level 4 descriptors:

```css
@font-face {
  font-family: "BrandDisplay";
  src: url("/fonts/BrandDisplay-Bold.ttf") format("truetype"),
       url("/fonts/BrandDisplay-Bold.woff2") format("woff2");
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

Supported descriptors: `font-family` (REQUIRED), `src` (REQUIRED), `font-weight` (`100`–`900`, `normal`, `bold`, or range `100 900`), `font-style` (`normal`, `italic`, `oblique`), `font-display` (`auto`, `block`, `swap`, `fallback`, `optional`). Fonts declared via `@font-face` in VSS feed the exact same engine/platform font registry as `<FontFace>` elements in VML `<head>`.

**When a Font Is Fetched:** As soon as the engine has the stylesheet, it MUST fetch the font of every `@font-face` rule whose conditions (`@media`, `@supports`) are true, whether or not a style uses the font. CSS waits until a style needs it. Here that would tell the owner of the font which rules match, and so what the attributes of the page say (Section 8.3).

### 9.5 `@import`

```css
@import url("./tokens.vss") layer(tokens);
@import url("./watch.vss") layer(overrides) (target: watchos);
```

`@import` rules MUST precede all other rules except `@charset` and empty `@layer` statements (matching CSS).

---

## 10. CSS Nesting (`&`)

VSS supports CSS Nesting Level 1 inside style rules, keeping state variants and responsive tweaks co-located with their component:

```css
.card {
  padding(var(--card-pad, 16));

  &:hover {
    scaleEffect(1.01);
  }

  & > Text.title {
    font(.headline);
    bold();
  }

  @media (prefers-color-scheme: dark) {
    --card-bg: #1e293b;
  }
}
```

Nesting desugars identically to CSS Nesting Level 1 (`&` represents the parent selector wrapped in `:is(...)` for specificity).

---

## 11. Dialect Post-Processing Contracts

While VSS Core guarantees deterministic left-to-right modifier ordering, some native UI frameworks impose **compile-time type constraints** on modifier ordering. Dialect profiles MAY define a deterministic post-processing step on the final composed modifier list `M`:

### Example: SwiftUI Context-Specific Modifier Partitioning (`text/swiftui+vss`)

In SwiftUI, `Text`, `Image`, `AsyncImage`, and `Shape` have specialized modifier overloads (`bold()`, `italic()`, `resizable()`, `renderingMode(...)`, `fill(...)`, `stroke(...)`, `trim(...)`) that return `Text`/`Image`/`Shape` rather than `some View`, and therefore MUST run before general `View` modifiers (`padding()`, `background()`, `frame()`).

So a SwiftUI renderer applies them in this order, wherever they come from (a rule, several rules, or the `style="..."` attribute, with or without a stylesheet on the page):

1. the modifiers that only exist for the type of the element (`Text`, `Image` or `Shape`), in the order of `M`,
2. all other modifiers, in the order of `M`.

`<Image style="frame(width: 40).resizable()"/>` works like that, and so does a `.padded` rule with `padding(8)` together with a `.title` rule with `bold()`. A modifier that does not exist for the element at all is skipped with `FYRE-MOD-003`.

Dialects whose modifier pipelines are uniformly typed (such as Jetpack Compose's `Modifier` chain) need no partitioning — `M` applies straight through in exact cascade order.

---

## 12. Engine / Renderer Runtime Contract & DevTools

### 12.1 Style Computation & Incremental Invalidation

In a Crane-backed runtime:

1. **Parsing & Indexing:** Crane parses each loaded `.vss` sheet into an indexed rule set (keyed by rightmost ID, class, tag, or universal selector) plus `@media` / `@supports` guards.
2. **Change Reactivity:** Re-computation triggers incrementally only for affected subtrees when:
   - DOM structure, `class`, `id`, inline `style`, or any attribute referenced by a selector or `attr(...)` mutates,
   - Interactive pseudo-classes (`:hover`, `:active`, `:focus`, `:disabled`, `:checked`) or those of forms, such as `:invalid`, change, or `:target` finds another element,
   - Environment / `@media` inputs (color scheme, viewport size, orientation, dynamic type, spatial mode) change, or
   - A `<link rel="stylesheet">` or inline `<style>` element is added, removed, or reloaded, or its `media` or `disabled` changes.
3. **Pre-Split Statement Delivery & Interning:** For each node whose resolved modifier list `M` changed, Crane SHOULD transmit `M` in the atomic `RenderCommit` as an **ordered list of pre-split individual modifier statements** (e.g., `["padding(16)", "background(#ffffff)"]`), rather than concatenating all matched rules into a single opaque string. Engines MAY intern unique statement strings into a session- or commit-scoped string table and transmit compact integer statement IDs per node.
   - **Why:** In large virtualized lists (`List`, `LazyVStack`, `LazyColumn`), hundreds of sibling rows resolve to identical modifier statements. Statement-level delivery lets native renderers cache parsed modifier structs in O(1) per unique statement string/ID, preserves exact statement boundaries for single-statement error recovery, and avoids redundant re-tokenization on the native side.
   - Nodes whose resolved `M` is unchanged incur zero commit payload and zero renderer re-parsing.
4. **Rules That Can Apply Later:** A client can name modifiers that it can only apply smoothly to an element that is prepared for them ([client-spec, Section 3.4](https://github.com/fyre-project/client-spec/blob/main/SPEC.md#34-normative-dialectmanifest-schema-c-abi--fyre_wire_v2-binary-format)). For these, Crane looks at every rule that has one, also in an `@media`, an `@supports` or a stylesheet that does not match now. Each pseudo-class for a state can be true or false, also inside `:not()`, `:is()` and `:has()`. All other parts of the selector have to match the page as it is.

### 12.2 DevTools Integration

Because VSS uses CSS's outer structure:

- Matched VSS rules, `@layer` names, selector specificity, resolved `--var()` token values, and `@media`/`@supports` evaluation state map cleanly onto Chrome DevTools' `CSS` domain (Styles inspector pane) for live debugging and hot editing.

---

## 13. Error Handling & Recovery

Following CSS's forward-compatible parsing principle ("ignore what you don't understand, never break what you do"):

1. **Invalid selector in a selector list:** Skip the invalid selector (or rule block up to matching `}`), emit a warning diagnostic, and continue parsing subsequent rules.
2. **Invalid or unsupported modifier statement:** Skip only that modifier statement (up to `;` or `}`), emit a diagnostic (`FYRE-MOD-001` / `FYRE-MOD-002` / `FYRE-MOD-004`), and apply all remaining valid modifier statements in the rule.
3. **Unresolved `var(--missing)` or missing/invalid `attr(...)` without fallback:** Skip only the affected modifier statement and log a warning.
4. **Unknown `@at-rule`:** Skip cleanly to the matching `;` or `{ ... }` block without aborting the stylesheet.
5. **Failed external `.vss` fetch (404/500/offline miss):** Log a network/style warning; the VML document MUST still render with its remaining loaded stylesheets and inline `style="..."` attributes.

---

## 14. Formal Core Grammar (EBNF)

The grammar is ISO EBNF with three additions: `X?` is the same as `[ X ]`, `&( X )` says that X has to follow and is not part of the match, and `/…/` is a regular expression. Section 4 says where upper and lower case are the same. An engine MUST read everything that fits this grammar. It MAY read more, for example an unclosed comment at the end.

```ebnf
Stylesheet      = [ BOM ] , StylesheetBody ;
StylesheetBody  = { WS | AtRule | QualifiedRule } ;

AtRule          = ImportRule | LayerRule | MediaRule | SupportsRule | FontFaceRule | GenericAtRule ;

ImportRule      = "@import" , WS , ( String | UrlFunc ) ,
                  [ WS , "layer" , [ "(" , LayerName , ")" ] ] ,
                  [ WS , "supports(" , SupportsCond , ")" ] ,
                  [ WS , MediaQueryList ] , WS? , ";" ;
UrlFunc         = "url(" , WS? , ( String | /[^\s"'()\\]+/ ) , WS? , ")" ;

LayerRule       = "@layer" , WS , LayerNameList , WS? , ";"
                | "@layer" , [ WS , LayerName ] , WS? , "{" , StylesheetBody , "}" ;
LayerNameList   = LayerName , { WS? , "," , WS? , LayerName } ;
LayerName       = IDENT , { "." , IDENT } ;

MediaRule       = "@media" , WS , MediaQueryList , WS? , "{" , StylesheetBody , "}" ;
SupportsRule    = "@supports" , WS , SupportsCond , WS? , "{" , StylesheetBody , "}" ;
FontFaceRule    = "@font-face" , WS? , "{" , { WS | Descriptor } , "}" ;
Descriptor      = IDENT , WS? , ":" , Balanced , End ;
GenericAtRule   = /@(?!(import|layer|media|supports|font-face)\b)[\w-]+/ , Balanced , ( ";" | "{" , { Balanced | ";" } , "}" ) ;

QualifiedRule   = SelectorList , WS? , "{" , RuleBody , "}" ;
RuleBody        = { WS | CustomPropDecl | ResetStmt | NestedAtRule | NestedRule | ModifierStmt } ;

CustomPropDecl  = "--" , IDENT , WS? , ":" , Balanced , End ;
ResetStmt       = "reset" , WS? , End ;
NestedAtRule    = "@media" , WS , MediaQueryList , WS? , "{" , RuleBody , "}"
                | "@supports" , WS , SupportsCond , WS? , "{" , RuleBody , "}"
                | "@layer" , [ WS , LayerName ] , WS? , "{" , RuleBody , "}" ;
NestedRule      = NestedSelector , { WS? , "," , WS? , NestedSelector } , WS? , "{" , RuleBody , "}" ;
End             = ";" | &( "}" ) ;

(* The Core knows no modifier. It replaces every VarCall and AttrCall in it, completes the addresses of Section 6.2,
   and gives the text to the dialect. Curly braces are only allowed inside (...) or [...]. *)
ModifierStmt    = &( IDENT | "." | "var(" | "attr(" ) , Flat , { Flat } , End ;

VarCall         = "var(" , WS? , "--" , IDENT , [ WS? , "," , Balanced ] , ")" ;
AttrCall        = "attr(" , WS? , IDENT , [ WS , "type(" , WS? , AttrType , WS? , ")" ] ,
                  [ WS? , "," , Balanced ] , WS? , ")" ;
AttrType        = AttrTypeName | "<" , AttrTypeName , ">" ;
AttrTypeName    = "string" | "number" | "integer" | "length" | "angle"
                | "color" | "boolean" | "ident" ;

SupportsCond    = "not" , WS , SupportsInParens
                | SupportsInParens , ( { WS , "and" , WS , SupportsInParens } | { WS , "or" , WS , SupportsInParens } ) ;
SupportsInParens = "(" , WS? , ( SupportsCond | ElementQuery | ModifierQuery ) , WS? , ")" ;
ElementQuery    = "element(" , WS? , IDENT , WS? , ")" ;
ModifierQuery   = IDENT , { "." , IDENT } , "(" , { Balanced | ";" } , ")" ;

MediaQueryList  = MediaQuery , { WS? , "," , WS? , MediaQuery } ;
MediaQuery      = [ ( "not" | "only" ) , WS ] , MediaType , { WS , "and" , WS , MediaInParens }
                | "not" , WS , MediaInParens
                | MediaInParens , ( { WS , "and" , WS , MediaInParens } | { WS , "or" , WS , MediaInParens } ) ;
MediaType       = "all" | "screen" | "print" ;
MediaInParens   = "(" , WS? , ( MediaQuery | MediaFeature ) , WS? , ")" ;
MediaFeature    = IDENT , [ WS? , ":" , WS? , MediaValue ]
                | [ MediaValue , WS? , Compare , WS? ] , IDENT , WS? , Compare , WS? , MediaValue
                | MediaValue , WS? , Compare , WS? , IDENT ;
MediaValue      = Number , [ IDENT ] | /[0-9]+(\.[0-9]+){2,}/ | IDENT | String ;
Compare         = "<=" | ">=" | "<" | ">" | "=" ;

(* As in CSS Selectors Level 4 *)
SelectorList    = Selector , { WS? , "," , WS? , Selector } ;
NestedSelector  = [ ( ">" | "+" | "~" ) , WS? ] , Selector ;
Selector        = Compound , { ( WS? , ( ">" | "+" | "~" ) , WS? | WS ) , Compound } ;
Compound        = ( IDENT | "*" | "&" | Simple ) , { "&" | Simple } ;
Simple          = "." , IDENT | "#" , IDENT | AttributeSelector | PseudoClass | SlotSelector ;
AttributeSelector = "[" , WS? , IDENT , WS? ,
                  [ ( "=" | "~=" | "|=" | "^=" | "$=" | "*=" ) , WS? , ( IDENT | String ) , WS? , [ "i" | "s" ] , WS? ] , "]" ;
PseudoClass     = ":" , IDENT , [ "(" , Balanced , ")" ] ;
SlotSelector    = "::slot(" , WS? , IDENT , WS? , ")" ;

(* Any text with balanced brackets. ";" and "}" end it, outside of brackets. *)
Balanced        = { Flat | "{" , { Balanced | ";" } , "}" } ;
Flat            = /([^()[\]{};"'\/]|\/(?!\*))+/ | Comment | String
                | "(" , { Balanced | ";" } , ")" | "[" , { Balanced | ";" } , "]" ;

String          = /"([^"\\\r\n]|\\.)*"/ | /'([^'\\\r\n]|\\.)*'/ ;
Number          = /[-+]?([0-9]+(\.[0-9]+)?|\.[0-9]+)/ ;
IDENT           = /-?[A-Za-z_][\w-]*/ ;
WS              = /([ \t\r\n\f]|\/\*((?!\*\/).)*\*\/)+/s ;     (* A comment counts as white space *)
Comment         = /\/\*((?!\*\/).)*\*\//s ;
BOM             = /\ufeff/ ;
```

---

## 15. Multi-Framework Examples (Non-Normative)

### 15.1 Shared Framework-Agnostic Design Tokens (`tokens.vss` — `text/vss`)

Because `@font-face`, `@layer`, `@media`, and `--custom-properties` belong to **VSS Core**, one token stylesheet can be shared across Apple (SwiftUI) and Android (Jetpack Compose) apps unchanged:

```css
/* Content-Type: text/vss */
@layer tokens;

@font-face {
  font-family: "AcmeDisplay";
  src: url("/fonts/AcmeDisplay-Bold.ttf") format("truetype");
  font-weight: 700;
  font-display: swap;
}

@layer tokens {
  :root {
    --brand-primary: #2563eb;
    --surface-card: #ffffff;
    --text-muted: #64748b;
    --radius-card: 14;
    --pad-card: 16;
  }

  @media (prefers-color-scheme: dark) {
    :root {
      --brand-primary: #60a5fa;
      --surface-card: #111827;
      --text-muted: #94a3b8;
    }
  }

  @media (target: watchos), (target: wear-os) {
    :root {
      --radius-card: 10;
      --pad-card: 8;
    }
  }
}
```

---

### 15.2 SwiftUI Dialect Stylesheet (`swiftui.vss` — `text/swiftui+vss`)

```css
/* Content-Type: text/swiftui+vss */
@import url("./tokens.vss") layer(tokens);
@layer tokens, base, components, utilities;

@layer components {
  .card {
    padding(var(--pad-card));
    background(var(--surface-card), in: .rect(cornerRadius: var(--radius-card), style: .continuous));
    shadow(color: .black.opacity(0.08), radius: 8, y: 2);
  }

  .card.compact {
    --pad-card: 10;
    --radius-card: 10;
  }

  Text.heading {
    font(.custom("AcmeDisplay", size: 24));
    foregroundStyle(.primary);
  }

  Text.caption {
    font(.caption);
    foregroundStyle(var(--text-muted));
  }

  Button.primary {
    buttonStyle(.borderedProminent);
    tint(var(--brand-primary));

    &:hover    { scaleEffect(1.02); }
    &:active   { scaleEffect(0.97); }
    &:disabled { opacity(0.45); }
  }

  @supports (glassEffect()) {
    .floating-pill {
      padding(.horizontal, 14);
      padding(.vertical, 8);
      glassEffect(.regular.interactive(), in: .capsule);
    }
  }

  @supports not (glassEffect()) {
    .floating-pill {
      padding(.horizontal, 14);
      padding(.vertical, 8);
      background(.regularMaterial, in: .capsule);
    }
  }
}

@layer utilities {
  .full-width { frame(maxWidth: .infinity); }
  .hidden     { opacity(0); }
}
```

**Matching SwiftUI VML markup:**

```vml
<VStack class="card" spacing="12">
  <Text class="heading">Quarterly Revenue</Text>
  <Text class="caption">Updated moments ago</Text>
  <Button class="primary full-width">View Report</Button>
</VStack>
```

---

### 15.3 Jetpack Dialect Stylesheet (`jetpack.vss` — `text/jetpack+vss`)

The **exact same VSS Core engine**, `@layer`, `@media`, `:hover`/`:disabled`, and imported `tokens.vss`, paired with Jetpack Compose's native `Modifier` calls:

```css
/* Content-Type: text/jetpack+vss */
@import url("./tokens.vss") layer(tokens);
@layer tokens, base, components, utilities;

@layer components {
  .card {
    fillMaxWidth();
    shadow(elevation: 4.dp, shape: RoundedCornerShape(var(--radius-card).dp));
    clip(RoundedCornerShape(var(--radius-card).dp));
    background(var(--surface-card));
    padding(var(--pad-card).dp);
  }

  .card.compact {
    --pad-card: 10;
    --radius-card: 10;
  }

  Text.heading {
    fontFamily("AcmeDisplay");
    fontSize(24.sp);
    fontWeight(FontWeight.Bold);
  }

  Text.caption {
    fontSize(12.sp);
    color(var(--text-muted));
  }

  Button.primary {
    containerColor(var(--brand-primary));

    &:disabled { alpha(0.45f); }
  }

  @media (target: android-tv) {
    .card:focus {
      border(width: 3.dp, color: var(--brand-primary), shape: RoundedCornerShape(var(--radius-card).dp));
      scale(1.04f);
    }
  }
}

@layer utilities {
  .full-width { fillMaxWidth(); }
  .hidden     { alpha(0f); }
}
```

**Matching Jetpack Compose VML markup:**

```vml
<Column class="card" verticalArrangement="spacedBy(12.dp)">
  <Text class="heading">Quarterly Revenue</Text>
  <Text class="caption">Updated moments ago</Text>
  <Button class="primary full-width"><Text>View Report</Text></Button>
</Column>
```

---

### 15.4 Any Future Native Dialect (Example: Declarative Desktop / WinUI / GTK / Custom Toolkit)

Because VSS Core treats modifier statements as balanced dialect token streams after `var()` expansion, onboarding a new UI toolkit requires **zero changes to VSS Core**:

1. Register a media type `text/<toolkit>+vss`.
2. Provide a dialect parser for the toolkit's modifier statements.
3. Implement `@supports (...)` capability lookup against the toolkit's runtime registry.
4. Consume the per-node ordered modifier sequence emitted by Crane's VSS engine (or [`fyre-project/crane-mock`](https://github.com/fyre-project/crane-mock) during development).

**Reference Dialect Implementations (All 10 Existing Fyre Clients):** [`fyre-swiftui`](https://github.com/fyre-project/fyre-swiftui) (`text/swiftui+vss`), [`fyre-jetpack`](https://github.com/fyre-project/fyre-jetpack) (`text/jetpack+vss`), [`fyre-qt`](https://github.com/fyre-project/fyre-qt) (`text/qt+vss`), [`fyre-gtk`](https://github.com/fyre-project/fyre-gtk) (`text/gtk+vss`), [`fyre-iced`](https://github.com/fyre-project/fyre-iced) (`text/iced+vss`), [`fyre-gpui`](https://github.com/fyre-project/fyre-gpui) (`text/gpui+vss`), [`fyre-dear-imgui`](https://github.com/fyre-project/fyre-dear-imgui) (`text/dear-imgui+vss`), [`fyre-lvgl`](https://github.com/fyre-project/fyre-lvgl) (`text/lvgl+vss`), [`fyre-ratatui`](https://github.com/fyre-project/fyre-ratatui) (`text/ratatui+vss`), and [`fyre-bubbletea`](https://github.com/fyre-project/fyre-bubbletea) (`text/bubbletea+vss`).

---

**End of Specification**
