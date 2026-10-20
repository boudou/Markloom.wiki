# Installation

## Download the desktop app

The easiest way to use Markloom is to download it from the [latest release](https://github.com/boudou/Markloom/releases/latest):

| System | File |
| --- | --- |
| Windows | `Markloom Setup <version>.exe` (installer) or `Markloom <version>.exe` (portable, no install) |
| macOS (Apple silicon) | `Markloom-<version>-arm64.dmg` |
| Linux | `Markloom-<version>.AppImage` |

The installers are not code-signed yet, so your system may warn you the first time:

- **Windows**: on the SmartScreen prompt, choose **More info → Run anyway**.
- **macOS**: right-click the app in Applications, choose **Open**, then **Open** again.
- **Linux**: make the AppImage executable (`chmod +x Markloom-*.AppImage`), then run it.

Once installed, double-clicking a `.md` file can open it in Markloom.

## Run from source

Requires [Node.js](https://nodejs.org/) 18+ (20 recommended) and [Git](https://git-scm.com/).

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
