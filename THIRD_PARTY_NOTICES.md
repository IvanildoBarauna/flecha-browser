# Third-party notices

Flecha's own code is released under the [MIT license](LICENSE). Flecha is built on, and ships with, the software below, which keeps its own licenses. This file lists what the repository and the release dmg contain and where each license comes from.

Flecha is not affiliated with or endorsed by Google, Arc or The Browser Company. No Arc code, assets or text are used.

## Chromium

Flecha's browser is Chromium (version 158 at the time of writing) with the patches in `chromium/patches/` applied. Chromium is copyright The Chromium Authors and is released under a BSD 3-Clause license; it bundles many third-party components, each under its own license.

- Chromium's license: <https://chromium.googlesource.com/chromium/src/+/main/LICENSE>
- Chromium's list of bundled components and their licenses is in the browser's credits page (`chrome://credits`), in builds that generate it. Check that the release build does, and if it doesn't, ship the list another way.
- Files that Flecha's patches add inside Chromium's tree (for example under `chrome/browser/flecha/`) carry Chromium's BSD-style header, so they are under that license and not the MIT license of the rest of this repository.
- The release build leaves out proprietary codecs (H.264, AAC), which need patent licenses. The dev build enables them for testing only and must not be redistributed.

## Node.js

The release app ships an arm64 Node.js binary as `Contents/Helpers/flecha-node`, which runs the native messaging host. Node.js is released under the MIT license, together with licenses of the components it bundles. `package-release.sh` copies Node's `LICENSE` next to the host, in `Contents/Resources/native-host/NODE-LICENSE`.

## EasyList and EasyPrivacy

Flecha's ad and tracker blocking is generated from the EasyList and EasyPrivacy filter lists (<https://easylist.to>), which are copyright The EasyList authors and dual-licensed under [Creative Commons Attribution-ShareAlike 3.0 Unported](https://creativecommons.org/licenses/by-sa/3.0/) and the GNU General Public License v3 or later.

The lists are not stored in this repository. `chromium/shell/build-adblock.mjs` downloads them at build time and converts them to Chrome `declarativeNetRequest` rulesets and a hiding stylesheet, which ship inside the shell extension (`rules/` and `cosmetic.css`). Those converted files are adaptations of the lists and remain under the lists' licenses, not the MIT license. The converter is Flecha's own code and does not include the lists.

## JetBrains Mono

The shell's monospaced font is JetBrains Mono (`@fontsource-variable/jetbrains-mono`), copyright The JetBrains Mono Project Authors, under the [SIL Open Font License 1.1](https://openfontlicense.org). The font file is bundled unmodified in the shell. Its license text is in `node_modules/@fontsource-variable/jetbrains-mono/LICENSE` after `npm ci`.

## npm packages in the native host

`chromium/native-host/build.mjs` bundles the native host and its dependencies into one file, `flecha-host.cjs`. The runtime dependencies listed in `package.json` are:

| Package | License |
| --- | --- |
| `@modelcontextprotocol/sdk` | MIT |
| `zod` | MIT |

They bring transitive dependencies. In `package-lock.json`, every non-development package is under MIT, ISC, BSD-2-Clause or BSD-3-Clause, except the font above (OFL-1.1). Run `npm ls --omit=dev --all` for the full tree; each package's license and copyright notice is in its folder under `node_modules/` after `npm ci`.

Build tools (`esbuild`, `typescript`, `sucrase`, `@types/*`) are used to build Flecha and are not part of what ships.

## Keeping this file current

When you add a dependency, a bundled asset or a list, add it here, with its license and where it ships. The release dmg should carry the full text of each license listed above; the packaging script currently adds only Node's.
