Install Mullion Terminal, open it, and run your first commands. This takes about two minutes.

## What Mullion Terminal is

Mullion Terminal is a standalone desktop terminal for **macOS**, **Windows** and **Linux**, built with Electron, React, xterm.js and node-pty. Each tab runs a real interactive shell — zsh or bash on macOS/Linux, PowerShell on Windows — styled after [Mullion](https://github.com/anabiiil/mullion)'s midnight-and-coral look.

## 1. Install

Download the build for your platform from **[Releases](https://github.com/anabiiil/mullion-terminal/releases/latest)**:

- **macOS:** `Mullion-Terminal-<version>-mac-arm64.dmg`
- **Windows:** `Mullion-Terminal-<version>-win-x64.exe`
- **Linux:** the `.AppImage` or the `.deb`

The app isn't code-signed, so the first launch needs one extra step on macOS and Windows — see [Installation](Installation) for exactly what to click.

## 2. Open the app

- **macOS:** open **Mullion Terminal** from Applications, Launchpad or Spotlight.
- **Windows:** open it from the Start menu.
- **Linux:** run the AppImage, or launch it from your application menu after installing the `.deb`.

The app opens with one tab already running at your home directory.

![Mullion Terminal with the directory sidebar open and a shell session running](https://raw.githubusercontent.com/anabiiil/mullion-terminal/main/docs/screenshots/hero.png)

## 3. Open a few tabs

- `Cmd+T` (macOS) / `Ctrl+Shift+T` (Windows/Linux) opens a new, independent tab at Home.
- The `+` button in the tab bar does the same.
- `Cmd+W` (macOS) / `Ctrl+Shift+W` (Windows/Linux) closes the active tab.

Each tab keeps its own shell session, working directory and scrollback.

## 4. Browse and run commands

- `Cmd+B` (macOS) / `Ctrl+Shift+B` (Windows/Linux), or the Files icon in the titlebar, opens the directory sidebar. Click a folder to expand it, or double-click to change into it without restarting the shell — see [Directory Tree](Directory-Tree).
- Start typing a command to see suggestions drawn from your history and the filesystem — see [Suggestions and Auto-complete](Suggestions-and-Auto-complete).
- Open a coding folder and editor icons appear in the titlebar — see [Editors and IDEs](Editors-and-IDEs).
- Open a file with `nano` or `pico` and a mouse-aware editing experience appears automatically — see [Editing Files](Editing-Files).

## Where things live

| | All platforms |
|---|---|
| Settings & command history | `preferences.json`, under Electron's `userData` directory for the app |

> **Tip:** Learning stays on this device. There's no cloud sync, and **Settings → Clear history** removes the app's saved commands at any time.

---

Next: [Installation](Installation) →
