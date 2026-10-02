The Files sidebar shows a directory tree for the active tab, and lets you change folders without restarting the shell.

![The Files sidebar showing a directory tree with the current folder selected](https://raw.githubusercontent.com/anabiiil/mullion-terminal/main/docs/screenshots/sidebar-tree.png)

## Opening and closing

- `Cmd+B` (macOS) / `Ctrl+Shift+B` (Windows/Linux), or the Files icon in the titlebar, toggles the sidebar.
- It's **closed by default** — Mullion Terminal starts as a clean, full-window terminal.

## Navigating

- **Clicking a folder** (its name or the chevron) just expands or collapses it in place — it never changes directory.
- **Double-clicking a folder** changes the active tab's shell to that directory, quietly, in the same session — scrollback, shell variables and any pending input are preserved — and makes sure the folder is left expanded.
- The tree **doesn't "dive into" the folder** you double-click: it stays where it is, and the folder is simply shown selected in place.
- **Typing `cd` in the shell** selects that directory in the tree and expands its ancestors, so the sidebar always reflects where you actually are.
- **Clicking a file** selects it in the tree (a visible highlight, distinct from the current directory).
- **Double-clicking a file** opens it for editing with `nano` in the active shell on macOS and Linux — using a path relative to the shell's current directory when the file is inside it, or the full path otherwise. On Windows, where PowerShell shells rarely have `nano` installed, it still opens with the system's default application for that file type.
- **Double-clicking a Markdown file** (`.md`, `.markdown` or `.mdx`) opens a [rendered preview](#markdown-preview) instead of `nano`.
- Folder and file double-clicks from the tree wait while a command is running in that tab; if the shell isn't idle at its prompt, Mullion Terminal shows a brief error asking you to wait.

## Markdown preview

Markdown files open as a rendered, read-only page over the terminal area — headings, lists, tables, code blocks, quotes and images, in a readable centered column that follows the light or dark theme.

- **Edit** closes the preview and opens the file with `nano` in the active shell (macOS/Linux), or with the system's default application on Windows — see [Editing Files](Editing-Files).
- **Open externally** opens the file in the system's default application for Markdown.
- **Close** (the ✕ button) or `Esc` closes the preview and puts the cursor back in the terminal.
- Web (`http`/`https`) and `mailto:` links open in your browser or mail app; the preview itself never navigates away. Links to other Markdown files open in the same preview, and `#section` links scroll to that heading.
- Images stored next to the document are shown; remote images appear as a placeholder you can click to open in your browser.
- Scripts and other active content in the Markdown are removed before it's displayed. Files larger than 2 MiB aren't previewed.

## The root and going up

The top of the sidebar shows the tree's current root folder (labeled **Home** when it is your home directory). The up-arrow button moves the root to its parent folder without changing the active shell's directory, so you can browse upward without navigating away from where you are.

## Hidden files

Turn on **Show hidden files** in [Settings](Settings) to include dotfiles and dot-folders in the tree.

---

← Previous: [Suggestions and Auto-complete](Suggestions-and-Auto-complete) · Next: [Editors and IDEs](Editors-and-IDEs) →
