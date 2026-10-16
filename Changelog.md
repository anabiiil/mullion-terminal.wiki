All notable changes to Mullion Terminal. Versions follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 0.1.8 — 2026-10-16

- **Added:** Settings › **Appearance** — presets (Mullion Dark/Light, Dracula, One Dark, Solarized Light), every interface, terminal and prompt color (path, git branch, ahead/behind, `❯`, flag highlight), terminal and interface fonts, size and line height, a live preview, per-section resets and a one-click **Restore default appearance** with Undo. Open shells pick up prompt colors at their next prompt. See [Appearance](Appearance).
- **Changed:** Settings has **General** and **Appearance** tabs; the terminal font size moved to Appearance (now 10–24px).
- **Added:** Multiple windows — **New window** in the titlebar, `Cmd+N` (macOS) / `Ctrl+Shift+N` (Windows/Linux), or plain `Ctrl+N` anywhere except inside nano/vim/less. Each window has its own tabs and shells; history and settings are shared. See [Tabs and Path](Tabs-and-Path#windows).
- **Added:** Open in Mullion Terminal can now open a **new tab** or a **new window**: two Finder Quick Actions on macOS (**New Mullion Terminal Tab Here** / **New Mullion Terminal Window Here**, replacing **Open in Mullion Terminal**), two Explorer entries on Windows, `--open-mode=window` on the command line, and a setting for plain Open With and Dock drops. See [Open with Mullion Terminal](Open-With).
- **Changed:** **Open folder** now opens the chosen folder in a new tab instead of moving the current tab there.
- **Added:** The shell prompt (zsh, bash and PowerShell) now shows the git branch right after the path — `git:(main → origin/main ↑1 ↓2)`, with the upstream and ahead/behind counts only when they apply, and the commit SHA when `HEAD` is detached. Click the branch name to filter and switch branches — it runs `git switch` in the real shell, so you see git's own output, never recorded as a learned command. Opt out with `MULLION_GIT_PROMPT=0`. The tab bar's own status strip now holds only a changed-files chip (`3 • +12 -4`), shown only while the working tree has changes. See [Tabs and Path](Tabs-and-Path#git-status).
- **Fixed:** Typing a bare folder name after `cd` (no slash, like `Projec`) and pressing Tab no longer jumps to an unrelated previously-visited folder's full absolute path when the current folder already has a real, same-named subfolder — it completes to that subfolder's relative name instead, same as without any visited-folder history. With auto-complete off, Tab now only ever accepts a suggestion whose inline ghost text is actually showing, and always inserts exactly what that ghost displayed.

## 0.1.7 — 2026-10-02

- **Fixed:** Windows: double-clicking a folder in the directory tree failed with "Folder navigation requires the shell line editor" on Windows PowerShell 5.1, and accepting a suggestion or a quick command left the old input in place with a stray letter from the keyboard layout (e.g. `ع` on an Arabic layout). PSReadLine 2.0, which ships with Windows, lacks the editing function the app bound to `Ctrl+U`, and that one failure skipped every other binding.
- **Fixed:** Windows: switching input language while a tab is open (e.g. Arabic ⇄ English) no longer breaks folder navigation ("The shell did not accept the folder change") or line replacement (which typed letters like `ءل` / `ثع`). The app now uses function-key chords for its own shell commands in PowerShell, which match under any keyboard layout, and `Ctrl+X` stays PSReadLine's Cut.
- **Fixed:** Windows: after a folder change, the prompt's `❯` is no longer drawn as `?`. After the terminal is resized (for example, by opening the sidebar), a folder change no longer overwrites the last line of output or leaves the old prompt behind.
- **Fixed:** Windows: PowerShell now reports each command's result, so a mistyped command ("is not recognized") or one that never succeeded is no longer learned into history, matching macOS and Linux.
- **Fixed:** Windows: with PowerShell 7, suggestions while typing never appeared, because PSReadLine's own gray prediction sat after the cursor. Those predictions are now turned off in the app's tabs.
- **Fixed:** Windows: the directory tree and path suggestions no longer list items File Explorer hides (`NTUSER.DAT`, `ntuser.ini`, and junctions like `Application Data` or `Cookies` that deny access); **Show hidden files** still includes them.
- **Fixed:** Windows: the window can be dragged from the whole empty title bar instead of only the app name.
- **Fixed:** Windows: `npm install` no longer requires Python and the Visual Studio C++ tools (node-pty's prebuilt Windows binaries are used as they are), and no longer fails when the project path contains a space and `node` is a `.cmd` wrapper from a Node version manager. `npm run dist:win` doesn't rebuild native modules either. See [Building from Source](Building-from-Source).
- **Fixed:** Settings lists Windows shortcuts without macOS `⌘` symbols.

## 0.1.6 — 2026-10-02

- **Changed:** A command that fails on its own terms the first time it's run (a typo like `git psuh` or `brew upgrde`, exiting non-zero) is no longer learned as a brand-new history entry — only a command that has succeeded at least once can have a later failed run bump its use count. "Command not found" and "not executable" are still never learned, and stopping a long-running command on purpose (`Ctrl+C`) still counts as learned, same as a normal exit. See [Command History](Command-History#whats-remembered).
- **Fixed:** The exit status a shell reports after each command is now captured by a dedicated hook kept at the very front of zsh's `precmd` chain (and the front of bash's `PROMPT_COMMAND`), so a prompt theme's own hooks can no longer leave Mullion reading the wrong status.
- **Changed:** A bare `sudo` or `exec` and the `yes` command are now treated as basic/routine, like `true`/`false`, and stay out of the History sidebar and quick-commands bar.
- **Changed:** The quick-commands bar now shows a small "Most used" label in front of your learned commands, once there are any. See [Command History](Command-History#the-quick-commands-bar).

- **Fixed:** The macOS download no longer opens with "Mullion Terminal is damaged" — the whole app bundle is now properly signed, so macOS shows its usual first-launch prompt instead. See [Installation](Installation).
- **Fixed:** The History sidebar's command count only counts the commands it lists.

## 0.1.5 — 2026-10-02

- **Added:** Markdown preview — double-clicking a `.md`, `.markdown` or `.mdx` file in the directory tree shows it rendered over the terminal, with **Edit** (opens `nano`, or the default application on Windows), **Open externally** and Close (`Esc`). Web and `mailto:` links open in your browser or mail app, links to other Markdown files open in the same preview, and embedded scripts and unsafe markup are stripped. See [Directory Tree](Directory-Tree#markdown-preview).
- **Changed:** App shortcuts for a new tab, closing a tab, and toggling the Files sidebar are now `Cmd+T` / `Cmd+W` / `Cmd+B` on macOS and `Ctrl+Shift+T` / `Ctrl+Shift+W` / `Ctrl+Shift+B` on Windows and Linux, so plain `Ctrl+T` / `Ctrl+W` / `Ctrl+B` reach the shell and full-screen editors instead. Settings keeps `Cmd+,` / `Ctrl+,` on every platform.
- **Changed:** Copy and paste are more precise — `Cmd+C` / `Ctrl+C` copies only when there's a selection (including inside nano/vim) and otherwise keeps its shell interrupt behavior; `Ctrl+Shift+C` / `Ctrl+Shift+V` always copy/paste; `Ctrl+V` pastes at the shell prompt but passes through to full-screen programs like nano and vim. `Cmd+S` / `Ctrl+S` now saves while nano/pico is in the foreground.
- **Added:** Mouse support for `nano`/`pico` — click to place the cursor, scroll with the mouse wheel to move around a long file — plus a floating Save / Save & Exit / Exit bar while they're running. See [Editing Files](Editing-Files). Opt out with `MULLION_EDITOR_MOUSE=0`.
- **Added:** A floating editor bar for `vim`/`vi`/`nvim` with **Save & Close** (`:wq`) and **Close** (`:qa!`), including when git opens one of them for a commit, rebase or merge message — no more typing `:qa!` by hand to get past `git pull`'s rebase editor. `Cmd+S` / `Ctrl+S` saves (`:w`) too. See [Editing Files](Editing-Files#closing-vim-including-gits-commitrebasemerge-editor).
- **Added:** "Open with Mullion Terminal" from the right-click menu on macOS, Windows and Linux, and from dropping a file or folder on the app — a folder opens a new tab there, a file opens a new tab in its parent folder with the file opened the same way the Directory Tree's double-click does. Also works from the command line (`mullion-terminal <path>`). The app never becomes the default handler for anything. On macOS this includes an **Open in Mullion Terminal** Quick Action in Finder's right-click menu (and the Services menu) that works for any file or folder whatever its type, installed for the current user and toggleable in [Settings](Settings#finder); **Open With** is offered for folders and for specific text and source file types, instead of claiming every file (which made Finder leave the app out of **Open With** entirely). See [Open with Mullion Terminal](Open-With).
- **Added:** Delete a single command from the History sidebar (a trash icon next to its pin star, or Delete/Backspace on a focused command) or from the quick-commands bar (right-click for a Pin/Unpin and Remove from history menu). A "Removed · Undo" toast brings a deleted command back for a few seconds. This only affects Mullion's own learned history and suggestions, never your shell's own history file. See [Command History](Command-History).
- **Changed:** Internal navigation commands from clicking the folder tree, and files the tree opens with `nano` on a double-click, are never saved to history, and any already saved are purged on startup. A command the shell reports as "command not found" is never learned either. Basic, routine commands — navigation, listing, file management, basic editors, system info and their PowerShell equivalents — no longer appear in the History sidebar or quick-commands bar regardless of their arguments, though most still inform suggestions while typing; `cd`/`pushd`/`popd` and their PowerShell equivalents are never offered as a *learned* suggestion (folder-name completion after typing `cd ` is unaffected). See [Command History](Command-History#whats-hidden). Suggestion labels now read "Used 3× here", "Command", "Folder" and "File".
- **Changed:** A single click in the directory tree now only expands or collapses a folder, or selects a file — it never changes directory. Double-clicking a folder changes into it (and makes sure it's expanded); double-clicking a file opens it with `nano` in the active shell on macOS/Linux, or with the system's default application on Windows. See [Directory Tree](Directory-Tree).
- **Fixed:** Pasting with `Cmd+V` / `Ctrl+V` no longer fails with a "slice is not a function" error.
- **Fixed:** Shells start with the same environment as the system terminal when the app is opened from Finder or the Dock — a UTF-8 `LANG` for your region (bash previously got the bare C locale), no leaked app-internal variables (`ELECTRON_*`, `XPC_SERVICE_NAME`, `MallocNanoZone`), and `TERM_PROGRAM_VERSION` set to the app's version. Homebrew, `sudo` and login-shell PATH setup work as in Terminal.app. See [Troubleshooting](Troubleshooting#homebrew-sudo-or-my-path-behave-differently-than-in-my-usual-terminal).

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
