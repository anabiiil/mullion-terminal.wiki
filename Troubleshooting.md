The rest of this page covers the questions people run into most.

## macOS says the app is damaged, or won't open

Mullion Terminal isn't notarized, so Gatekeeper blocks the first launch. Either:

- Right-click (or Control-click) **Mullion Terminal** in Applications, choose **Open**, and confirm, or
- Clear the quarantine flag from a terminal:
  ```bash
  xattr -dr com.apple.quarantine "/Applications/Mullion Terminal.app"
  ```

## Windows SmartScreen blocks the installer

The installer isn't signed. Click **More info**, then **Run anyway**. This is a one-time warning for the installer itself.

## The Linux AppImage won't run

Make sure it's executable:

```bash
chmod +x Mullion-Terminal-*-linux-x86_64.AppImage
```

Some distributions also need `libfuse2` installed to run AppImages at all.

## Editor icons aren't showing up

They only appear when the current folder looks like a coding project — Mullion Terminal scans for manifests like `package.json` or `composer.json`, and recognizable source files, up to two levels deep. Ordinary folders, including your home directory, never show them, and a plain parent folder doesn't inherit editors from an unrelated project nested inside it. See [Editors and IDEs](Editors-and-IDEs).

If you just installed a new editor, click the **refresh** icon next to the editor buttons — discovery results are cached briefly for performance.

## Suggestions aren't appearing

Check **Suggestions while typing** is on in [Settings](Settings). Suggestions only appear once the shell prompt is idle and ready — they pause while a command is running.

## Paste isn't working

`Cmd/Ctrl+V` (and `Ctrl+Shift+V`) paste from the system clipboard into the active terminal. If a paste doesn't seem to register, make sure the terminal pane has focus — clicking inside it first is usually enough.

## Which shells are supported?

zsh or bash on macOS and Linux, and PowerShell 7 (falling back to Windows PowerShell) on Windows. Shell integration — the compact prompt and directory tracking — is loaded through temporary configuration files for each session; Mullion Terminal doesn't modify your shell profiles. Fish and `cmd.exe` aren't supported by the current prompt integration.

## Homebrew, sudo or my PATH behave differently than in my usual terminal

They shouldn't: every tab starts your shell the way the system terminal does, even when the app was opened from Finder or the Dock (which hands apps only a minimal environment).

- **zsh (macOS default)** runs as a login, interactive shell: `/etc/zshenv`, your `.zshenv`, `/etc/zprofile` (where `path_helper` adds `/etc/paths` and `/etc/paths.d`, including Homebrew's entry), your `.zprofile` (e.g. `eval "$(/opt/homebrew/bin/brew shellenv)"`), `.zshrc` and `.zlogin` — the same order as Terminal.app. `ZDOTDIR` is honored.
- **bash on macOS** reads `/etc/profile` (with `path_helper`) and then the first of `~/.bash_profile`, `~/.bash_login` or `~/.profile`, like `bash -l`. On Linux, bash reads `/etc/bash.bashrc` and `~/.bashrc`, like most Linux terminals.
- **Locale:** if `LANG`, `LC_ALL` and `LC_CTYPE` are all unset, `LANG` is set to a UTF-8 locale for your macOS region (for example `fr_FR.UTF-8`), falling back to `en_US.UTF-8`, or `C.UTF-8` on Linux. An existing setting is never changed.
- **Variables:** your session's variables (`HOME`, `USER`, `SHELL`, `TMPDIR`, `SSH_AUTH_SOCK`, …) are passed through. Variables that only describe the app process — `ELECTRON_*`, `XPC_SERVICE_NAME`, `MallocNanoZone`, and a parent terminal's `TERM_PROGRAM_VERSION`, `TERM_SESSION_ID`, `WT_SESSION` or `SHLVL` — are removed. Tabs set `TERM=xterm-256color`, `COLORTERM=truecolor`, `TERM_PROGRAM=Mullion-Terminal` and `TERM_PROGRAM_VERSION` to the app's version.
- **sudo and passwords:** each tab is a real terminal device (`tty` prints `/dev/ttys…` on macOS), so `sudo`, `ssh` and `gpg` prompt normally. Suggestions are only offered at the shell prompt, so nothing typed at a password prompt is shown, suggested or saved to history.
- **Windows:** PowerShell loads your profiles (`-NoProfile` is never used) and inherits the PATH and variables the app was started with, so `winget`, `scoop`, `choco` and `git` resolve as in Windows Terminal. If you install something that changes PATH, restart the app so new tabs see it.

To compare with your usual terminal, run `env | sort` in both.

## A folder change from the sidebar doesn't seem to happen

Folder navigation from the [directory tree](Directory-Tree) waits while a command is running in that tab. Let the command finish (or interrupt it with `Ctrl+C`) and try again.

## Where are my settings and history stored?

In `preferences.json`, under Electron's `userData` directory for the app on your platform. See [Settings](Settings) for clearing history from inside the app.

---

← Previous: [Appearance](Appearance) · Next: [Changelog](Changelog) →
