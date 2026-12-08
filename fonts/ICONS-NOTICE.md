# SiriusUI icon web fonts (mirrors GroundUp.UI icon SETS — task #58 / #65)

`sui-icons-fa.woff2` and `sui-icons-material.woff2` are **subset** WOFF2 icon fonts —
each contains ONLY the ~21 glyphs mapped by SiriusUI's icon component (`src/components/icon.js`),
so they are tiny (a couple of KB each). They are generated from the vendored source TTFs at
`tools/guiui/icons/` by `tools/fontgen/build_webfonts.py --icons` (repeatable). Self-hosted —
**no CDN**.

The semantic name→codepoint maps are byte-identical to the native engine's `ICONMAP_FA` /
`ICONMAP_MI` in `tools/guiui/guiui.c`, so `icon="home"` resolves to the SAME glyph on the native
gup GUI and on the web (SiriusUI). Set **0 = "gup"** is procedural inline SVG (always available,
license-clean, no font file) and is the graceful fallback for any unmapped name.

| Set          | File                       | License (font) | License (icons) | Codepoints |
|--------------|----------------------------|----------------|-----------------|------------|
| FontAwesome  | `sui-icons-fa.woff2`       | SIL OFL 1.1    | CC BY 4.0       | PUA `F0xx…`|
| Material     | `sui-icons-material.woff2` | Apache-2.0     | Apache-2.0      | PUA `E…`   |

- **FontAwesome Free** — https://github.com/FortAwesome/Font-Awesome (Font: SIL OFL 1.1, Icons: CC BY 4.0, Code: MIT)
- **Material Icons** — https://github.com/google/material-design-icons (Apache-2.0)

Regenerate:  `python tools/fontgen/build_webfonts.py --icons`
