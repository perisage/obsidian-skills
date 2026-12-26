# Release mode — Obsidian community plugin

Use when the user asks to release, publish, version-bump, write release notes, or when the Obsidian review reports lint/CSS issues. This mode **owns** the review pre-flight and CSS lint gate — they are stages here, not separate skills.

## Stage 0 — Understand the repo before touching anything

1. Read `package.json` scripts, `manifest.json` (id, name, version, minAppVersion, isDesktopOnly), `versions.json`, `version-bump.mjs` if present.
2. Read `AGENTS.md` and `docs/release-checklist.md` (or equivalent) — they define the repo's authoritative rules.
3. Confirm working tree state (`git status --short`), current version, latest tag (`git tag --sort=-creatordate`), last release commit.

## Stage 1 — Pre-flight: the Obsidian 7-category review gate

The Obsidian review bot checks seven categories. Verify all of them before any release; run the repo's gate script (commonly `pnpm run release:check` chaining build + tests + lint + review script). Require **0 failed** and read every INFO line.

| Category | What to verify |
|---|---|
| **Releases** | `manifest.json` version matches tag (no `v` prefix), `versions.json` has the entry, `id`/`name` unchanged, `minAppVersion` correct, release assets complete (`main.js`, `manifest.json`, `styles.css`). |
| **Network requests** | No `fetch`/XHR/WebSocket/remote URLs unless explicitly user-facing and documented; no telemetry, no auto-updater, no external runtime. |
| **Behavior** | No obfuscated/dynamic code, no eval, no `fs` in mobile-capable builds, only allowed external `require()`s (`obsidian`, `@codemirror/*`; no `electron`/Node when `isDesktopOnly:false`), no data harvesting. `vault.getMarkdownFiles` / clipboard usage is acceptable only when the declared feature needs it — treat review *Recommendations* as explainable, not mandatory-to-fix. |
| **CSS lint** | See Stage 2 — must be zero warnings. |
| **Dependencies** | Dev deps used for build only; no unnecessary production deps; lockfile consistent; `pnpm install --frozen-lockfile` works. |
| **Code obfuscation** | No minified/obfuscated source in repo; bundle is from esbuild production only. |
| **Build verification** | `pnpm run build` runs typecheck + esbuild production; `main.js` at repo root, non-empty, no sourcemap / `sourceMappingURL`, no `.map` file, updated after latest source/config change. |

Also: do not finish the gate with any lint errors or warnings; `git diff --check` clean.

## Stage 2 — CSS gate (part of category "CSS lint")

Run **both** layers if the repo has them:

1. **Official Obsidian Stylelint** — `stylelint-config-obsidianmd` + `stylelint-no-unsupported-browser-features` (doiuse). Target an Electron baseline below `minAppVersion` (strictest available data, e.g. `electron >= 28`) so partially-supported features like `multicolumn` are caught before the bot reports them. Disable only non-compatibility style rules; every compatibility rule stays on. **No `stylelint-disable`.**
2. **Project static guard** — `!important`, external resources (`url(http...)`), partially supported selectors/at-rules/functions/units. Always fails the build.

See `css-lint.md` for banned feature list and safe replacements.

## Stage 3 — Version bump

- Determine bump level: new feature → minor; fixes/users-facing polish → patch. (Follow the repo's stated convention.)
- Update `package.json` `version`, `manifest.json` `version`, `versions.json` (`"<version>": "<minAppVersion>"`), and any doc that tracks the last release (e.g. ROADMAP "最近发布版本").
- Re-run the full gate after bumping. A bump must also pass `pnpm run release:check` with 0 failed.

## Stage 4 — Commit, tag, push

- Commit message: `Release x.y.z` (repo style may vary; match existing history).
- Tag: **lightweight**, **no leading `v`** (e.g. `git tag 1.15.5`). Reject `v-prefixed` tags — the repo guard enforces it.
- Push branch and tag: `git push origin main && git push origin x.y.z`.
- Verify `git rev-parse HEAD` == `git rev-parse origin/main` and tag is on remote.
- GitHub Actions (tag-triggered) runs the full gate then creates a **draft** Release with `main.js`, `manifest.json`, `styles.css` and build attestations.

## Stage 5 — Release notes (bilingual, single block)

**Format rule (non-negotiable):** one Markdown code block contains English and Chinese versions; the content must be identical in both languages; keep it concise; use the heading hierarchy below.

````markdown
## x.y.z

### English

#### Improvements

- **Topic**: one concise sentence.

#### Behavior Changes

- Only if applicable.

### 中文

#### 改进

- **主题**：一句话说明。

#### 行为变更

- 仅在有变更时保留。
````

Rules:
- Same bullets, same count, same meaning in both languages.
- `### English` / `### 中文` at the same heading level; category headings (`#### Improvements` / `#### 改进`, `#### Behavior Changes` / `#### 行为变更`) one level below, never siblings of the language heading.
- No exaggerated claims, no unverified features; only what actually shipped since the previous tag.
- For very small releases the heading can be `### English` → bullets only, but both languages and identical content still required.

## Stage 6 — Hand-off to human publish

- Tell the user: wait for GitHub Actions draft Release, verify assets (`main.js`, `manifest.json`, `styles.css`), then click **Publish Release** manually.
- Suggest clicking **Check for new releases** at community.obsidian.md after publishing.
- Never call GitHub APIs to publish on the user's behalf. Never force-push tags.

## Failure handling

- Gate fails: fix root cause, never bypass (`stylelint-disable`, skipping a check, weakening a rule). If Obsidian reported a new CSS warning, add that feature category to the guard **and** fix the CSS.
- Version already tagged: bump the version before releasing (INFO line in gate).
- Existing tags with `v` or unexpected state: stop and ask the user; don't rewrite history.
- Release notes missing a language, inconsistent, or outside one code block: rewrite before delivering.
