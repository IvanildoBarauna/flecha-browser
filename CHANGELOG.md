# Changelog

All notable changes to Flecha are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/); while Flecha is below 1.0, any release may change behaviour.

Each release also carries a Chromium version (the fork it was built on), shown after the Flecha version.

## [Unreleased]

### Added

- Chromium-based build (Chromium 158): the vertical sidebar with favourites, pinned tabs, folders and Today tabs; Spaces with their own colour and emoji, and optional separate cookies and logins; the command bar; Peek, split view and Flechinha windows; Boosts; incognito windows with the Flecha frame; Chrome extensions from the Chrome Web Store.
- Developer features: console error badge, responsive view, local dev servers in the sidebar, environments, and the coding-agent (MCP) server.
- Ad and tracker blocking from EasyList and EasyPrivacy.
- Import of bookmarks and history from other browsers, and of Arc's sidebar, through the native host.
- Signed and notarized Apple Silicon dmg with an installer window.
- Repository documents: security policy, third-party notices, code of conduct, issue and pull request templates, CI, and a guide to upgrading Chromium.

### Changed

- Flecha moved from an Electron app to a Chromium fork. The Electron version is only in the git history.

### Not yet there

- Intel (x86_64) builds, auto-update with Sparkle, a resizable split divider, choosing the downloads folder and the welcome tour.

<!--
When cutting a release, rename [Unreleased] to the version and date, for example:

## [0.2.0] - 2026-11-01 (Chromium 159)

then start a new empty [Unreleased] above it, and copy the section into the release notes.
-->
