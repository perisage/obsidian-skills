# Dev mode — Obsidian plugin coding conventions

The repo's `AGENTS.md` is the source of truth for project specifics. This file lists the general Obsidian conventions and per-change-type checklists. Read `AGENTS.md` before editing; follow both (project specifics win where stricter).

## Core invaraints (always true)

- **No network / telemetry / external runtime**; no auto-updater. Read only the vault files the feature needs.
- **Mobile (`isDesktopOnly: false` default)**: every interaction must work on touch. Never rely on HTML5 `draggable`/`dragstart`; use Pointer Events (`pointerdown/move/up`, `touch-action: none`, threshold, `pointercancel`/blur cancel) plus keyboard/menu alternatives. Touch targets large enough; labels/aria on new controls.
- **Cleanup**: every listener/timer/extension registered through `this.registerEvent`, `registerDomEvent`, `registerInterval`, `registerEditorExtension`, `registerMarkdownPostProcessor`; hand-managed timers must be cleared on unload/close.
- **Popout windows**: resolve `ownerDocument` / `ownerDocument.defaultView` from the element, never global `document`/`window`.
- **No `!important`**; CSS must pass the Obsidian CSS lint gate (see `css-lint.md`).
- **Non-destructive**: highlights are display-only; never rewrite note source unless it is an explicit, undoable command (use editor transactions to keep undo stack).
- **Performance**: lazy init; never do vault-wide work in `onload`; debounce/throttle file-system/editor events; yield to the UI thread in long loops (`window.setTimeout(0)` slices).

## Per change-type checklists

### New settings field

- Add it to the settings interface with a **default** (normalize on load: `normalizeX(saved?.x)`).
- Backward compatibility: only convert fields from **released** schemas; don't build migration for unreleased shapes. New fields just need a safe default.
- Persist via the plugin's `saveData` path (debounced if the repo has a saver; flush on close/unload/quit).
- Update settings UI (declarative definitions and legacy fallback if the repo supports both), add i18n (en/zh), search aliases if searchable.
- If the field affects rendering, route it through the existing refresh path (`scheduleRefresh` or equivalent) and avoid rebuilding the matcher for UI-only prefs.

### New command

- Stable command ID (`id: 'your-command-id'`) — **never rename** after release.
- Provide `callback` or `editorCallback` / checkbox variants as appropriate.
- Add to command palette docs and README; add tests for the pure logic (edit planning/mapping).

### New UI control / view change

- Use Obsidian DOM helpers and theme CSS variables (`--background-*`, `--text-*`, `--interactive-*`, etc.).
- Support Obsidian 1.13+ declarative settings when present; keep legacy path working.
- Keyboard accessibility + focus/tab order + aria labels.
- Popout-safe event targets.
- Don't rely on `window`/`document` for timers in components that can be rendered in popouts (see `setTimeout`/`ownerDocument`).

### New listener / timer

```ts
this.registerEvent(this.app.workspace.on('file-open', (f) => { /* ... */ }));
this.registerDomEvent(activeWindow, 'resize', () => { /* ... */ });
this.registerInterval(window.setInterval(() => { /* ... */ }, 1000));
```

- Anything not returned by `register*` must be removed in `onunload` / `dispose()`.
- Debounce editors' `editor-change` if the repo already does; avoid duplicate work.

### New vault scan / index logic

- Keep work incremental: single-file validate on edits (no whole-vault enumeration), cache by path, skip unchanged.
- Yield to the UI thread in slices; report progress but don't re-render on every tick (decouple progress from rendering).
- Compare old/new results before mutating cache/notifying views.

### Tests & done criteria

- Pure logic → Vitest unit tests; perf-sensitive logic → benchmark test (`tests/performance.test.ts` style); editor geometry → change-range tests.
- Run build + `pnpm test` + `pnpm run lint` and `git diff --check` before finishing.
- Update the repo's docs (AGENTS / ROADMAP / manual checklist / README if user-facing) in the same change.
- Report what changed, which files, and what the user should verify in Obsidian (with reload steps).

## Do / don't (Obsidian agent guidance)

**Do**: stable command IDs; defaults+validation in settings; idempotent init so reload/unload doesn't leak; `this.register*` for cleanup.

**Don't**: network calls without obvious user-facing need + docs; features needing cloud service without opt-in; storing/transmitting vault contents; obfuscated code; `!important`; CSS features flagged by Obsidian lint.

## Common task snippets

- `addCommand`, `loadData`/`saveData`, `registerEvent/registerDomEvent/registerInterval` examples are in the repo `AGENTS.md` "Common tasks"; refer to them rather than duplicating.
- After a build, if the plugin doesn't load: `main.js` + `manifest.json` must sit at top level of `<Vault>/.obsidian/plugins/<plugin-id>/`.
