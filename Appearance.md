Settings › **Appearance** customizes the app's colors and fonts — the window, the terminal and the shell prompt. Only the logo keeps its own colors. Changes apply live to every window and open terminal.

## Restore default appearance

At the top of the tab. One click (plus a quick inline **Restore** / **Cancel** confirm) puts the preset, every color and all fonts back to **Mullion Dark** or **Mullion Light** — whichever base you're on — and the terminal font size back to 13px. An **Undo** button stays up for a few seconds afterwards. Each section below also has its own **Reset**.

## Preview

A sample prompt line, drawn with your colors and terminal font:

`…/Packages/mullion git:(main → origin/main ↑1) ❯ git commit --amend -m "msg"`

## Presets

**Mullion Dark**, **Mullion Light**, **Dracula**, **One Dark** and **Solarized Light**. A preset fills every color below (your fonts are kept). Editing any color switches the preset to **Custom**; set the colors back to a preset's and it's that preset again. The **Light** / **Dark** switch on the General tab picks Mullion Light / Mullion Dark.

## Fonts

- **Terminal font** — any installed font, typed or picked from suggestions (SF Mono, Menlo, JetBrains Mono, Fira Code, Cascadia Code, Consolas…). A comma-separated list works too; the built-in monospace stack is always the fallback, so a font that isn't installed simply isn't used. Also used for commands in the History sidebar and suggestions.
- **Terminal font size** — 10 to 24px.
- **Line height** — 1.0 to 1.8.
- **Interface font** — menus, tabs and sidebars.

## Interface colors

Background (title bar and window), panels (tabs, cards, dialogs), text, secondary text, accent, borders, and command flags in history lists. The in-between shades — hover rows, insets, faint text, the soft accent behind selections — are derived from these, so the window stays coherent.

## Terminal colors

Background, text, cursor and selection. **Advanced: 16 ANSI colors** opens the full palette (black … bright white) that programs' colored output uses.

## Prompt colors

The [prompt](Tabs-and-Path)'s path, `git:( )` and the upstream, the branch, ahead ↑, behind ↓, the `❯`, and **Flags while typing** (zsh's live flag highlight; PowerShell's parameter color). Left on **Default**, each follows the terminal palette exactly as before (the swatch shows the color it currently resolves to); the ↺ button returns a color to its default.

Shells that are already open pick up prompt changes at their **next prompt** — press Enter or run any command. zsh 5.7 and newer, bash and PowerShell show the exact color; older zsh uses the nearest of the 256 standard terminal colors.

## Editing colors

Each row has a color swatch (opens the system color picker) and a `#rrggbb` field. The field applies as soon as it holds a valid color and is outlined in red otherwise.

---

← Previous: [Settings](Settings) · Next: [Troubleshooting](Troubleshooting) →
