Mullion Terminal remembers commands you run, locally, and surfaces them in two places: a quick-commands bar inside every terminal, and a full History sidebar.

![The command history sidebar with search and pinning](https://raw.githubusercontent.com/anabiiil/mullion-terminal/main/docs/screenshots/history.png)

## The History sidebar

The History icon in the titlebar opens a sidebar listing every saved command.

- **Search** filters the list as you type.
- **Most used** and **Recent** tabs switch the sort order.
- **Pin** a command (the star icon) to keep it at the top of both the sidebar and the quick-commands bar.
- **Clicking a command** fills the prompt in the active tab without running it — you still press Enter yourself.
- Each entry shows its use count and the date it was last used.
- **Delete** a single command with the trash icon next to its pin star — shown when you hover the row, or always once the row has keyboard focus. Delete or Backspace also works while a command's button is focused. There's no confirmation dialog; instead a brief "Removed · Undo" toast appears for a few seconds, and clicking **Undo** restores the command with its original count, last-used time, directory and pinned state.

## The quick-commands bar

A slim row along the bottom edge of every terminal shows a **"Most used"** label followed by your most-used and pinned commands, so they're reachable without opening the sidebar. Before you've run anything worth surfacing, it just shows a hint ("Commands you run will show up here") rather than any placeholder commands or label. Clicking a command fills the prompt, the same as in the sidebar. Right-clicking a command opens a small menu with **Pin/Unpin** and **Remove from history**, so you can manage a command without opening the sidebar at all.

## What's remembered

Up to 1,000 commands are kept, each with its text, use count, last-used time, the directory it was run in, and its pinned state. Folder changes made by clicking in the [directory tree](Directory-Tree), and files the tree opens with `nano` on a double-click, are **not** recorded as history — only commands you actually typed and ran — and any such internal navigation commands left over from earlier versions are purged automatically on startup.

A command that fails the first time you run it isn't "learned": a typo like `git psuh` or `brew upgrde`, or one the shell reports as "command not found" or "not executable", never creates a new entry. Once a command has succeeded at least once, though, a later failed run still updates its use count and last-used time, rather than dropping it from the list. Stopping a long-running command on purpose — `Ctrl+C`, or closing its process — still counts as learned, the same as a normal, successful exit.

## What's hidden

Basic, routine commands are left out of the History sidebar and the quick-commands bar, so the lists stay focused on commands worth re-running — regardless of their arguments, so `rm -rf build` is hidden just like a bare `rm`. This covers navigation (`cd`, `pushd`, `popd`, …), listing (`ls`, `dir`, …), file management (`rm`, `cp`, `mv`, `mkdir`, `touch`, …), basic editors (`nano`, `vim`, `pico`, …), system info (`whoami`, `date`, `arch`, `uname`, …), and their PowerShell equivalents (`Set-Location`, `Get-ChildItem`, `Remove-Item`, …) — plus the occasional garbled, non-ASCII typo the shell couldn't run. Most of these are still kept for ranking suggestions while typing (see [Suggestions and Auto-complete](Suggestions-and-Auto-complete)) — typing `rm ` still offers files you've deleted before — except `cd`, `pushd`, `popd` and their PowerShell equivalents, which are never offered as a *learned* suggestion, even though they're still kept in history and hidden the same way. Folder-name completion right after typing `cd ` keeps working — it comes from the live directory listing, not a past command.

## Clearing history

**Settings → Clear history** removes every saved command (with a confirmation step). See [Settings](Settings). To remove just one command instead, use the sidebar's or quick-commands bar's delete action described above.

Learning stays on this device: there's no cloud sync and no import from your shell's own history file. Deleting a command here only removes it from Mullion's own learned history and suggestions — it never touches your shell's native history file (e.g. `~/.zsh_history`), so pressing the Up arrow in the shell still recalls your shell's own history as usual.

---

← Previous: [Editing Files](Editing-Files) · Next: [Keyboard Shortcuts](Keyboard-Shortcuts) →
