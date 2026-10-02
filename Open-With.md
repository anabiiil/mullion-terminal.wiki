Open a file or folder straight into Mullion Terminal from your file manager's right-click menu, instead of opening the app first and navigating there.

## What happens

- **A folder** opens a new tab with that folder as its working directory.
- **A file** opens a new tab in the file's *parent* folder, then opens the file the same way double-clicking it in the [Directory Tree](Directory-Tree) sidebar does: Markdown (`.md`, `.markdown`, `.mdx`) shows in the rendered preview, everything else opens with `nano` in that new tab (or, on Windows, with the system's default application — see [Editing Files](Editing-Files)).
- **Several files or folders at once** (selecting more than one before right-clicking, or dropping a batch) each get their own tab, up to 10 at a time.
- A path that no longer exists by the time the app handles it is silently skipped rather than failing the whole request.

Mullion Terminal is only ever offered as an *extra* option here — it never becomes the default app for any file type or for folders.

## macOS

Right-click any file or folder in Finder and choose **Quick Actions ▸ Open in Mullion Terminal**. This works reliably for files *and* folders of every type, including dotfiles like `.env` and `.gitignore` and files with no extension. The same item is listed under **Services** in the right-click menu and in the Finder ▸ Services menu, and can be given a keyboard shortcut under **System Settings ▸ Keyboard ▸ Keyboard Shortcuts ▸ Services**.

Mullion Terminal installs this Quick Action for the current user (at `~/Library/Services/Open in Mullion Terminal.workflow`) each time it starts, and removes it again if you turn off **Show “Open in Mullion Terminal” in Finder's right-click menu** in [Settings](Settings#finder). It only ever touches its own Quick Action. If it doesn't show up straight away, relaunch Finder (Option-right-click its Dock icon ▸ **Relaunch**), and check that it's ticked under **System Settings ▸ Keyboard ▸ Keyboard Shortcuts ▸ Services ▸ Files and Folders**.

**Open With ▸ Mullion Terminal** is also available, as a secondary path, for folders and for common text and source files: plain text, Markdown, JSON, YAML, XML, HTML, CSS, logs, shell/Python/PHP/JavaScript scripts, C/C++/Swift sources and Makefiles. The app registers for those specific types (as a `Viewer`-role, `Alternate`-rank handler) rather than for every file, because Finder leaves apps that claim *every* file type out of **Open With** altogether. Files macOS has no specific type for — `.env`, `.gitignore`, extensionless files, and `.ts` files (which macOS treats as video unless a developer tool registers TypeScript) — don't get **Open With**; use the Quick Action for those.

You can also drop a file or folder onto the Mullion Terminal icon in the Dock — this always opens a tab there.

## Windows

Right-click a file, a folder, or empty space inside a folder (its "background"), and choose **Open with Mullion Terminal**. The installer adds this for the current user only (no administrator prompt, and nothing changes for other accounts on the machine); uninstalling removes it again.

## Linux

Most file managers (Nautilus/Files, Dolphin, Thunar, …) read the app's `.desktop` entry and list **Open With ▸ Mullion Terminal** for any file once the app has been launched at least once — this includes the AppImage. Folder support varies by file manager and isn't guaranteed everywhere.

## From the command line

```sh
mullion-terminal ~/code/project       # a folder: new tab there
mullion-terminal ~/notes/todo.md      # a file: new tab in ~/notes, Markdown preview opens
```

If Mullion Terminal is already running, the path opens in the existing window instead of starting a second instance.

---

See also: [Directory Tree](Directory-Tree) · [Editing Files](Editing-Files) · [Installation](Installation)
