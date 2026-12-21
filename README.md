# Block Puzzle Torture — Multi-Platform Edition

Fit the cute, oversized blocks into the grid using your trusty pair of scissors. Just don't mind the screaming.

An offline desktop and mobile wrapper of the HTML5 **Block Puzzle Torture** game built with [Electron](https://electronjs.org) (Desktop) and packaged for Android.

<p align="center">
  <img src="og.png" alt="Block Puzzle Torture Banner" width="600" />
</p>

> **Content Warning (Recommended 13+):** Despite the bright, toy-like visuals, this game features cartoon gore, blood, and distressed character reactions. Not recommended for young children.

---

### Gameplay Preview

<p align="center">
  <img src="gameplay.gif" alt="Block Puzzle Torture Gameplay" width="500" />
</p>

---

### How to Play
* **Drag & Drop:** Move blocks onto the grid.
* **Slice:** Use your scissors to cut pieces down to size when they don't fit.
* **Clean Up:** Dispose of any leftover scraps to clear the board.

---

### Downloads & Installation

Grab the latest pre-built package for your device from the **[Releases](https://github.com/Sunvalley24/block-puzzle-torture-desktop/releases/tag/v1.0.0)** page:

* <img src="icons/windows.svg" width="18" height="18" /> **Windows** (`[BlockPuzzle-Windows-x64.zip](https://github.com/Sunvalley24/block-puzzle-torture-desktop/releases/download/v1.0.0/BlockPuzzle-Windows-x64.zip)` / `[BlockPuzzle-Windows-arm64.zip](https://github.com/Sunvalley24/block-puzzle-torture-desktop/releases/download/v1.0.0/BlockPuzzle-Windows-arm64.zip)`)
  * Extract the zip folder and double-click `BlockPuzzle.exe` *(keep it inside the extracted folder with its `.dll` and `resources` files)*.
  * *Note: If Windows SmartScreen pops up, click **More info** → **Run anyway**.*

* <img src="icons/macos.svg" width="18" height="18" /> **macOS** (`[BlockPuzzle-macOS-universal.zip](https://github.com/Sunvalley24/block-puzzle-torture-desktop/releases/download/v1.0.0/BlockPuzzle-macOS-universal.zip)`)
  * Extract the zip and move `BlockPuzzle.app` to your Applications folder.
  * *Note: Because this is an indie build without an Apple Developer signature, macOS may block it on first launch. To open it, **Right-Click (or Control-Click)** the app and select **Open**, or run `xattr -cr /path/to/BlockPuzzle.app` in Terminal.*

* <img src="icons/linux.svg" width="18" height="18" /> **Linux** (`[BlockPuzzle-Linux-x64.zip](https://github.com/Sunvalley24/block-puzzle-torture-desktop/releases/download/v1.0.0/BlockPuzzle-linux-x64.zip)` / `[BlockPuzzle-Linux-arm64.zip](https://github.com/Sunvalley24/block-puzzle-torture-desktop/releases/download/v1.0.0/BlockPuzzle-linux-arm64.zip)`)
  * Extract the archive, open your terminal inside that folder, and make the file executable before running:
    ```bash
    chmod +x BlockPuzzle
    ./BlockPuzzle --no-sandbox
    ```
  * *(Tip: If running the Windows `.exe` via Wine, use `wine BlockPuzzle.exe --no-sandbox`.)*

* <img src="icons/android.svg" width="18" height="18" /> **Android** (`[BlockPuzzle.apk](https://github.com/Sunvalley24/block-puzzle-torture-desktop/releases/download/v1.0.0/BlockPuzzle-Android-APK.zip)`)
  * Download the `.apk` file onto your Android phone or tablet and tap it to install.
  * *Note: If prompted by your browser or file manager, enable **"Install from unknown sources"** and tap **Install anyway** if Google Play Protect shows an unrecognized developer notice.*

* **Browser / Offline Fallback (Any Platform)**
  * Download the source code ZIP, extract it, and double-click `index.html` to play directly in any modern web browser.

---

### Building From Source

```bash
npm install
npx electron .
```

---

### Found a Bug?
Feel free to [open an issue](https://github.com/Sunvalley24/block-puzzle-torture-desktop/issues) in this repository with your OS/device and what happened!

### Credits & Attribution
* **Original Game:** [aaffffffffff123-lang/block-puzzle](https://github.com/aaffffffffff123-lang/block-puzzle)
* **Desktop & Android Packaging:** Made by [Sunvalley24](https://github.com/Sunvalley24)
