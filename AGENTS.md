# AGENTS.md

This file provides guidance to coding agents (Codex, Cursor, Claude Code and others) when working with code in this repository.

## What this is

Flecha is an Arc-style browser built on a Chromium 158 fork (macOS, Apple Silicon). The repo does **not** contain Chromium: it holds patches against a separate Chromium checkout, a TypeScript "shell" extension that draws the whole UI, and a Node native messaging host. An earlier Electron version exists only in git history, but comments in `shared/` and `shell/` still refer to it ("as in Electron", `window.flecha`).

## Commands

There is no test suite and no linter. The only check is the typecheck.

```bash
npm ci
npm run typecheck                      # tsc on chromium/shell and chromium/native-host (strict); must pass
npm run shell:typecheck | host:typecheck   # one half only

node chromium/shell/build.mjs          # bundle the shell into chromium/shell/dist (esbuild)
npm run shell:watch                    # same, rebuild on save
npm run host:build                     # bundle the native host to chromium/native-host/dist/flecha-host.cjs

chromium/scripts/build.sh              # apply.sh, then autoninja -C out/Dev chrome (needs a Chromium checkout)
chromium/scripts/run.sh                # launch out/Dev/Flecha.app with --flecha-shell-dir=chromium/shell/dist
chromium/scripts/install-native-host.sh [--app /Applications/Flecha.app]
chromium/scripts/build-release.sh --dmg   # signed/notarized release; see README for FLECHA_SIGN_IDENTITY etc.
```

Requirements: Node 22.5+ (the host uses `node:sqlite`). Building Chromium needs depot_tools and a checkout on an **APFS** volume; `chromium/scripts/env.sh` is sourced by every script and reads `CHROMIUM_SRC`, `DEPOT_TOOLS`, `FLECHA_DISK`, `FLECHA_VOLUME`, `FLECHA_PROFILE`. Its defaults mount an author-specific sparsebundle, so override them for any other layout. Do not run the Chromium build casually: a first build takes hours.

## Two kinds of change

- **Shell/host changes** (`chromium/shell/`, `chromium/shared/`, `chromium/native-host/`): no Chromium build. Rebuild the shell and relaunch `run.sh` (it loads the shell from `shell/dist` and wipes the profile's `Service Worker` cache, since Chromium otherwise keeps running a component extension's cached background script while its version is unchanged).
- **Native changes** (window frame, Peek, extension APIs): numbered unified diffs in `chromium/patches/` applied to the Chromium checkout by `apply.sh`. `apply.sh` first reverses every patch (last first) and resets the branding dir, then reapplies all, so it is idempotent and doubles as the check that the set still applies. Packaging patches are numbered from 0050. Patch workflow and conventions (`// Flecha:` comments inside Chromium files, new code in new files) are in `CONTRIBUTING.md`.

Commit style is conventional (`feat|fix|docs|refactor|chore(chromium|shell|native-host): ...`), small and one idea each. UI changes should be checked in light and dark.

## Architecture

Three runtime pieces, wired as in the README diagram:

1. **Patched Chromium** hides the tab strip/toolbar, draws Flecha's window frame, and hosts a shell page (the "frame page") around the web contents. Patches also add the private extension API `chrome.flechaPrivate`, whose typings are `chromium/shell/flechaPrivate.d.ts` (shell only). When you need something the standard extension APIs lack, it is a patch plus an entry in that `.d.ts`.
2. **The shell** (`chromium/shell/`) is an MV3 component extension (cannot be removed). `manifest.json` has a fixed `key`, which fixes the extension id; the native host allowlists that id (`SHELL_ORIGIN` in `native-host/host.ts`), so don't change the key casually.
   - `background.ts` is the service worker. It owns the `Store` and maps Flecha tab ids to Chromium tab ids (`live`). **The Store is the source of truth**: a Flecha tab only gets a Chromium tab when opened, and Chromium tabs opened by pages become Flecha tabs. The worker sleeps after ~30s idle, so state persists to `chrome.storage` and `live` is rehydrated.
   - `shared/store.ts` (`Store`, with `StatePersistence`) and `shared/types.d.ts` (`BrowserState`, `FlechaApi`, `UiState`…) hold the sidebar model, spaces, pinned/today/favourites, archive. `lib/tabManager.ts` does tab operations against a small browser interface.
   - **Messaging**: pages connect a port named `flecha` to the background (`hub.ts` background side, `client.ts` page side; message shapes in `protocol.ts`): `cmd` (fire-and-forget), `invoke` (replied), `event` (broadcast to all pages). Feature modules register handlers with `handle({...})`; registering a name twice throws. `flechaApi.ts` implements the old Electron-preload `window.flecha` API on top of this port, so `ui/app.ts` is written against `window.flecha`.
   - **Surfaces**: `build.mjs` generates `window.html` (frame page), `sidebar.html` (stock-Chromium side panel), `newtab.html` from `ui/index.html` with a `data-surface` attribute, plus `flechinha.html`, `settings.html`, `boosts.html`. Entry points are listed in `build.mjs` and `build-features.mjs`; a new page or content script must be added there.
   - `features.ts` wires `features/*` (ad blocking, boosts, console errors, local servers, responsive view) to the Store. Feature modules add Chromium listeners at import time, which is deliberate so the event that woke the worker isn't lost; `background.ts` imports `features` and `native` early for the same reason.
   - Ad blocking: `build-adblock.mjs` downloads EasyList/EasyPrivacy (cached in `shell/.cache`, `--refresh` to redownload) and converts them to declarativeNetRequest rulesets plus a cosmetic stylesheet in `dist/rules`. Offline with no cache yields empty rulesets and the shell still loads.
   - Incognito windows (`incognito.ts`) use session storage under their own keys, one in-memory Space.
3. **The native host** (`chromium/native-host/`) is a Node process Chromium starts via native messaging (`HOST_NAME` in `native-host/protocol.ts`). It does what an extension can't: read other browsers' and Arc's data (`browserImport.ts`, `arcImport.ts`) and serve an MCP server on 127.0.0.1 (`agentServer.ts`) for coding agents. Tool names/schemas live in `shared/agentTools.ts` (zod); the host serves them and the shell side (`shell/nativeHost.ts`) executes them on real tabs with `chrome.tabs`/`chrome.scripting`/`chrome.debugger`. Messages are JSON with length prefix; Chromium caps host→shell messages at 1 MB, so large payloads are sent as `chunk`s. Host `stdout` carries only protocol messages: log to stderr. After changing the host, rerun `install-native-host.sh` (it copies the host out of `~/Documents`-style protected paths to `~/Library/Application Support/Flecha Browser/native-host`).

`chromium/shared/` is compiled by both tsconfigs (shell targets DOM + `chrome` types, host targets Node), so keep it free of environment-specific APIs. The dev profile folder name comes from patch 0001 (`Flecha Browser`).
