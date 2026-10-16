Open a file or folder straight into Mullion Terminal from your file manager's right-click menu, instead of opening the app first and navigating there.

## What happens

Every request opens either as a **new tab** in the Mullion Terminal window you used last, or in a **new window** of its own (holding just the opened tabs, with no extra tab at Home). The right-click entries let you pick each time; the rest follow a [setting](#which-one-open-with-uses).

- **A folder** opens a new tab with that folder as its working directory.
- **A file** opens a new tab in the file's *parent* folder, then opens the file the same way double-clicking it in the [Directory Tree](Directory-Tree) sidebar does: Markdown (`.md`, `.markdown`, `.mdx`) shows in the rendered preview, everything else opens with `nano` in that new tab (or, on Windows, with the system's default application — see [Editing Files](Editing-Files)).
- **Several files or folders at once** (selecting more than one before right-clicking, or dropping a batch) each get their own tab, up to 10 at a time (with **New window**, all in the same new window).
- A path that no longer exists by the time the app handles it is silently skipped rather than failing the whole request.

Mullion Terminal is only ever offered as an *extra* option here — it never becomes the default app for any file type or for folders.

## macOS

Right-click any file or folder in Finder and choose **Quick Actions ▸ New Mullion Terminal Tab Here** or **Quick Actions ▸ New Mullion Terminal Window Here**. This works reliably for files *and* folders of every type, including dotfiles like `.env` and `.gitignore` and files with no extension. The same items are listed under **Services** in the right-click menu and in the Finder ▸ Services menu, and can be given a keyboard shortcut under **System Settings ▸ Keyboard ▸ Keyboard Shortcuts ▸ Services**.

Mullion Terminal installs these Quick Actions for the current user (at `~/Library/Services/New Mullion Terminal Tab Here.workflow` and `~/Library/Services/New Mullion Terminal Window Here.workflow`) each time it starts, and removes them again if you turn off **Show “New Mullion Terminal Tab Here” and “New Mullion Terminal Window Here” in Finder's right-click menu** in [Settings](Settings#opening-files--folders). The single **Open in Mullion Terminal** Quick Action from earlier versions is removed automatically. It only ever touches its own Quick Actions. If they don't show up straight away, relaunch Finder (Option-right-click its Dock icon ▸ **Relaunch**), and check that they're ticked under **System Settings ▸ Keyboard ▸ Keyboard Shortcuts ▸ Services ▸ Files and Folders**.

**Open With ▸ Mullion Terminal** is also available, as a secondary path, for folders and for common text and source files: plain text, Markdown, JSON, YAML, XML, HTML, CSS, logs, shell/Python/PHP/JavaScript scripts, C/C++/Swift sources and Makefiles. The app registers for those specific types (as a `Viewer`-role, `Alternate`-rank handler) rather than for every file, because Finder leaves apps that claim *every* file type out of **Open With** altogether. Files macOS has no specific type for — `.env`, `.gitignore`, extensionless files, and `.ts` files (which macOS treats as video unless a developer tool registers TypeScript) — don't get **Open With**; use the Quick Actions for those.

You can also drop a file or folder onto the Mullion Terminal icon in the Dock.

The Quick Actions hand the selected paths to the app as `mullion-terminal://open?mode=tab|window&path=…` links (a running app can't be told "new window" any other way). The app accepts only that exact form — a mode of `tab` or `window` and absolute paths that exist — so such a link, wherever it comes from, can at most open a tab or window at an existing file or folder. It never runs a command, and a burst of links is capped.

## Windows

Right-click a file, a folder, or empty space inside a folder (its "background"), and choose **Open in Mullion Terminal (new tab)** or **Open in new Mullion Terminal window**. The installer adds these for the current user only (no administrator prompt, and nothing changes for other accounts on the machine); uninstalling removes them again.

## Linux

Most file managers (Nautilus/Files, Dolphin, Thunar, …) read the app's `.desktop` entry and list **Open With ▸ Mullion Terminal** for any file once the app has been launched at least once — this includes the AppImage. Folder support varies by file manager and isn't guaranteed everywhere. **Open With** follows the [setting](#which-one-open-with-uses) below. The installed `.deb` also adds **New Window** to the app launcher's right-click menu (some desktop environments don't show launcher actions for an AppImage).

## Which one Open With uses

**Open With ▸ Mullion Terminal**, a Dock drop, Linux's **Open With**, and a path on the command line don't say whether they want a tab or a window, so they follow **“Open with Mullion Terminal” opens in** in [Settings](Settings#opening-files--folders): **New tab** (the default) or **New window**.

## From the command line

```sh
mullion-terminal ~/code/project                      # a folder: new tab there (or a window, per the setting)
mullion-terminal ~/notes/todo.md                     # a file: new tab in ~/notes, Markdown preview opens
mullion-terminal --open-mode=window ~/code/project   # always a new window
mullion-terminal --open-mode=tab ~/code/project      # always a new tab
```

If Mullion Terminal is already running, the path opens in the running app instead of starting a second instance.

---

See also: [Directory Tree](Directory-Tree) · [Editing Files](Editing-Files) · [Installation](Installation)
