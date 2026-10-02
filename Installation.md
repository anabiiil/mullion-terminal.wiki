Download a build from Releases for your platform. None of the builds are code-signed yet, so each platform needs one extra step the first time.

## macOS

Download `Mullion-Terminal-<version>-mac-arm64.dmg` (Apple Silicon) from [Releases](https://github.com/anabiiil/mullion-terminal/releases/latest), open it, and drag **Mullion Terminal** to the Applications shortcut.

The app isn't notarized, so Gatekeeper blocks the first launch. Either:

- Open it once; when macOS says it can't verify the app, click **Done**, then go to **System Settings › Privacy & Security** and click **Open Anyway** (on older macOS versions, right-click the app in Applications and choose **Open** instead), or
- Clear the quarantine flag from a terminal:
  ```bash
  xattr -dr com.apple.quarantine "/Applications/Mullion Terminal.app"
  ```

A `.zip` of the same build is also published on Releases, for environments that don't mount `.dmg` files directly.

## Windows

Download `Mullion-Terminal-<version>-win-x64.exe` from [Releases](https://github.com/anabiiil/mullion-terminal/releases/latest) and run it. It's an NSIS installer, and it lets you choose the install directory.

The installer isn't signed, so Windows SmartScreen may show **Windows protected your PC** the first time it runs:

1. Click **More info**.
2. Click **Run anyway**.

## Linux

### AppImage

```bash
curl -LO https://github.com/anabiiil/mullion-terminal/releases/latest/download/Mullion-Terminal-<version>-linux-x86_64.AppImage
chmod +x Mullion-Terminal-*-linux-x86_64.AppImage
./Mullion-Terminal-*-linux-x86_64.AppImage
```

Some distributions need `libfuse2` installed to run AppImages at all.

### Debian / Ubuntu (.deb)

```bash
curl -LO https://github.com/anabiiil/mullion-terminal/releases/latest/download/Mullion-Terminal-<version>-linux-amd64.deb
sudo apt install ./Mullion-Terminal-<version>-linux-amd64.deb
```

## Uninstalling

- **macOS:** move **Mullion Terminal** from Applications to the Trash.
- **Windows:** uninstall it from **Settings → Apps**, like any other NSIS-installed application.
- **Linux:** remove the AppImage file, or `sudo apt remove mullion-terminal` if you installed the `.deb`.

Uninstalling the app does not delete `preferences.json` (your settings and command history); see [Settings](Settings) for how to clear it from inside the app first, if you'd like a clean slate.

---

← Previous: [Getting Started](Getting-Started) · Next: [Tabs and Path](Tabs-and-Path) →
