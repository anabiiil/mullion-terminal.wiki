The Files sidebar shows a directory tree for the active tab, and lets you change folders without restarting the shell.

![The Files sidebar showing a directory tree with the current folder selected](https://raw.githubusercontent.com/anabiiil/mullion-terminal/main/docs/screenshots/sidebar-tree.png)

## Opening and closing

- `Cmd/Ctrl+B`, or the Files icon in the titlebar, toggles the sidebar.
- It's **closed by default** — Mullion Terminal starts as a clean, full-window terminal.

## Navigating

- **Clicking a folder** changes the active tab's shell to that directory, quietly, in the same session — scrollback, shell variables and any pending input are preserved.
- The tree **doesn't "dive into" the folder** you click: it stays where it is, and the folder is simply shown selected in place.
- **The chevron** next to a folder expands or collapses it without navigating there.
- **Typing `cd` in the shell** selects that directory in the tree and expands its ancestors, so the sidebar always reflects where you actually are.
- **Clicking a file** changes into its containing directory.
- **Double-clicking a file** opens it with the system's default application for that file type.
- Folder navigation from the tree waits while a command is running in that tab.

## The root and going up

The top of the sidebar shows the tree's current root folder (labeled **Home** when it is your home directory). The up-arrow button moves the root to its parent folder without changing the active shell's directory, so you can browse upward without navigating away from where you are.

## Hidden files

Turn on **Show hidden files** in [Settings](Settings) to include dotfiles and dot-folders in the tree.

---

← Previous: [Suggestions and Auto-complete](Suggestions-and-Auto-complete) · Next: [Editors and IDEs](Editors-and-IDEs) →
