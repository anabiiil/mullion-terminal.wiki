As you type, Mullion Terminal suggests commands, paths, and commands you've previously run in this app. The **Auto-complete** setting switches between two different presentations.

![Auto-complete on: a suggestion popup below the prompt](https://raw.githubusercontent.com/anabiiil/mullion-terminal/main/docs/screenshots/autocomplete.png)

## Auto-complete on

A suggestion list appears near the prompt as you type.

- `↑` / `↓` choose a suggestion.
- `Tab` accepts the highlighted suggestion, without running it.
- `Enter` accepts the highlighted suggestion **and runs it**.
- `Esc` dismisses the list.

![Auto-complete off: faint inline ghost text with no popup](https://raw.githubusercontent.com/anabiiil/mullion-terminal/main/docs/screenshots/inline-suggestions.png)

## Auto-complete off

Only the single best match is shown, as faint inline "ghost" text right after your cursor — no popup.

- `Tab` accepts the inline text.
- `Enter` runs exactly what you typed, ignoring the suggestion.
- `Esc` dismisses it.
- `↑` / `↓` are not used for suggestions in this mode — they move through shell history instead, once no suggestion is open.

## Where suggestions come from

- **Your command history**, ranked by a mix of pinned status, how often you've used a command, how recently, and whether you ran it in the current directory. History always wins over plain filesystem/command hints. Each one is labeled with how often you've used it, like `Used 3× here` for a command you've run in the current directory, or `Pinned · Used 12×`. `cd`, `pushd`, `popd` and their PowerShell equivalents (`Set-Location`, `sl`, `chdir`) are the one exception: they're never suggested from history, no matter how often you've used them — see [Command History](Command-History#whats-hidden).
- **Shell commands and scripts on `PATH`**, labeled `Command`.
- **Filenames and folders** for filesystem commands — `cd`, `rm`, `ls`, `cat`, `cp`, `mv`, and their PowerShell equivalents on Windows — labeled `Folder` or `File`.
- **A handful of starter commands** (`cd`, `ls`, `pwd`, `git`, `npm`, …) so suggestions are useful even before you've built any history.

### Filesystem commands with no history yet

For `cd`, `rm`, `ls`, `cat`, `cp`, `mv` and similar commands, Mullion Terminal can suggest operands straight from the current directory — `cd` offers folders, `cat` offers files, and `rm` offers files unless its flags allow directories:

- **Auto-complete off** offers these immediately, even with nothing typed after the command yet.
- **Auto-complete on** waits for at least the start of a filename, so a bare `cd` keeps the shell's normal `Enter` behavior.

Filenames with spaces or a leading dash are quoted or prefixed automatically in the inserted text.

## Quick commands

A slim row along the terminal's bottom edge always shows your most-used and pinned commands — until you've run something worth surfacing, it just shows a hint instead of placeholder commands. Routine, basic commands like `cd`, `ls`, `rm` and `nano` are left out of this row even once they're learned; see [Command History](Command-History#whats-hidden) for the full list. Clicking one fills the prompt without running it. See [Command History](Command-History) for the full history sidebar.

---

← Previous: [Tabs and Path](Tabs-and-Path) · Next: [Directory Tree](Directory-Tree) →
