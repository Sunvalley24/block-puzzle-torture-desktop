# block-puzzle-torture-desktop
Standalone desktop edition of Block Puzzle Torture for Windows, macOS, and Linux

# Block Puzzle Torture — Desktop Edition

An offline, cross-platform desktop wrapper of the HTML5 **Block Puzzle Torture** game built with [Electron](https://electronjs.org).

## Downloads

Grab the latest pre-built package for your platform from the **[Releases](https://github.com)** page (no Node.js or extra setup required):

* **Windows (64-bit):** `BlockPuzzle-Windows-x64.zip`
* **Windows (ARM64):** `BlockPuzzle-Windows-arm64.zip`
* **macOS (Apple Silicon & Intel):** `BlockPuzzle-macOS-universal.zip`
* **Linux (64-bit):** `BlockPuzzle-Linux-x64.zip`
* **Linux (ARM64 / Raspberry Pi):** `BlockPuzzle-Linux-arm64.zip`

## How to Run

### Windows
1. Extract `BlockPuzzle-Windows-x64.zip`.
2. Double-click `BlockPuzzle.exe` (keep it inside the extracted folder with its `.dll` and `resources` files).
3. If Windows SmartScreen pops up, click **More info** → **Run anyway**.

### macOS
1. Extract `BlockPuzzle-macOS-universal.zip`.
2. Right-click `BlockPuzzle.app` → **Open** (needed the first time for unsigned apps).

### Linux (Native)
1. Extract `BlockPuzzle-Linux-x64.zip`.
2. Open a terminal inside the extracted folder and run:
   ```bash
   chmod +x BlockPuzzle
   ./BlockPuzzle --no-sandbox
   ```

### Linux (via Wine)
If running the Windows `.exe` under Wine:
```bash
wine BlockPuzzle.exe --no-sandbox
```

### Browser / Offline Fallback (Any Platform)
Download the source code ZIP, extract it, and double-click `index.html` to play directly in any modern web browser.

## Building From Source

```bash
npm install
npx electron .
```

## Credits & Attribution
* **Original Game:** [aaffffffffff123-lang/block-puzzle](https://github.com)
* **Desktop Packaging:** Packaged by Sunvalley24 using Electron
