| Action | macOS | Windows / Linux |
| --- | --- | --- |
| New terminal tab | `Cmd+T` / `Ctrl+T` | `Ctrl+T` |
| Close active tab | `Cmd+W` / `Ctrl+W` | `Ctrl+W` |
| Toggle Files sidebar | `Cmd+B` / `Ctrl+B` | `Ctrl+B` |
| Settings | `Cmd+,` / `Ctrl+,` | `Ctrl+,` |
| Copy selected terminal text | `Cmd+C` / `Ctrl+C` | `Ctrl+C` / `Ctrl+Shift+C` |
| Paste | `Cmd+V` / `Ctrl+V` / `Ctrl+Shift+V` | `Ctrl+V` / `Ctrl+Shift+V` |
| Clear terminal scrollback | `Cmd+K` / `Ctrl+Shift+K` | `Ctrl+Shift+K` |
| Accept suggestion | `Tab` | `Tab` |
| Dismiss suggestions | `Escape` | `Escape` |
| Shell history, with suggestions closed | `↑` / `↓` | `↑` / `↓` |

## Notes

- **Ctrl shortcuts work on every platform, including macOS**, alongside the Cmd equivalents — use whichever is natural for your keyboard.
- **`Ctrl+C` keeps its normal shell meaning** (interrupt the running command) whenever there's no text selected in the terminal. It only copies when you have a selection.
- **Readline/ZLE editing shortcuts are left alone.** `Ctrl+A`, `Ctrl+E`, `Ctrl+U`, and an unshifted `Ctrl+K` keep their usual shell line-editing behavior rather than being captured by the app — only `Cmd+K` (macOS) or `Ctrl+Shift+K` clears the terminal.
- **`Enter`'s behavior while a suggestion is open depends on Auto-complete.** With it on, Enter accepts the highlighted suggestion and runs it; with it off, Enter always runs exactly what you typed. See [Suggestions and Auto-complete](Suggestions-and-Auto-complete).
- Standard shell line-editing, interactive full-screen programs (like `vim` or `htop`), and terminal resizing all pass straight through to the underlying shell process.

---

← Previous: [Command History](Command-History) · Next: [Settings](Settings) →
