When the active tab's folder looks like a coding project, Mullion Terminal shows icon buttons in the titlebar for every installed editor or IDE that can open it.

![Editor icons in the titlebar for a detected code project](https://raw.githubusercontent.com/anabiiil/mullion-terminal/main/docs/screenshots/editors.png)

## How detection works

Mullion Terminal scans the current folder, up to two levels deep (skipping folders like `node_modules`, `.git`, `vendor`, `dist` and similar build/dependency directories), looking for recognizable source files and project manifests — things like `package.json`, `composer.json`, `pyproject.toml`, `*.csproj`, `Cargo.toml`, `go.mod`, or source files such as `.ts`, `.php`, `.py`, `.swift`, and more.

- **Ordinary folders — including your home directory — never show editor icons.**
- A plain parent folder doesn't inherit editors from an unrelated project nested somewhere inside it; only recognized source-container folders (`src`, `app`, `lib`, …) or a folder that already looks like a project root qualify their contents.

## Supported editors

**General-purpose editors**, shown for any detected project:
- Visual Studio Code
- Cursor
- Antigravity
- VSCodium
- Zed
- Sublime Text

**Specialized IDEs**, shown only when their language is detected:
- PyCharm (Python)
- WebStorm (JavaScript/TypeScript/HTML/CSS)
- PhpStorm (PHP, JavaScript/TypeScript/HTML/CSS)
- IntelliJ IDEA (Java/Kotlin)
- Rider (C#/.NET)
- CLion (C/C++)
- GoLand (Go)
- RustRover (Rust)
- Xcode (Swift/Objective-C, macOS only)
- Android Studio (Android/Java/Kotlin)
- Visual Studio (C#/.NET/C/C++, Windows only)

## Using the icons

- **Hover** an icon to see the editor's name as a tooltip.
- **Click** an icon to open the current folder in that editor or IDE.
- Mullion Terminal uses each product's own native app icon where it can find one, falling back to a generic icon otherwise.
- A **refresh** button rescans installed editors — use it after installing a new one, since discovery results are cached briefly for performance.

## Where Mullion Terminal looks

- **macOS:** `/Applications` app bundles, plus command-line shims on `PATH` (`code`, `cursor`, `subl`, `pycharm`, …).
- **Windows:** Program Files, the user's local Programs folder, JetBrains Toolbox installs, and Visual Studio's installation layout.
- **Linux:** common install paths under `/opt`, JetBrains Toolbox, and executables on `PATH`.

---

← Previous: [Directory Tree](Directory-Tree) · Next: [Command History](Command-History) →
