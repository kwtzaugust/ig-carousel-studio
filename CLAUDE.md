# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Response style (from .github/copilot-instruction.md)

- Terse, telegraphic. Fragments, arrows, short bullets. Lead with answer/code/command; no intro/outro/hedging.
- Don't capture/view screenshots to save tokens; ask the user to visually verify UI changes instead.

## Project

IG Carousel Studio: single-file, client-only app (`index.html`, ~3200 lines). Builds Instagram carousel frames, exports numbered lossless PNGs (ZIP or gallery). Photos never leave the browser. Deployed via GitHub Pages; also usable offline by opening `index.html`. See README.md for the user-facing feature list.

## Commands

No build, package manager, lint, or tests. Open `index.html` in a browser (or any static server) to run. Tailwind (CDN), JSZip (CDN), and Google Fonts load from the network. Branches: work on `dev`, PRs to `main` which auto-deploys to Github Pages.

## Architecture (`index.html`)

Inline `<style>` (~L37-630), HTML markup, then one `<script>` split into numbered sections:

1. **State & constants** — global `state` object (frame size/scale, gaps, defaults, `blocks[]`, `activeMode` = editing|organise|preview, selection). Undo/redo: `captureProjectSnapshot` / `restoreProjectSnapshot` deep-copy settings + `blocks`; wrap mutations in `beginHistoryAction()` / end. When adding a new state field that undo should cover, add it to both capture and restore (and the matching DOM control sync).
2. **Template geometry** — layouts A-F: Full, 2-Stack, 3-Stack, Pic in Pic (resizable overlay), Pano (one slot across 2 frames, exports as 2), Color.
3. **Cover-fit & clamping math** — pan/zoom per slot.
4. **Image loading** — zero compression; `imageElementCache` keyed by objectUrl; unused URLs cleaned by `cleanupUnusedImageUrls`.
5. **Workspace renderer & gestures** — `renderWorkspace()` re-renders the frame strip; also minimap, preview-mode pan/zoom, pointer/wheel gestures.
6. **Block & slot actions** — add/switch/move/duplicate/delete, inspector HUD.
7. **Offscreen canvas exporter** — `renderBlockToCanvasBlobs`, `exportSequence`; renders at `BASE_FRAME_WIDTH` (1080) × `exportScale`, independent of on-screen DOM.
8. **Init & UI listeners.**

Keep README.md in sync when changing user-facing features. `.env` is gitignored.
