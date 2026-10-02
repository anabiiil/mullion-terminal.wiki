Mullion Terminal gives `nano` and `pico` mouse support and a small on-screen action bar automatically — no configuration needed. `vim`, `vi` and `nvim` get their own action bar too, including when git opens one of them for a commit, rebase or merge message.

## Mouse support

Run `nano` or `pico` (UW pico, which macOS installs as `nano`'s alias) from the shell, and mouse support turns on for that session:

- **Click anywhere in the buffer** to place the cursor there.
- **Scroll with the mouse wheel** to move around a long file, line by line — this works even though nano/pico's own mouse support doesn't otherwise understand wheel events.
- **Option/Alt+drag** still selects text the usual way, so you can copy it out with [the terminal's own copy shortcuts](Keyboard-Shortcuts). To cut text instead, use nano's own mark: `Ctrl+^` starts a selection at the cursor, then move the cursor and press `Ctrl+K` to cut it.

This only affects nano/pico started inside Mullion Terminal — it doesn't change anything about how nano behaves in another terminal app.

## The editor bar

While nano or pico is the foreground program, a small **Save / Save & Exit / Exit** bar floats near the bottom-right of the window, above the editor's own shortcut rows:

- **Save** writes the file without leaving the editor.
- **Save & Exit** writes the file and exits.
- **Exit** quits, prompting to save first if the buffer has unsaved changes.

The buttons never take keyboard focus, so you can keep typing in the editor between clicks.

## Closing vim, including git's commit/rebase/merge editor

While `vim`, `vi` or `nvim` is the foreground program, the bar instead shows **Save & Close** and **Close**:

- **Save & Close** writes the file and exits (`:wq`).
- **Close** exits without saving (`:qa!`) — the same thing you'd type by hand to get out of the editor `git pull`, `git commit` or `git rebase` opens for a commit message or rebase todo list, without actually typing it.

This also works when git runs the editor as part of another command, not just when you type `vim` yourself — Mullion Terminal recognizes git's own commit/rebase/merge templates on screen even though git (not vim) is technically still the foreground process at that point.

## From the directory tree

Double-clicking a file in the [Directory Tree](Directory-Tree) opens it with `nano` in the active shell. Markdown files (`.md`, `.markdown`, `.mdx`) open in a rendered preview first; its **Edit** button closes the preview and opens the same file with `nano`.

## Keyboard shortcut

`Cmd+S` (macOS) or `Ctrl+S` (all platforms) also saves, but only while nano/pico or vim is the foreground program — the rest of the time `Ctrl+S` keeps its usual shell meaning (XOFF). In vim this sends `:w`. See [Keyboard Shortcuts](Keyboard-Shortcuts) for the full list.

## Opting out

Set the environment variable `MULLION_EDITOR_MOUSE=0` (in your shell profile, or for a single session) to run `nano`/`pico` exactly as installed, with no mouse support or editor bar.

Your own `nano` or `pico` alias or shell function always wins — Mullion Terminal only wraps the command when nothing else has already defined it.

---

← Previous: [Editors and IDEs](Editors-and-IDEs) · Next: [Command History](Command-History) →
