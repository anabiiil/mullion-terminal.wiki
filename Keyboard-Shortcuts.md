| Action | macOS | Windows / Linux |
| --- | --- | --- |
| New terminal tab | `Cmd+T` | `Ctrl+Shift+T` |
| New window | `Cmd+N` · `Ctrl+N` (not inside nano/vim/less) | `Ctrl+Shift+N` · `Ctrl+N` (not inside nano/vim/less) |
| Close active tab | `Cmd+W` | `Ctrl+Shift+W` |
| Toggle Files sidebar | `Cmd+B` | `Ctrl+Shift+B` |
| Settings | `Cmd+,` / `Ctrl+,` | `Ctrl+,` |
| Copy selected terminal text | `Cmd+C` / `Ctrl+C` (with a selection) · `Ctrl+Shift+C` (always) | `Ctrl+C` (with a selection) · `Ctrl+Shift+C` (always) |
| Paste | `Cmd+V` (always) · `Ctrl+V` (at the shell prompt) · `Ctrl+Shift+V` (always) | `Ctrl+V` (at the shell prompt) · `Ctrl+Shift+V` (always) |
| Save (nano/pico in the foreground) | `Cmd+S` / `Ctrl+S` | `Ctrl+S` |
| Clear terminal scrollback | `Cmd+K` / `Ctrl+Shift+K` | `Ctrl+Shift+K` |
| Accept suggestion | `Tab` | `Tab` |
| Dismiss suggestions | `Escape` | `Escape` |
| Shell history, with suggestions closed | `↑` / `↓` | `↑` / `↓` |

## Notes

- **Plain `Ctrl+T`, `Ctrl+W` and `Ctrl+B` are left for the shell and full-screen editors** (for example nano's own bindings). On Windows and Linux the app's tab and sidebar shortcuts use `Ctrl+Shift` instead so they don't collide; on macOS, `Cmd` is free for the app and plain `Ctrl` still reaches the shell.
- **Plain `Ctrl+N` opens a new window** on every platform when the shell prompt (or anything other than a full-screen program) has focus, in addition to `Cmd+N` / `Ctrl+Shift+N`. The shell's own `Ctrl+N` ("next history") is still on `↓`. While a full-screen program such as nano, vim or less owns the terminal, `Ctrl+N` goes to the program (its "next line").
- **`Ctrl+C` keeps its normal shell meaning** (interrupt the running command) whenever there's no text selected in the terminal — including inside nano or vim. It only copies when you have a selection; `Ctrl+Shift+C` always copies regardless of selection.
- **`Ctrl+V` pastes at an idle shell prompt**, but a full-screen program like nano or vim receives it unchanged (nano treats it as next-page, vim as visual-block). `Cmd+V` and `Ctrl+Shift+V` always paste, in the shell or inside a full-screen program.
- **`Cmd+S` / `Ctrl+S` saves the open file** only while nano or pico is the foreground program — see [Editing Files](Editing-Files). `Ctrl+S` keeps its usual meaning (XOFF) the rest of the time.
- **Readline/ZLE editing shortcuts are left alone.** `Ctrl+A`, `Ctrl+E`, `Ctrl+U`, and an unshifted `Ctrl+K` keep their usual shell line-editing behavior rather than being captured by the app — only `Cmd+K` (macOS) or `Ctrl+Shift+K` clears the terminal.
- **`Enter`'s behavior while a suggestion is open depends on Auto-complete.** With it on, Enter accepts the highlighted suggestion and runs it; with it off, Enter always runs exactly what you typed. See [Suggestions and Auto-complete](Suggestions-and-Auto-complete).
- Standard shell line-editing, interactive full-screen programs (like `vim` or `htop`), and terminal resizing all pass straight through to the underlying shell process.

---

← Previous: [Command History](Command-History) · Next: [Settings](Settings) →
