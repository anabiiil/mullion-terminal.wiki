The terminal fills the window beneath a compact titlebar. Tabs, the current path, and folder/editor/settings actions all live in that titlebar — there's no separate "terminal" panel inside a bigger app.

## Tabs

- The `+` button in the tab bar, or `Cmd+T` (macOS) / `Ctrl+Shift+T` (Windows/Linux), opens a new, independent tab at your home directory.
- `Cmd+W` (macOS) / `Ctrl+Shift+W` (Windows/Linux) closes the active tab.
- Each tab keeps its own shell process, working directory and scrollback; switching tabs doesn't affect the others.
- A tab's label shows its current folder name (or `~` for home); a dead-session tab is marked and stays until closed.

## Windows

- **New window** — the window button in the titlebar, `Cmd+N` (macOS) / `Ctrl+Shift+N` (Windows/Linux), or plain `Ctrl+N` on any platform — opens another window with one tab at your home directory. It opens stepped down and to the right of the window you were in, at the same size.
- Plain `Ctrl+N` is taken over at the shell prompt (use `↓` for the shell's "next history"), but inside a full-screen program such as nano, vim or less it still reaches the program.
- Each window has its own tabs and shells. Closing a window ends only that window's shells; the others keep running.
- Command history, pinned commands and settings are shared: a change made in one window shows up in every window.
- [Open with Mullion Terminal](Open-With) can open into a new tab of the window you used last, or into a new window of its own.

## Git status

When a tab's current folder is inside a git repository, the **shell prompt itself** shows the branch, right after the path and before `❯` — in zsh, bash and PowerShell alike:

```
~/Projects/mullion git:(main → origin/main ↑1 ↓2) ❯
```

- The branch name (or the commit's short SHA, as `git:(abc1234)`, when `HEAD` is detached) is colored distinctly from the rest of the segment.
- `→ origin/main` — the upstream's short name — only appears when the branch actually has one; with no upstream it's just `git:(main)`.
- `↑1`/`↓2` — commits ahead/behind the upstream — only appear when they're non-zero.
- On a brand-new repository with no commits yet, the branch name still shows (there's nothing to be ahead/behind of).
- Opt out entirely with the environment variable `MULLION_GIT_PROMPT=0`.

The segment disappears the moment the tab's shell leaves a git repository, and recomputes on every prompt — a couple of fast, read-only `git` calls that never fight a command you're running in the same working tree (a status read never uses fsmonitor or takes the index lock).

**Switching branches** — click the branch name right in the prompt to open a dropdown anchored there:

- Type to filter by name; local branches are listed first (most recently committed first), then remote-only branches, under their own headings.
- The current branch has a checkmark. `↑`/`↓` move the selection, `Enter` switches, `Esc` or a click outside closes the menu.
- Picking a branch runs `git switch` right in the tab's own shell, so you see git's own output and any error (like uncommitted changes that would be overwritten) exactly as if you'd typed it yourself. It's never added to command history.

The tab bar also shows a **changed-files chip**, only while the working tree actually has changes: how many files changed, and `+insertions`/`-deletions` across them (`3 • +12 -4`). A clean working tree, or being outside a git repository, hides it entirely. It refreshes automatically whenever a command finishes (never mid-command, so it can't flicker).

## The path chip

The titlebar shows a compact version of the active tab's current directory — shortened to `~` under your home folder, and to the last couple of path segments when it's long, so it never crowds the titlebar.

- **Click the path** to copy the full, absolute path to the clipboard. A checkmark confirms the copy.
- **The folder button** next to it opens the current directory in Finder (macOS), File Explorer (Windows), or the Linux file manager.
- Hovering the path chip shows the full path as a tooltip.

## Opening folders

The **Open folder** button in the titlebar (and the folder button at the top of the [directory tree](Directory-Tree)) opens the folder you choose in a **new tab**, with the sidebar's tree rooted there. The tab you were in stays where it was. To move the current tab's shell instead, double-click a folder in the directory tree.

![Mullion Terminal with the directory sidebar open and a shell session running](https://raw.githubusercontent.com/anabiiil/mullion-terminal/main/docs/screenshots/hero.png)

## Window controls

On Windows and Linux, minimize, maximize and close buttons appear at the right of the titlebar. On macOS, the app uses the system's own traffic-light window controls.

---

← Previous: [Installation](Installation) · Next: [Suggestions and Auto-complete](Suggestions-and-Auto-complete) →
