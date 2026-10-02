The terminal fills the window beneath a compact titlebar. Tabs, the current path, and folder/editor/settings actions all live in that titlebar — there's no separate "terminal" panel inside a bigger app.

## Tabs

- The `+` button in the tab bar, or `Cmd+T` (macOS) / `Ctrl+Shift+T` (Windows/Linux), opens a new, independent tab at your home directory.
- `Cmd+W` (macOS) / `Ctrl+Shift+W` (Windows/Linux) closes the active tab.
- Each tab keeps its own shell process, working directory and scrollback; switching tabs doesn't affect the others.
- A tab's label shows its current folder name (or `~` for home); a dead-session tab is marked and stays until closed.

## The path chip

The titlebar shows a compact version of the active tab's current directory — shortened to `~` under your home folder, and to the last couple of path segments when it's long, so it never crowds the titlebar.

- **Click the path** to copy the full, absolute path to the clipboard. A checkmark confirms the copy.
- **The folder button** next to it opens the current directory in Finder (macOS), File Explorer (Windows), or the Linux file manager.
- Hovering the path chip shows the full path as a tooltip.

## Opening folders

The **Open folder** button in the titlebar lets you:

- Start a new tab at a folder you choose, if no tab is active, or
- Navigate the active tab's shell to that folder, the same as clicking it in the [directory tree](Directory-Tree).

![Mullion Terminal with the directory sidebar open and a shell session running](https://raw.githubusercontent.com/anabiiil/mullion-terminal/main/docs/screenshots/hero.png)

## Window controls

On Windows and Linux, minimize, maximize and close buttons appear at the right of the titlebar. On macOS, the app uses the system's own traffic-light window controls.

---

← Previous: [Installation](Installation) · Next: [Suggestions and Auto-complete](Suggestions-and-Auto-complete) →
