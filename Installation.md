# Installation

## Use it in the browser

Open **[boudou.github.io/Markloom](https://boudou.github.io/Markloom/app/)**. There is nothing to install, and it is always the latest release. Your documents stay on your computer: the site only serves the app.

Use Chrome, Edge or another Chromium-based browser to open and save files and folders (see the note under [Run in the browser](#run-in-the-browser)). The status bar links to the desktop download, the user manual and the source.

**Install it as an app:** in Chrome or Edge, click the install icon in the address bar. Markloom then gets its own window and a taskbar or Start menu entry, opens offline after your first visit, and appears under **Open with** for `.md`, `.markdown` and `.mdx` files. A file opened this way saves back to the same file.

## Download the desktop app

Download it from the [latest release](https://github.com/boudou/Markloom/releases/latest):

| System | File |
| --- | --- |
| Windows | `Markloom-Setup-<version>.exe` (installer) or `Markloom-<version>.exe` (portable, no install) |
| macOS (Apple silicon) | `Markloom-<version>-arm64.dmg` |
| Linux | `Markloom-<version>.AppImage` |

The installers are not code-signed yet, so your system may warn you the first time:

- **Windows**: on the SmartScreen prompt, choose **More info → Run anyway**. If the message says **Smart App Control** blocked Markloom, there is no Run anyway: Windows 11 only runs unsigned apps it already knows and can't make an exception for one app. Until the builds are signed, use the [web version](https://boudou.github.io/Markloom/app/), or turn Smart App Control off in **Windows Security → App & browser control → Smart App Control**.
- **macOS**: open Markloom once; when macOS says it can't verify the developer, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Markloom. If macOS says Markloom is *damaged* (builds up to 0.5.0), run `xattr -cr /Applications/Markloom.app` once.
- **Linux**: make the AppImage executable (`chmod +x Markloom-*.AppImage`), then run it.

Once installed, double-clicking a `.md` file can open it in Markloom.

## Run from source

Requires [Node.js](https://nodejs.org/) 22.18+ and [Git](https://git-scm.com/).

```bash
git clone https://github.com/boudou/Markloom.git
cd Markloom
npm install
```

### Run in the browser

```bash
npm run dev       # http://localhost:1420
```

For a production build served locally:

```bash
npm run build
npm run preview
```

> **Browser support:** opening and saving files uses the File System Access API, so use Chrome, Edge or another Chromium-based browser. Firefox and Safari can write and export, but cannot open or save files.

### Run as a desktop app

```bash
npm run electron:dev      # desktop window with live reload
npm run electron:start    # build, then run the desktop app
```

### Build desktop installers

```bash
npm run electron:build    # installers are written to release/
```

On Windows, `start-desktop.bat` launches the packaged app. `start-desktop.bat rebuild` builds it first.

The desktop app can read and write only the folders you opened documents from.
