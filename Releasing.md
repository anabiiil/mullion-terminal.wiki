Mullion Terminal's installers are built and published by GitHub Actions — no manual uploads.

## Cutting a release

1. Bump the version in `package.json`.
2. Commit, then push a tag matching `vX.Y.Z` (for example `v0.1.4`).
3. GitHub Actions builds the app on macOS, Windows and Linux runners, running `npm run check` on each before packaging.
4. The three builds are published to a GitHub Release at that tag:
   - `Mullion-Terminal-X.Y.Z-mac-arm64.dmg` and `.zip`
   - `Mullion-Terminal-X.Y.Z-win-x64.exe`
   - `Mullion-Terminal-X.Y.Z-linux-x86_64.AppImage` and `Mullion-Terminal-X.Y.Z-linux-amd64.deb`
5. The new release becomes **[the latest release](https://github.com/anabiiil/mullion-terminal/releases/latest)**.

## Signing

CI builds are unsigned (`CSC_IDENTITY_AUTO_DISCOVERY` is disabled), which is why first launches need the steps described in [Installation](Installation) and [Troubleshooting](Troubleshooting). Production code-signing and notarization are left to whoever distributes a signed build.

## After release

Update [CHANGELOG.md](Changelog) with the new version's changes before or alongside the tag, so the GitHub Release notes and the changelog stay in sync.

---

← Previous: [Building from Source](Building-from-Source) · Next: [Changelog](Changelog) →
