---
name: obsidian-plugin-perf-audit
description: "Read-only performance audit for Obsidian plugins with a prioritized plan: inspect hot paths (editor, Reading view, vault index, Marker Tree render, settings/save, startup), produce a panorama + P0/P1/P2 list, then per-item plan and benchmark-backed verification. Use when the user asks for a performance review, optimization assessment, or what is still worth optimizing."
---

# Obsidian Plugin Perf Audit

Use when the user asks for a performance audit, optimization review, or "what is still worth optimizing". **Read-only until the user confirms a plan.**

## Step 1 — Audit (read-only)

Look at the hot paths that run on every user interaction or on startup:

1. **Editor path**: CodeMirror extension build/update on each keystroke (region analysis, decoration build, regex scanning, style computation).
2. **Reading view**: markdown post-processor per block; text-node wrapping; duplicate scans.
3. **Vault indexing**: full enumeration (`getMarkdownFiles`), reads (`cachedRead`/`getViewData`), sorting, filtering, facets, progress ticks, cache invalidation.
4. **Marker Tree rendering**: model build, DOM reconciliation (keyed diff), sort/filter, expansion state; does progress re-render the list?
5. **Settings / save**: debounce and flush behavior; does saving settings trigger a full re-render or matcher rebuild?
6. **Startup (`onload`)**: heavy work before layout ready? Leaked listeners/timers?

Method:
- Read the code (entry functions, loops, caches, invalidation conditions) and existing tests/benchmarks (`tests/performance.test.ts` or similar).
- Quote evidence: file:line, loop bounds (N files × M lines), complexity (e.g. O(N log N) per tick).
- Separate **measured** (benchmark/test output) from **suspected** (code reading).
- Look specifically for: repeated allocation in hot loops, regex recreation, scanning the same text twice, re-sorting/re-normalizing cached data, O(N) vault enumeration per operation where O(1)/incremental is possible, UI-thread blocking, event storms without debounce, unnecessary refresh granularity, memory retention (stale view refs, unbounded maps/caches).

## Step 2 — Report (no code changes)

Output structure:

1. **全景** — one paragraph + a short timeline/table of where time goes across the hot paths.
2. **分级清单** — items grouped:
   - **P0**: correctness-adjacent or visibly janky in normal use (e.g. every keystroke rescans the whole note; scan progress re-renders the list every 60ms; per-note open-tab enumeration).
   - **P1**: notable but secondary (batch read enumerating tabs per file; save+refresh coupling).
   - **P2**: low-risk tidy (redundant cached fields, stale references, unbounded store).
3. For each item: location (file), symptom, root cause, impact, suggested direction, rough effort/risk.
4. Flag whether each is worth *now* (if nothing compelling remains, say so and list optional deep dives with why-not-now).

Ask the user to select items / confirm order.

## Step 3 — Plan per selected item (wait for "execute")

Per item:
- **目标** (what improves, measurable).
- **改动** (files/functions, design: incremental cache, snapshot, precomputed visuals, decoupling, debounce).
- **测试** (new unit tests + benchmark/parity tests; guard assertions such as `maxScanned <= block + 2`).
- **验证** (build/test/lint/diff-check + manual steps for Obsidian + benchmark numbers before/after if available).
- **范围边界** (what is explicitly not changed).

Only output the plan until the user says execute.

## Step 4 — Implement and verify

- Implement one item at a time; keep behavior parity (fuzz/parity tests where incremental replaces a full scan).
- Run the repo's `release:check` (or build + test + lint) and `git diff --check`.
- Report changed files and what to observe manually in Obsidian; wait for user confirmation before commit.

## Never do in this mode

- Don't change code during the audit or before plan confirmation.
- Don't claim "faster" without a number, benchmark assertion, or complexity argument.
- Don't micro-optimize style-only issues; each item must have a user-perceivable or measured effect.
- Don't introduce persistent disk caches, virtual scrolling, automata matchers, or other architecture rewrites without explicit user approval (list them as optional deep dives instead).

## Additional reference

`perf-audit.md` (same directory) mirrors this method in full for quick lookup.
