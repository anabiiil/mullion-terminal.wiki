All notable changes to Mullion Terminal. Versions follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 0.1.4 — 2026-10-02

- **Fixed:** `Cmd/Ctrl+V` paste now works reliably in the terminal.
- **Added:** Windows and Linux release builds, produced by GitHub Actions alongside the existing macOS build.

## 0.1.3 — 2026-10-02

- **Added:** File-name suggestions for `cd`, `rm` and other filesystem commands even before any command history exists.
- **Added:** Ctrl-based keyboard shortcuts now work consistently on every platform, including macOS, alongside the Cmd equivalents.
- **Changed:** The editor/IDE launcher is icon-only and appears only when the current folder looks like a code project.
- **Changed:** Command suggestions render inside the terminal's own bottom edge instead of as a separate overlay.

## 0.1.2 — 2026-10-01

- **Added:** Tabs with a `+` button, opening new independent terminal sessions at Home.
- **Added:** A compact path chip in the titlebar in place of a full path display.
- **Changed:** The terminal fills the entire window beneath a compact titlebar.
- **Changed:** Navigating the directory tree changes the shell's working directory in place, without reloading the terminal session.

## 0.1.1 — 2026-10-01

- **Added:** Inline ghost-text suggestions when auto-complete is off.
- **Added:** Automatic detection of installed editors and IDEs for the current folder.
- **Changed:** The directory sidebar is closed by default.
- **Changed:** Tree selection now follows a typed `cd` in the shell.
- **Fixed:** The suggestion popup's on-screen position.

## 0.1.0 — 2026-10-01

- Initial release: a standalone Electron terminal with Mullion's look, built on React, xterm.js and node-pty.
- Tabbed real shell sessions (zsh/bash on macOS and Linux, PowerShell on Windows).
- A directory tree sidebar, local command-history learning, and light/dark themes.

Also on [GitHub](https://github.com/anabiiil/mullion-terminal/blob/main/CHANGELOG.md), with downloads on the [Releases](https://github.com/anabiiil/mullion-terminal/releases) page.

---

← Previous: [Releasing](Releasing)
