> **Moved to [`adonm/blood-web`](https://github.com/adonm/blood-web):** This package is now maintained inside the unified 10-package `blood-web` workspace at `pkg/css`.
>
> ```sh
> blood pkg add github:adonm/blood-web@v0.7.3 --path pkg/css
> ```

# blood-css (`css`)

Pure-[Blood](https://github.com/anomalyco/blood) (`caps: []`, zero `unsafe`, zero FFI) **CSS3 / Cascade Level 5** stylesheet parser, Selectors Level 4 matcher, and Bloom-filtered `RuleIndex` style resolution engine (`namespace css`).

## Features

- **Zero capabilities & zero `unsafe`** — `caps: []`, pure Blood, built on [`adonm/blood-html`](https://github.com/adonm/blood-html), `color`, and `motion`.
- **Bloom-Filtered `RuleIndex` + Sibling Style Sharing Cache + Zero-Copy Fast-Path Parser** — indexes rules by `#id`, `.class`, tag, attribute, concrete `:is()`/`:where()` branches, and universal buckets, prunes descendant/ancestor chains with a 64-bit ancestor Bloom filter, reuses sibling/cousin `ComputedStyle` entries in O(1) when `RuleIndex` proves no structural, attribute, `:has()`, or state rule can distinguish them, pools custom properties copy-on-write (`CoW`), interns `@layer` paths, represents single `.class`/`#id`/`tag` selectors inline (`FastSingleSelector`), lazily compiles `FastDecl` entries on matched rules, and scans CSS rule bodies in a single zero-copy pass.
- **227 / 227 WPT CSS Conformance** — verified across CSS Cascade, Selectors, Variables, Color, Media Queries, and Shadow DOM test suites.
- **CSS Conditional Rules L3/L4 (`@supports`), Cascade L5, Nesting L1 & `@container`** — supports full `@supports` feature queries (`eval_supports_query`: real property + value validation including CSS Color 4/5 & units, exact `not`/`and`/`or` boolean grammar, nested parentheses, `selector(...)`, and nested `@supports`/`@media`/`@layer`), `@layer` ordering (anonymous layers, nested `@layer a.b`, unlayered beating layered, `!important` layer inversion including inline `style` `!important`), CSS Nesting (`&` desugaring, implicit relative selectors, nested `@media`/`@supports`/`@layer`/`@container`), `@container` size & range queries (`container-type`, `container-name`, `container`), `revert`, `revert-layer`, `initial`/`inherit`/`unset`, `all` shorthand, Shadow DOM encapsulation, `:host`, `:host()`, and `:host-context()`.
- **Selectors Level 4** — supports forgiving `:is()` / `:where()` (exact highest vs zero specificity and concrete `RuleIndex` bucketing), relational `:has()` (descendant, `>`, `+`, `~`, chained relative selectors, `:not(:has(...))`, `:scope`), complex selector-list `:not(S1, S2)`, `:nth-child(An+B of S)` & `:nth-last-child(An+B of S)`, `:nth-of-type()`, `:heading`, attribute selectors (`=`, `~=`, `|=`, `^=`, `$=`, `*=` with `i`/`s` flags), CSS escapes, namespaces, HTML form validation pseudo-classes (`:valid`, `:invalid`, `:checked`, `:disabled`, `:enabled`), and batch indexed matching (`match_selector_batch_indexed`).
- **CSS Values, Variables, Color 4/5 & Media Queries** — supports `var()` with fallbacks and cycle detection, `calc()`, `min()`, `max()`, `clamp()`, viewport/font-relative units (`vw`, `vh`, `sv*`/`dv*`/`lv*`, `vmin`, `vmax`, `em`, `rem`, `ch`, `ex`), CSS Color 4/5 (`rgb()`, `hsl()`, `oklab()`, `oklch()`, `color()`, `color-mix()`, `light-dark()`), `@media`, `@supports`, `@font-face`, and `motion`-backed CSS transition easing (`eval_css_easing`).

## Benchmarks (`v0.5.0` vs `v0.4.0`, Blood `-O3`)

| Workload | `v0.4.0` | `v0.5.0` | Speedup | Instructions | Peak RSS |
|---|---:|---:|---:|---:|---:|
| `parse_stylesheet` (1,000 flat rules / 2,000 selectors / 8,000 decls) | 1.74 ms | **0.77 ms** | **2.27×** | 36.69M → **16.65M** (−54.6%) | 8.7 → **5.2 MiB** |
| `parse_stylesheet` (850 layered/nested/`@supports`/`@media`/L4 rules) | 1.63 ms | **0.84 ms** | **1.94×** | 27.32M → **16.66M** (−39.0%) | 6.7 → **5.0 MiB** |
| `resolve_styles_with_sheets` (850-rule sheet + ~540 DOM nodes) | 1.77 ms | **1.03 ms** | **1.72×** | 33.81M → **20.75M** (−38.6%) | 6.2 → **5.4 MiB** |

## Installation

Add `css` to your Blood package (targets Blood `v0.0.21`):

```sh
blood pkg add --name css github:adonm/blood-css@v0.5.0
```

Or add the dependency directly in `package.blood` and run `blood pkg lock`:

```blood
Package {
    name: "app"
    deps: [
        Dep {
            name: "html"
            source: .Git {
                url: "https://github.com/adonm/blood-html.git"
                tag: "v0.3.0"
            }
        }
        Dep {
            name: "css"
            source: .Git {
                url: "https://github.com/adonm/blood-css.git"
                tag: "v0.5.0"
            }
        }
    ]
}
```

## Quickstart

### Resolve computed styles for an HTML document

```blood
let doc = html.parse_html("""
    <style>
      @layer base, theme;
      @layer base { .card { color: #333; padding: 12px; } }
      @layer theme { .card { color: oklch(65% 0.15 240); } }
    </style>
    <div id="hero" class="card">Hello CSS</div>
""")

let tree = css.resolve_styles(doc, css.Palette.dark())
if doc.get_element_by_id("hero") is .Some(hero) {
    let style = tree.get(hero)
    let pad_top = style.padding.top // 12.0
    let fg = style.color
}
```

### Query elements with Selectors Level 4

```blood
let doc = html.parse_html("""
    <main>
      <article class="post featured"><h2>One</h2></article>
      <article class="post"><h2>Two</h2></article>
    </main>
""")

let hits = css.query_selector_all(doc, html.ROOT_NODE, "article.post:has(h2)")
```

### Batch-match selectors with the Bloom-filtered `RuleIndex`

```blood
let doc = html.parse_html("""<ul id="nav"><li class="active">Home</li><li>Docs</li></ul>""")
let matches = css.match_selector_batch_indexed(doc, ["#nav > li.active", "li:last-child"])
```

## Public API (`namespace css`)

| Category | Symbols |
|---|---|
| **Style Resolution** | `resolve_styles`, `resolve_styles_with_sheets`, `resolve_styles_with_context`, `Tree`, `Tree.get`, `Tree.len`, `ComputedStyle`, `ComputedStyle.root_default`, `ComputedStyle.inherit_from`, `Palette`, `Palette.dark`, `Palette.light`, `MediaContext` |
| **Parsing & `@font-face`** | `parse_stylesheet`, `parse_stylesheet_with_context`, `parse_declarations`, `eval_media_query`, `eval_supports_query`, `collect_font_faces`, `collect_font_faces_with_context`, `Stylesheet`, `Rule`, `Declaration`, `FontFaceRule` |
| **Selectors & Indexing** | `matches_selector`, `query_selector_all`, `match_selector_batch_indexed`, `IndexedSelectorHit` |
| **Color, Text & Motion** | `parse_color`, `parse_color_for_scheme`, `Rgba`, `Rgba.rgb`, `apply_text_transform`, `eval_css_easing` |
| **Style Value Types** | `Edges`, `Edges.all`, `Edges.xy`, `Display`, `FlexDirection`, `JustifyContent`, `AlignItems`, `AlignSelf`, `AlignContent`, `SizeMode`, `GridTrack`, `GridTrackKind`, `FontWeight`, `TextAlign`, `Position`, `Float`, `Clear`, `Overflow`, `BoxSizing`, `TextTransform`, `Direction`, `WritingMode`, `UnicodeBidi`, `BorderStyle` |

## Development

```sh
blood pkg lock
blood pkg fetch
blood check --all-errors
blood lint css
blood test
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
