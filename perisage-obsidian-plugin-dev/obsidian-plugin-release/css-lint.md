# CSS lint gate — Obsidian plugins

The Obsidian review bot runs a CSS compatibility lint in addition to ESLint. Warnings are release blockers (e.g. `Unexpected browser feature "multcolumn" is only partially supported by Obsidian 1.6.5`). `minAppVersion` does **not** silence them.

## Two layers, both required

1. **Official Obsidian Stylelint** (authoritative, feature-category based)
   - `stylelint` + `stylelint-config-obsidianmd` (wraps `stylelint-no-unsupported-browser-features` / doiuse).
   - Override browsers to an Electron baseline at or below `minAppVersion` (Browserslist ships Electron ≥ 28; use `electron >= 28` if your minApp is newer) so the check is stricter than the bot.
   - Keep all compatibility rules; only disable style-only rules (hex length, color notation, vendor prefixes for mobile, selector-class-pattern, etc.).
   - Run it via a script in the repo's `lint` and release gate.
   - Never add `stylelint-disable` comments or config ignores for compatibility rules, except `css-nesting` / `css-cascade-layers` where the official config itself ignores them.
2. **Project static guard** (fast layer, repo-specific)
   - Reject `!important`.
   - Reject external resources (`url(http...)`).
   - Reject partially-supported selectors/at-rules/functions/units.

If the observed warning came from the bot, add the whole feature **category** to the guard (never a single-property patch) and fix all usages in `styles.css`.

## Banned / partially supported (do not use)

| Feature | Properties / syntax | Safe replacement |
|---|---|---|
| **Multicolumn** | `column-gap`, `columns`, `column-count`, `column-width`, `column-rule*`, `column-span`, `column-fill`, `break-before/after/inside` | `gap: row col` shorthand; flex/grid layout |
| **clip-path** | `clip-path` | visually hide: `position:absolute;width:1px;height:1px;margin:-1px;overflow:hidden;white-space:nowrap;border:0;` |
| **Masks** | `mask*`, `-webkit-mask*` | avoid or use plain backgrounds |
| **text-decoration** (longhand) | `text-decoration-color/style/line/thickness` | `text-decoration` shorthand only if supported; prefer `border-bottom` |
| **Named colors** | `color: red` etc. in some rules | hex/rgb or theme vars |
| **Cascade/color functions** | `oklch()`, `light-dark()`, relative colors, `hwb()` | hex/rgb/`color-mix()` (allowed) |
| **:has()** | selector | raise selector specificity or add a parent class in JS |
| **Container queries** | `@container`, `cqw/cqi/…` | media queries / JS resize |
| **Modern viewport units** | `dvh`, `svh`, `lvh` | `vh` with fallback |
| **Anchor positioning / scroll-driven** | `anchor()`, `@scroll-timeline`, `animation-timeline` | JS or intersection observer |
| **New at-rules** | `@property`, `@layer` (unless official config ignores), `@scope` | plain CSS |
| **Other** | `subgrid`, `text-wrap: balance/pretty`, `backdrop-filter`, `all` | grid fallbacks, manual wraps |

## Allowed / safe

- `color-mix(in srgb, var(--x) 70%, transparent)` — allowed (used for theme-aware strokes).
- `gap` shorthand (grid/flex), `flex`, `grid-template-*`, `minmax()`, `var()`.
- Obsidian theme variables: `--text-on-accent`, `--shadow-s`, `--shadow-l`, `--background-modifier-border`, `--text-error`, `--text-muted`, etc.

## Theme-aware styling

- Never hardcode `#fff` for text on accent — use `var(--text-on-accent)`; no black `rgba()` shadows — use `var(--shadow-s/l, fallback)`.
- User-configurable marker color defaults (`--cc-bg` / `--cc-fg` defaults) and intentional rainbow `conic-gradient` are exempt.
- No `!important`; override by raising selector specificity (e.g. scope with a specific ancestor) or using CSS variables.

## If the bot reports a new CSS warning

1. Find the exact property/feature in `styles.css`.
2. Add **all properties in the same feature category** to the project guard (and tests).
3. Replace the usage in `styles.css` with a supported equivalent.
4. Run both lint layers + full gate; 0 warnings.

## Guard implementation notes

- Mask comments and strings while checking to preserve line numbers.
- Check the CSS statically (regex/token scan) for the project layer; the official layer comes from stylelint's JSON output.
- Fail (non-zero exit) on any finding — lint is a hard gate.
