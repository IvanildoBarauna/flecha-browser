# Security policy

Flecha is a browser, and part of it lets coding agents drive your tabs, so security reports matter here. Thank you for taking the time.

## Reporting a vulnerability

**Don't open a public issue.** Use GitHub's private reporting instead: [report a vulnerability](https://github.com/lucianodiisouza/flecha-browser/security/advisories/new), or on the repository page go to **Security**, then **Report a vulnerability**. Only the maintainers see it.

Please include:

- what you found and what an attacker gains from it;
- the steps to reproduce it, or a proof of concept;
- the Flecha version (the dmg name, or the commit if you built it) and your macOS version;
- whether it needs the coding-agent (MCP) server turned on, the native host installed, or a particular extension.

You can expect an acknowledgement within about a week and a fix or a plan in a reasonable time after that; Flecha is maintained by a small team, so these are goals, not guarantees. Reporters who want credit get it in the release notes once a fix ships. Please give us time to fix the problem before you publish it.

## Supported versions

Flecha is early software and is pre-1.0. Only the latest release (and `main`) gets security fixes. Builds are Apple Silicon only.

## What is in scope

Flecha's own code and patches:

- **The coding-agent (MCP) server** (`chromium/native-host/agentServer.ts`). It is off until you turn it on in Settings, listens on 127.0.0.1 only and requires a token. Its tools can list tabs, read pages and console logs, take screenshots, click, type and run JavaScript. That is full control of the browser, including signed-in sessions, so anyone who holds the token can do what you can. Ways around the token, the loopback binding or the opt-in are in scope.
- **The native messaging host** (`chromium/native-host/`). Chromium starts it, and it should answer only Flecha's own shell extension (the extension id is pinned by the key in `chromium/shell/manifest.json`). Another extension or web page talking to it is in scope, as are file reads outside what importing needs (other browsers' bookmarks and history, Arc's sidebar).
- **The shell extension** (`chromium/shell/`). It is a component extension with broad permissions (`<all_urls>`, `debugger`, `nativeMessaging`, `scripting`, `userScripts` and more), so a web page reaching its privileges, or its private API `chrome.flechaPrivate`, is in scope.
- **The Chromium patches** (`chromium/patches/`): anything they weaken in Chromium's own protections, such as the sandbox, site isolation, permission prompts or storage partitioning between Spaces.
- **Boosts, the command bar and imports**: injecting code or markup through a page, a URL or imported data.
- **The release packaging** (`chromium/scripts/`): signing, notarization, and what ends up in the dmg.

## What is out of scope

- Vulnerabilities in Chromium itself, in Node or in a Chrome Web Store extension. Report those upstream: [Chromium](https://www.chromium.org/Home/chromium-security/reporting-security-bugs/) and the extension's author. Do tell us if Flecha is behind a Chromium release that fixes a serious bug; a Chromium upgrade guide is in [docs/upgrading-chromium.md](docs/upgrading-chromium.md).
- Attacks that need you to already control the Mac, or to give the MCP token to someone.
- A site you chose to boost, or a script you wrote as a Boost, doing what the script says.
- Reports from automated scanners without a demonstrated impact.

## Staying current

Flecha aims to follow Chromium's stable releases by upgrading the Chromium checkout and re-porting the patches. Until auto-update arrives (it is on the roadmap), you get fixes by installing a newer dmg.
