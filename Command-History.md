Mullion Terminal remembers commands you run, locally, and surfaces them in two places: a quick-commands bar inside every terminal, and a full History sidebar.

![The command history sidebar with search and pinning](https://raw.githubusercontent.com/anabiiil/mullion-terminal/main/docs/screenshots/history.png)

## The History sidebar

The History icon in the titlebar opens a sidebar listing every saved command.

- **Search** filters the list as you type.
- **Most used** and **Recent** tabs switch the sort order.
- **Pin** a command (the star icon) to keep it at the top of both the sidebar and the quick-commands bar.
- **Clicking a command** fills the prompt in the active tab without running it — you still press Enter yourself.
- Each entry shows its use count and the date it was last used.

## The quick-commands bar

A slim row along the bottom edge of every terminal shows your most-used and pinned commands, so they're reachable without opening the sidebar. Before you've built any history, it starts with a few basic commands (`ls`, `pwd`, `cd ..`, `clear`). Clicking a command fills the prompt, the same as in the sidebar.

## What's remembered

Up to 1,000 commands are kept, each with its text, use count, last-used time, the directory it was run in, and its pinned state. Folder changes made by clicking in the [directory tree](Directory-Tree) are **not** recorded as history — only commands you actually typed and ran.

## Clearing history

**Settings → Clear history** removes every saved command (with a confirmation step). See [Settings](Settings).

Learning stays on this device: there's no cloud sync and no import from your shell's own history file.

---

← Previous: [Editors and IDEs](Editors-and-IDEs) · Next: [Keyboard Shortcuts](Keyboard-Shortcuts) →
