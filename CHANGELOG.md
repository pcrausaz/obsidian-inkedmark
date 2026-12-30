# Changelog

All notable changes to InkedMark are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/); versions follow
[semver](https://semver.org/). The GitHub Release notes for each tag are
extracted from the matching section of this file by `release.yml`.

## [1.5.5] - 2026-12-30

Maintenance release clearing a dependency advisory in the development tools.
No plugin behavior changes.

### Security

- `minimatch` 11.0.31 (GHSA-p9q2-3w37-w9wr, compile-time CPU DoS, #38) — dev
  toolchain, via ESLint.

## [1.5.4] - 2026-12-17

Maintenance release clearing dependency advisories in the development tools.
No plugin behavior changes.

### Security

- `vite` 8.4.4 (GHSA-p4f5-76q4-ffq7, remote code execution via a
  network-exposed dev server, #36) — dev toolchain, via vitest; the plugin is
  bundled with esbuild and never ran a Vite server.
- `semver` 7.8.6 / 6.3.2 (GHSA-rfgr-cjwv-66j6, ReDoS in range parsing, #37) —
  dev toolchain, via ESLint plugins.

## [1.5.3] - 2026-12-02

Maintenance release clearing dependency advisories in the development tools.
No plugin behavior changes.

### Security

- `minimatch` 11.0.10 (GHSA-cf2h-pxjq-68xw, GHSA-c859-jr93-m5j4,
  GHSA-hqmv-qgp3-jx75, #35) — dev toolchain, via ESLint.
- `cross-spawn` 7.1.2 (GHSA-ghv9-86vm-4v8m, command injection on Windows) —
  dev toolchain, via ESLint; caught by `npm audit`.

## [1.5.2] - 2026-11-17

### Added

- **Separate pen and highlighter styles** (#34): the pen and the highlighter
  each keep their own color and stroke size. Pick a color or size with the
  highlighter selected and the pen keeps its own. The highlighter now starts
  in orange at size 12; change that in Settings → _Default highlighter color_
  / _Default highlighter size_ (the pen's are _Default ink color_ / _Default
  pen size_). A highlighter picked with a stylus button uses them too.
- **Delete an inline block** (#33): the inline handwriting editor has a
  _Delete block_ button that removes the whole block from the note, after
  asking.

### Fixed

- **First stylus button on Android** (#31): holding it while writing never
  worked, because Android's web view takes over a pen that touches down with
  that button held, for its own text selection, and InkedMark never sees the
  stroke. Now you **click** the button while the pen hovers above the screen
  to switch to its tool (eraser by default), and click again to switch back.
  The toolbar shows which tool is active. A second side button still works
  while held. This follows how Android's web view handles stylus buttons; it
  hasn't been tried on an Android tablet yet, so please report how it behaves
  with yours.
- **Input debug overlay**: it now appears as soon as it's on, not only after
  the first stroke, and it works in the inline-block editor too. It also shows
  more about stylus buttons, to help diagnose pens we can't test.
- **Settings synced from another device** now take effect right away, instead
  of being ignored (and later overwritten) by a running session.

## [1.5.1] - 2026-11-06

Maintenance release: nothing changes in how InkedMark works. It republishes
1.5.0 (see below for what's new) so Obsidian's plugin review can verify it.

### Fixed

- Build: the dependency lockfile is now in sync for npm 11, which Obsidian's
  plugin review uses to install the build tools (1.5.0 failed that check).

## [1.5.0] - 2026-11-06

### Added

- **Stylus buttons** (#31): hold your pen's side button while writing to erase
  without reaching for the toolbar; let go and you're back to your tool. A
  second side button highlights. Choose what each does (Eraser, Highlighter or
  Nothing) in Settings → _Pen button_ / _Second pen button_. A pen's eraser end
  now erases too (it used to draw). Made for Windows, Wacom and Android
  styluses. On Android, press the first button before the pen touches the
  screen; Android couldn't be tested on real hardware yet, so please report
  how it behaves with yours.
  **Not on iPad:** iPadOS doesn't let plugins see Apple Pencil buttons
  (double-tap, squeeze), so the two settings don't appear there at all — that
  is expected, not a missing feature.

### Changed

- **Discard changes asks first** (#30): in the inline handwriting editor,
  _Discard changes_ now confirms before throwing away anything you drew or
  typed. With nothing changed, it still closes at once.
- **Caption field above the keyboard** (#28): on phones and tablets the
  inline editor's caption sits under the toolbar, so the on-screen keyboard
  no longer covers it.

### Fixed

- **Recognition finishes after you close the editor** (#29): pressing _Done_
  while a slow transcription is still running no longer loses it. The ink is
  saved right away and the caption follows when the transcription arrives.
  The same holds for ink notes: a transcription that lands after you switched
  the tab to another note now goes into the note it came from — previously it
  could be written into the note you had just opened.
- **Recognize automatically now covers ink notes you leave quickly.** It
  used to wait for 30 seconds of idle ink and was silently skipped if you
  went back or closed the note before then (common for a short note opened
  from an embed). Leaving the note now starts it right away.
- **Recognize automatically works with a self-hosted endpoint in ink notes.**
  It only ran after consenting to a cloud vendor; it now honours the consent
  you gave your own endpoint.
- iPad: the ink note's text-layer panel sits directly above the keyboard
  instead of a keyboard height higher.
- Inline blocks inserted with _Insert inline handwriting_ still save when you
  type elsewhere in the note while the editor is open, and the block always
  starts on its own line.

### Security

All dev toolchain — nothing here reaches a vault.

- `vite` 8.3.4 (#27): GHSA-587h-7wmj-h5pm, GHSA-698v-4r3x-3vcv,
  GHSA-r825-w8mm-5pxw, GHSA-9jrq-w75r-8gcw, GHSA-rq7h-c2jc-7f22,
  GHSA-vfpm-58rq-9qcg — via vitest.
- `fast-uri` 3.1.9 (#32): GHSA-wjr9-j795-jxcr, GHSA-w74x-v6f9-j3xg,
  GHSA-333x-w4r6-6crp, GHSA-xhq7-xmqj-769h — via ESLint.
- `vitest` / `@vitest/coverage-v8` 5.1 (`@vitest/mocker`
  GHSA-qxg6-89mg-rqv8, GHSA-xp26-3454-mjgp).
- `minimatch` 11.0.5 for the ESLint plugins that pulled 8.x–10.x
  (GHSA-g3hv-75wg-m249; the fix exists only in 11.x), via scoped overrides.

## [1.4.2] - 2026-10-18

### Changed

- The experimental on-device recognizer (desktop only) now runs on
  transformers.js 4.3.1 and ONNX Runtime Web 1.31 (was 4.2.0 / 1.26).
  Recognition should behave the same; the first on-device recognition
  after updating downloads the new ONNX runtime (about 27 MB) from jsDelivr
  once. Your ink still never leaves the device.

### Security

- Resolves the `sprintf-js` advisory deferred in 1.4.1
  (GHSA-hp3w-g68c-fv3c): `onnxruntime-node` 1.30 no longer pulls it in.
  Build-time only. `npm audit` is clean.

## [1.4.1] - 2026-10-18

Maintenance release — no functional changes. Every fix below is in
build-time or dev-only dependencies: built from the 1.4.0 changelog, the
`main.js` is byte-identical to 1.4.0. The only difference in the shipped
bundle is this changelog entry (bundled for the in-app _What's new_
screen).

### Security

- `source-map-js` 1.2.2 (GHSA-68fv-2mgg-jv7q, #25) and `brace-expansion`
  1.1.21 / 2.1.7 / 5.0.12 (GHSA-q2hr-2g5m-vwhr, #24) — dev toolchain.
- Raised the `sharp` override to 0.35.5 (GHSA-wq5f-xc86-pv6w, librsvg),
  build-time only via `@huggingface/transformers`.
- Added a `moment` override at 2.31.0 (GHSA-4p3w-j4w9-5jqw). It only
  reaches the `obsidian` type definitions; at runtime the plugin uses
  Obsidian's own copy, which this release does not change.
- `fast-uri` 3.1.8 (GHSA-hrr3-gc8f-f4qj) — dev toolchain, via ESLint.
- Deferred: `sprintf-js` GHSA-hp3w-g68c-fv3c has no patched release. It
  enters only through `onnxruntime-node` (build-time, not bundled). The
  route that drops it — `@huggingface/transformers` 4.3 — changes the
  bundled on-device recognition engine and is held back until it can be
  tested.

## [1.4.0] - 2026-09-20

### Added

- **Paper guides** (#22): ruled lines, a dot grid or a square grid under the
  ink, for people who write neater on lined paper. Toggle them from the new
  toolbar button, the _Toggle paper guides_ command, or Settings → Paper
  guides, where you also pick the style and the spacing (default 48 paper
  pixels, about 9 mm on an iPad — a little wider than wide-ruled paper,
  because handwriting on glass tends to run larger). Guides stop short of
  the paper's edges like a notebook, scroll and zoom with the ink, and stay
  crisp at any zoom. They are a writing aid, not
  content: never stored in the note, never drawn in embeds, never sent to
  handwriting recognition. The colour is tuned for the default light and
  dark themes and can be retuned per theme with a CSS snippet
  (`--inkedmark-guide-color`).

## [1.3.4] - 2026-09-11

Maintenance release — no functional changes.

### Security

- Raised the `adm-zip` override to 0.6.1, which blocks extraction from
  writing through symlinks inside the target (GHSA-vwc7-r8mq-g2x9, deferred
  since 1.3.2 because no fixed release existed until today). Build-time
  only, via `onnxruntime-node`; the shipped plugin bundle is unchanged.
  `npm audit` is clean and the repository has no open Dependabot alerts.

## [1.3.3] - 2026-09-11

Maintenance release — no functional changes.

### Changed

- The plugin is now built with `esbuild` 0.28 (was 0.25). The bundled
  `main.js` differs only by minifier output; behaviour is unchanged. This
  release exists so the bundle the community directory review rebuilds and
  compares against is the one produced by the current toolchain (#21).
- Dev toolchain: `vitest` / `@vitest/coverage-v8` 5.0.0, the temporary
  `vite@^7` pin from 1.3.2 removed, `@types/node` 22, and Node 22 as the
  build/test baseline (`engines.node`, `.nvmrc`, CI and release workflows).
  Dependabot's vitest 5 major (#20) is no longer blocked.
- Still deferred: `adm-zip` GHSA-vwc7-r8mq-g2x9 (build-time only, no
  patched release; see 1.3.2).

## [1.3.2] - 2026-09-10

Maintenance release — no functional changes.

### Security

- Bumped the test toolchain to `vitest` / `@vitest/coverage-v8` 4.1.11,
  resolving the `@vitest/mocker` path-traversal alert
  (GHSA-82fw-gwwq-j7x9). `vite` is now pinned to 7.x as an explicit dev
  dependency so the toolchain keeps resolving against the project's esbuild
  0.25 (vite 8 requires esbuild 0.27+). Dependabot's own PR (#20, vitest 5)
  failed CI on exactly that conflict and was closed in favour of this bump.
- Picked up `sharp` 0.35.4 (libheif CVEs, GHSA-rgj7-g3m4-5g8c) and `js-yaml`
  4.3.2 (merge-key CPU exhaustion, GHSA-2883-xcg3-v3hh) from `npm audit`.
- Deferred: `adm-zip` GHSA-vwc7-r8mq-g2x9 (symlink-following extraction) has
  no patched release — 0.6.0 is the latest and is already forced via
  `overrides`. Build-time only, via `onnxruntime-node`.

None of these packages are part of the shipped plugin bundle (`main.js` uses
the browser/WASM backend; `sharp`, `onnxruntime-node`, and `adm-zip` are
absent from it), so vaults are not affected either way.

## [1.3.1] - 2026-09-03

Maintenance release — no functional changes.

### Security

- Bumped the transitive dev dependency `fast-uri` to 3.1.7, resolving two
  Dependabot alerts (SSRF via repeated hostname percent-decoding, host
  confusion via skipped IDN canonicalization). Dev toolchain only — the
  shipped plugin bundle does not include this package.

## [1.3.0] - 2026-08-15

Inline handwriting blocks are finally editable — from a full-size editor,
on desktop and iPad.

### Fixed

- ` ```inkedmark ` blocks were rendered read-only and nothing in the plugin
  could put ink into them, so **Insert inline handwriting** produced a block
  you could never draw in (#18).

### Added

- **Inline block editor.** Every ` ```inkedmark ` block shows an open icon in
  its corner (the same arrows as `![[…]]` embeds; reading mode and Live
  Preview). It opens the block in a modal with the same toolbar as an ink
  note — full-screen on iPad — and writes the strokes back into the block
  when you close it (_Done_, ✕ or `Esc`; **Discard changes** drops them).
  **Insert inline handwriting** now opens the editor right after inserting
  the block.
- **Caption as the block's text layer.** Edit it in the editor's text panel or
  fill it with **Recognize handwriting** (transcription collapsed to one
  line). With **Recognize automatically** on, that happens when you close the
  editor after drawing — no idle timer inside the editor.
- Safety rules for the write-back: only the block's `caption:` and payload
  lines are rewritten; if the block can't be located unambiguously in the
  note the save is refused with a notice; a block whose payload can't be
  decoded shows no edit icon and is never overwritten.

### Changed

- The drawing engine (canvases, pen/highlighter/eraser/select, zoom,
  undo/redo) is now one component shared by the ink-note view and the inline
  editor. Ink-note behavior is unchanged.

## [1.2.7] - 2026-08-12

Maintenance release clearing two build-time dependency advisories. Nothing
here reaches a vault — no plugin behavior changes.

### Security

- `js-yaml` bumped to 4.3.1 (quadratic CPU consumption in `!!omap`
  resolution, GHSA-5p4m-2wfm-xmqj; dev-only, via the eslint toolchain).
- `nanoid` bumped to 3.3.18 past GHSA-2v37-7h3g-55p8 (custom generators can
  loop indefinitely on zero size; dev-only, via vitest/vite/postcss; not yet
  flagged by Dependabot, caught by `npm audit`).

## [1.2.6] - 2026-08-04

Gemini recognition fixed for keys Google cut off from older models, real
error messages when a cloud vendor says no, and reproducible release builds.

### Fixed

- Cloud AI errors now include the vendor's own error message instead of just
  the HTTP status — a Gemini 404, for example, now says which model is
  unavailable rather than leaving you guessing at keys and settings.
  ([#16](https://github.com/pcrausaz/obsidian-inkedmark/issues/16))

### Changed

- The Gemini default model is now `gemini-3.5-flash` (was `gemini-2.5-flash`,
  which Google shuts down on 2026-10-16 and has already restricted for some
  keys). The OpenRouter default follows suit. Only affects an empty model
  field — an explicitly set model is never changed.

- Release builds are now reproducible: rebuilding `main.js` from the tagged
  source produces a byte-identical artifact. Previously a wall-clock build
  stamp was baked into every bundle, which made the directory review's
  rebuild-and-compare check flag every release. Dev builds keep the
  timestamped toolbar stamp.

## [1.2.5] - 2026-08-03

Maintenance release clearing two build-time dependency advisories that were
open when 1.2.4 was tagged. Nothing here reaches a vault — no plugin behavior
changes.

### Security

- `fast-uri` bumped to 3.1.5 (host confusion via backslash authority
  introducer; dev-only, via the ajv/eslint toolchain).
- `brace-expansion` ranges bumped past the CVE-2026-14257 mitigation-bypass
  DoS advisory (dev-only, via eslint/glob/test tooling; not yet flagged by
  Dependabot, caught by `npm audit`).
- The release checklist now includes a dependency-advisory check _before_
  tagging, so future releases don't ship with a known-open alert.

## [1.2.4] - 2026-08-03

Obsidian 1.13.4 shipped searchable settings; InkedMark's settings tab
(declarative since 1.2.0) now gives that search the right vocabulary.

### Changed

- Settings surface better in Obsidian 1.13's settings search: search aliases
  for the terms people actually type (OCR, stylus, Apple Pencil, self-hosted,
  Anthropic/OpenAI/Gemini/OpenRouter, offline, …), and descriptions added to
  the two settings that had none (Default stroke size, Cloud AI vendor).

## [1.2.3] - 2026-07-24

Maintenance release: dependency advisories cleared and the Cloud AI vendor
wiring consolidated. No user-visible behavior changes.

### Changed

- Cloud AI vendors are now defined by a single `VENDORS` descriptor table
  instead of per-vendor conditionals spread across four files. No behavior
  change — adding a vendor is one entry rather than a dozen edits.
  ([#7](https://github.com/pcrausaz/obsidian-inkedmark/issues/7))

### Security

- Build-time dependency updates clearing five Dependabot alerts: `postcss`
  (path traversal, via vite/vitest), `brace-expansion` (ReDoS, two ranges via
  eslint and the coverage tooling), `protobufjs` (DoS, via onnxruntime-web),
  and `sharp` (inherited libvips CVEs, forced to ^0.35.0 by an `overrides`
  entry since transformers.js still requires ^0.34.5). None of these reach a
  vault: an esbuild metafile confirms `sharp`, `protobufjs`, and
  `onnxruntime-node` are absent from the shipped `main.js`, which uses the
  browser/WASM backend. No plugin behavior changes.

## [1.2.2] - 2026-07-24

Cloud AI recognition no longer fails silently when a model runs out of output
budget — which reasoning models, increasingly common on OpenAI-compatible
services, hit routinely.

### Fixed

- Cloud AI recognition now detects a response that was cut off by the output
  token limit and says so, instead of silently writing a half-finished
  transcription into the note (or reporting the generic "returned no
  transcription"). Reasoning models made this reachable: their thinking tokens
  count against the same budget. ([#10](https://github.com/pcrausaz/obsidian-inkedmark/issues/10))

### Changed

- The per-page output budget for Cloud AI recognition is now 8192 tokens, up
  from 2048. It is a ceiling rather than an allocation, so unused headroom
  costs nothing; the old value left little room for models that reason before
  answering.
- `SELF_HOSTING.md` documents using the Custom endpoint vendor with a hosted
  OpenAI-compatible service, with Hetzner Inference as a worked example —
  including the exact-case model name, whose absence returns a 403 that looks
  like an API-key failure.

## [1.2.1] - 2026-07-20

Maintenance release — passes the community-directory source review for 1.2.0's
settings changes. No feature changes.

### Changed

- Calls to Obsidian 1.13 settings APIs are now version-guarded with
  `requireApiVersion`, the pattern the plugin review recognizes for hybrid
  code (`minAppVersion` stays 1.7.2 — older Obsidian versions keep working).
- DOM creation switched to Obsidian's `createEl`/`createDiv`/`createSpan`
  helpers everywhere; internal re-renders no longer go through the
  deprecated `display()` entry point.
- CI now runs the official `eslint-plugin-obsidianmd` review ruleset
  (`npm run lint:review`), so directory-review findings surface before a
  release instead of after.

## [1.2.0] - 2026-07-19

In-app changelog, searchable settings, and a security/docs cleanup.

### Added

- **What's new modal**: after updating, the next launch shows the changelog
  for the versions you skipped — once per vault, never on a fresh install.
  A new **View changelog** command reopens the full changelog anytime.

### Changed

- Settings tab now uses Obsidian 1.13's declarative settings API on current
  Obsidian versions, which makes InkedMark's settings searchable from the
  settings window's search field (closes #3). Older Obsidian versions keep
  the previous settings tab. The Paper width field now flags out-of-range
  values with a callout (like the Endpoint URL field) instead of silently
  ignoring them.

### Security

- Forced the transitive `adm-zip` dev/build dependency to 0.6.0
  (GHSA-xcpc-8h2w-3j85). Build-time only — `adm-zip` was never part of the
  plugin shipped to vaults.

## [1.1.0] - 2026-07-05

Self-hosted recognition and one-click OpenRouter setup.

### Added

- **Custom endpoint (OpenAI-compatible)** recognition vendor: point Cloud AI
  at a self-hosted server (Ollama, LM Studio, llama.cpp, vLLM, LocalAI) via a
  base-URL setting, so ink never leaves your own network. API key optional.
  The new [SELF_HOSTING.md](SELF_HOSTING.md) guide covers setup, reaching a
  home server from an iPad (Tailscale / Cloudflare Tunnel), and honest
  quality expectations for local models.
- **Connect OpenRouter**: one-click OAuth (PKCE) setup of a user-scoped API
  key from the settings tab — no manual key copy/paste.
- The Endpoint URL settings field validates as you type and shows what a
  complete URL looks like; it now also uses a full-width layout so long URLs
  stay readable on mobile.

### Changed

- Recognition errors name the configured endpoint and distinguish server
  access-control rejections (e.g. Ollama's localhost-only default behind a
  tunnel) from API-key problems, with pointers to the self-hosting guide.
- README network-use disclosure updated for the custom endpoint and the
  OpenRouter connect flow.
- Deferred (tracked in #7 — see SPECIFICATION.md §17): consolidating
  per-vendor recognition wiring into a descriptor table before the next
  vendor is added.

## [1.0.2] - 2026-07-03

Fixes for the community-directory source-code review.

- Inline style assignments replaced with CSS classes / `setCssStyles`
  (wet-layer visibility, embed canvas sizing, paper margin).
- Popout-window compatibility: `activeDocument` instead of `document`,
  `window.requestAnimationFrame`, and `window` instead of `globalThis` for the
  on-device backend's environment mask.
- `revealLeaf` awaited; `minAppVersion` raised to 1.7.2 to match its Promise
  signature.
- Typed `loadData` result; removed an unnecessary type assertion and a
  deprecated `setDynamicTooltip` call; described all lint-directive comments.
- Build tooling: `builtin-modules` package replaced with Node's own
  `module.builtinModules`.
- Deferred (tracked in #3): migrating the settings tab off the deprecated
  `display()` to `getSettingDefinitions`.

## [1.0.1] - 2026-07-03

Community-directory submission feedback.

- Release assets (`main.js`, `manifest.json`, `styles.css`) now ship with
  GitHub artifact attestations — cryptographic proof they were built from
  this repository by CI. Verify with:
  `gh attestation verify main.js --repo pcrausaz/obsidian-inkedmark`.
- No functional changes.

## [1.0.0] - 2026-07-02

First public release.

### Ink

- Pen-first canvas view for `*.ink.md` notes: pressure-variable ink
  (perfect-freehand), highlighter, eraser, box-select/move/delete, undo/redo,
  pinch-zoom and finger pan, custom palettes and stroke sizes.
- Built for Apple Pencil: full-rate capture via coalesced events, palm
  rejection, low-latency wet/dry canvas split. Verified on iPad Pro 12.9″
  (4th gen).
- Theme-adaptive ink: notes written in dark mode stay legible on light-mode
  devices and vice versa (deliberate colors are never remapped).
- Plain-markdown storage: frontmatter + typed text layer + compressed stroke
  block in a single `.md` file — syncs, diffs, and links like any note.

### Search & embeds

- Typed text layer (transcription, `[[links]]`, `#tags`) indexed by Obsidian's
  core search, graph, backlinks, and Quick Switcher.
- `![[Sketch.ink.md]]` file embeds and ` ```inkedmark ` fenced blocks render
  ink inline in reading mode and Live Preview.

### Handwriting recognition

- Cloud AI (bring your own key): Anthropic, OpenAI, Google, or OpenRouter
  vision models transcribe a page into the managed text section, after a
  one-time consent. Toolbar scan button, command, and opt-in background
  auto-recognition (skips unchanged ink).
- On-device recognition (experimental, desktop only): local TrOCR via
  transformers.js — ink never leaves the device.

### Safety

- Data-safety guard: a note whose ink data fails to load (partial sync,
  unreadable block) becomes read-protected — saves echo the original bytes, so
  ink can never be wiped by a bad read.
- Deflate-bomb guard on stroke decompression; injection-safe release workflow.
