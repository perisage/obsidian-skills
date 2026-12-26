---
name: obsidian-plugin-release
description: "Run the Obsidian community plugin release and review gate: 7-category pre-flight (Releases, Network requests, Behavior, CSS lint, Dependencies, Code obfuscation, Build verification), CSS compatibility lint, version bump, tag, and bilingual release notes. Use when the user asks to release, publish, version-bump, write release notes, or when the Obsidian review reports lint/CSS issues."
---

# Obsidian Plugin Release

Owns the review pre-flight and the CSS lint gate. Stages are ordered and must not be skipped. Concrete commands come from the repo: read `package.json` scripts, `AGENTS.md`, `docs/release-checklist.md` (or equivalent) first — this skill defines the rules and order, the repo scripts are the source of truth for exact commands.

## Ordered stages

### 1. preflight — the Obsidian 7-category review gate

Run the repo's gate script (commonly `pnpm run release:check` chaining build + tests + lint + review script). Require **0 failed** and read every INFO line. Verify each category:

| Category | What to verify |
|---|---|
| **Releases** | `manifest.json` version matches tag (no `v` prefix), `versions.json` has the entry, `id`/`name` unchanged, `minAppVersion` correct, release assets complete (`main.js`, `manifest.json`, `styles.css`). |
| **Network requests** | No `fetch`/XHR/WebSocket/remote URLs unless explicitly user-facing and documented; no telemetry, no auto-updater, no external runtime. |
| **Behavior** | No obfuscated/dynamic code, no eval, no `fs` in mobile-capable builds, only allowed external `require()`s (`obsidian`, `@codemirror/*`; no `electron`/Node when `isDesktopOnly:false`), no data harvesting. `vault.getMarkdownFiles` / clipboard usage is acceptable only when the declared feature needs it — treat review *Recommendations* as explainable, not mandatory-to-fix. |
| **CSS lint** | See stage 2 — must be zero warnings. |
| **Dependencies** | Dev deps used for build only; no unnecessary production deps; lockfile consistent; `pnpm install --frozen-lockfile` works. |
| **Code obfuscation** | No obfuscated source in repo; bundle is from esbuild production only. |
| **Build verification** | `pnpm run build` runs typecheck + esbuild production; `main.js` at repo root, non-empty, no sourcemap / `sourceMappingURL`, no `.map` file, updated after latest source/config change. |

Also: do not finish the gate with any lint errors or warnings; `git diff --check` clean.

### 2. css — CSS compatibility lint (part of the CSS lint category)

Run **both** layers when the repo has them:

1. **Official Obsidian Stylelint** — `stylelint-config-obsidianmd` + `stylelint-no-unsupported-browser-features` (doiuse). Target an Electron baseline at or below `minAppVersion` (strictest available data, e.g. `electron >= 28`) so partially-supported features like `multicolumn` are caught before the bot reports them. Disable only non-compatibility style rules; every compatibility rule stays on. **No `stylelint-disable`.**
2. **Project static guard** — `!important`, external resources (`url(http...)`), partially supported selectors/at-rules/functions/units.

For the full banned-feature list and safe replacements, read `css-lint.md` (same directory as this file). Quick reference: `column-gap`/`columns`/`column-*` & `break-*` → use `gap` / flex-grid; `clip-path` → visually-hide 1px technique; `:has()` → raise specificity; `oklch()`/`light-dark()` → hex/rgb/`color-mix()`; internal data via `subgrid`, `@container`, modern viewport units, `backdrop-filter`, `text-wrap: balance` → avoid.

### 3. bump

- Bump level: new feature → minor; fixes / user-facing polish → patch (follow the repo's stated convention).
- Update `package.json` `version`, `manifest.json` `version`, `versions.json` (`"<version>": "<minAppVersion>"`), and any doc tracking the last release (e.g. ROADMAP 最近发布版本).
- Re-run the full gate after bumping — must still be 0 failed.

### 4. tag

- Commit message `Release x.y.z` (match repo history style).
- Create a **lightweight** tag **without leading `v`** (e.g. `git tag 1.15.6`). v-prefixed tags are forbidden.
- Push branch and tag: `git push origin main && git push origin x.y.z`.
- Verify `git rev-parse HEAD` == `git rev-parse origin/main` and the tag is on the remote.
- GitHub Actions (tag-triggered) runs the full gate then creates a **draft** Release with `main.js`, `manifest.json`, `styles.css` and build attestations.

### 5. release-notes — bilingual, single Markdown block

**Format rule (non-negotiable):** one Markdown code block contains English and Chinese versions separated by `---`; identical content in both languages; concise; follow standard Markdown spacing (blank lines before and after headings, `---`, and lists); no version-number heading — the release/tag already displays the version.

````markdown
## English

### Improvements

- **Topic**: one concise sentence.

### Behavior Changes

- Only if applicable.

---

## 中文

### 改进

- **主题**：一句话说明。

### 行为变更

- 仅在有变更时保留。
````

- Same bullets, same count, same meaning in both languages.
- `## English` / `## 中文` are top-level headings (level 2), aligned with each other, separated by a `---` rule with a blank line before and after it.
- Category headings (`### Improvements` / `### 改进`, `### Behavior Changes` / `### 行为变更`) one level below the language heading — never siblings of the language heading.
- Blank line around every heading, horizontal rule and list block (Markdown conventions).
- Do **not** add a `## x.y.z` version heading; keep category headings only when applicable (omit Behaviour Changes if empty).
- No exaggerated claims, no unverified features; only what shipped since the previous tag.
- For tiny releases bullets-only is fine, but both languages and identical content are still required.

### 6. publish — human-only hand-off

- Tell the user to wait for the GitHub Actions draft Release, verify assets (`main.js`, `manifest.json`, `styles.css`), then click **Publish Release** manually.
- Suggest clicking **Check for new releases** on community.obsidian.md after publishing.
- Never call GitHub APIs to publish on the user's behalf. Never force-push tags.

## Hard stops

- Do **not** bump version, tag, push, or publish unless the user explicitly asked for that release.
- Do **not** auto-publish a GitHub Release — always leave the manual Publish to the user.
- Do **not** finish a release without preflight passing (0 failed) and without running the CSS gate.
- Release notes must have both languages, one code block, identical item lists, no version heading (`## English` / `## 中文` separated by `---`).

## Failure handling

- Gate fails: fix root cause, never bypass (`stylelint-disable`, skipping a check, weakening a rule). If Obsidian reported a new CSS warning, add that feature **category** to the guard **and** fix the CSS.
- Version already tagged (INFO line in gate): bump the version before releasing.
- Existing v-prefixed or unexpected tag state: stop and ask the user; don't rewrite history.
- Release notes missing a language, inconsistent, or split across blocks: rewrite before delivering.
