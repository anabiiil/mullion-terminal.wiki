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

## A folder change from the sidebar doesn't seem to happen

Folder navigation from the [directory tree](Directory-Tree) waits while a command is running in that tab. Let the command finish (or interrupt it with `Ctrl+C`) and try again.

## Where are my settings and history stored?

In `preferences.json`, under Electron's `userData` directory for the app on your platform. See [Settings](Settings) for clearing history from inside the app.

---

← Previous: [Settings](Settings) · Next: [Changelog](Changelog) →
