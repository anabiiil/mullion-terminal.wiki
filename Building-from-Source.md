How to build and run Mullion Terminal yourself, for anyone contributing to the project.

## Requirements

- **Node.js 24** and npm.
- Building the native `node-pty` dependency may require: Xcode Command Line Tools on macOS, Visual Studio C++ Build Tools on Windows, or Python and a C++ toolchain on Linux.

## Run it locally

```bash
npm ci              # install dependencies and rebuild native modules
npm run dev         # desktop app + Vite dev server
```

`npm run dev` opens the desktop app itself. Opening the Vite URL in an ordinary browser shows the interface but doesn't connect to a real shell, since that needs Electron's native process bridge.

## Checks

```bash
npm run check       # backend/input/completion tests, TypeScript, and a production build
npm start           # open the desktop app after a production build
npm run smoke       # desktop interaction checks on macOS, in an isolated temporary profile
```

## Building installers

Each installer must be built on its matching operating system, because `node-pty` is a native dependency.

```bash
npm run dist:mac -- --publish never     # macOS: DMG and ZIP
npm run dist:win -- --publish never     # Windows: NSIS installer
npm run dist:linux -- --publish never   # Linux: AppImage and DEB
```

Output is written to `release/`. See [Releasing](Releasing) for how tagged builds are published automatically.

## Screenshots

```bash
npm run screenshots
```

Regenerates the images under `docs/screenshots/`, used by the README and this wiki.

## Starting at a specific folder

```bash
npm start -- --cwd=/path/to/folder
npm start -- --user-data-dir=/path/to/profile   # a separate settings/history profile
```

## Contributing

Issues and pull requests are welcome on [GitHub](https://github.com/anabiiil/mullion-terminal).

## License

[MIT](https://github.com/anabiiil/mullion-terminal/blob/main/LICENSE) © 2026 Abdelrahman Nabil

---

← Previous: [Troubleshooting](Troubleshooting) · Next: [Releasing](Releasing) →
