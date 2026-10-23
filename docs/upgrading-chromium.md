# Upgrading Chromium

Flecha is Chromium plus a set of patches (`chromium/patches/`), branding files and the shell extension. Moving to a newer Chromium means re-applying the patches to the new tree and fixing the ones that no longer apply. Chromium ships a new stable milestone about every four weeks, and each one carries security fixes, so this is routine maintenance, not a one-off.

Flecha currently targets **Chromium 158**. The number appears in `README.md` (three places) and in `chromium/shell/manifest.json` as `minimum_chrome_version`; change all of them together.

This guide describes the process from how the scripts work. It has not been written from a finished upgrade, so correct it the first time you do one.

## How the patches behave

- `chromium/scripts/apply.sh` reverses every patch (last first) with `git apply --reverse`, resets `chrome/app/theme/chromium`, copies the branding files, then applies the patches in filename order with `git apply`. It stops at the first patch that fails, because of `set -e`, and leaves the earlier ones applied.
- Order is by filename, and the numbers have gaps (0007 and 0008 are unused, and so are 0035 to 0049; packaging patches start at 0050). Don't renumber existing patches.
- Patches that only add files (such as most of `chrome/browser/flecha/`) rarely break. The ones that edit existing Chromium files (the frame view, shortcuts, the tab strip) are the ones that conflict.

## Steps

### 1. Take Flecha off the old tree first

The reverse step in `apply.sh` ignores a patch that doesn't reverse cleanly (it hides the error), so if you move the checkout to a new version while the patches are applied, the old patches can no longer be reversed and are left half-applied in the new tree. Undo them while the checkout is still on the old version:

```bash
cd "$CHROMIUM_SRC"          # the checkout's src, as env.sh sets it
for p in $(ls -r /path/to/flecha-browser/chromium/patches/*.patch); do
  git apply --reverse "$p"
done
git checkout -- chrome/app/theme/chromium
git status --short          # should be clean, apart from build output
```

### 2. Move the checkout to the new version

Follow Chromium's own instructions: fetch the tags, check out the stable release tag (for example `159.0.xxxx.yy`), then run `gclient sync -D` so dependencies match. See [Chromium's macOS build instructions](https://chromium.googlesource.com/chromium/src/+/main/docs/mac_build_instructions.md). Pick the tag from the stable channel on <https://chromiumdash.appspot.com/releases>.

### 3. Re-apply, and fix what fails

```bash
chromium/scripts/apply.sh
```

For each patch that fails, in order:

1. `git apply --check <patch>` shows whether it still applies; `git apply --reject <patch>` applies what it can and leaves `.rej` files for the hunks that failed.
2. Port the failed hunks by hand to the new code. Keep the `// Flecha:` comment that says why.
3. Regenerate that patch from the checkout, in the same format as the existing files, and keep it limited to the files it already covered.

Later patches often build on earlier ones (for example, the frame patches), so fix them in order and re-run `apply.sh` after each fix. One way to keep each patch's diff separate is to make a temporary local commit in the checkout after each patch applies, and diff against it. That is a suggestion, not something the scripts require; don't push those commits anywhere.

When it ends with `Flecha applied to ...`, run `apply.sh` once more on its own: it should apply every patch cleanly from a clean state.

### 4. Check what changed around the patches

- GN args: if `chromium/build/dev.gn` or `release.gn` sets an argument Chromium removed or renamed, `gn gen` warns about it. Update both files.
- The private API: if a patch to the extension API changed, keep `chromium/shell/flechaPrivate.d.ts` in step and run `npm run typecheck`.
- Branding: `chromium/branding/BRANDING` and the files copied into `chrome/app/theme/chromium` can gain or lose entries between versions.
- `@types/chrome` in `package.json`: newer Chromium may add extension APIs the shell can use, or change ones it uses.

### 5. Build and test the dev build

```bash
npm ci
chromium/scripts/build.sh
node chromium/shell/build.mjs
chromium/scripts/run.sh
```

Check by hand, since there are no automated tests:

- the window frame, traffic lights, rounded page corners and drag regions, in light and dark;
- sidebar, tabs, pinning, drag and drop, Spaces, and separate cookies per Space;
- the command bar and the shortcuts (including the ones Chromium keeps, such as ⌘T and ⌘W);
- Peek, split view and Flechinha windows;
- incognito windows;
- DevTools, find in page, downloads and Settings;
- a Chrome Web Store extension: install it and open its button;
- Google sign-in on a real Google page;
- with the native host installed: importing from another browser, and the coding-agent (MCP) server;
- ad blocking on a page with ads.

### 6. Update the version, then release

1. Change `158` to the new milestone in `README.md` and `minimum_chrome_version` in `chromium/shell/manifest.json`. Update the Chromium version in `THIRD_PARTY_NOTICES.md` too.
2. Add the new Chromium version under the release in `CHANGELOG.md`.
3. Run the release build (`chromium/scripts/build-release.sh --dmg`, which takes hours and is described in the README) and test the packaged app, not only the dev build.
4. Commit the changed patches in small commits, as `CONTRIBUTING.md` asks, for example `chore(chromium): port the patches to Chromium 159`, with a note on any patch that needed more than a rebase.

## If a patch can't be ported quickly

A fix for a serious Chromium security bug is worth more than a missing nicety. If one patch holds the upgrade up, say so in the release notes and ship the upgrade with that feature turned off, rather than staying on an old Chromium. Open an issue for the feature so it isn't forgotten.
