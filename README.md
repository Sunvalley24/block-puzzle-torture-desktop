# 🧩 Block Puzzle Torture — Desktop Edition

An offline, cross-platform desktop wrapper of the HTML5 **Block Puzzle Torture** game built with [Electron](https://electronjs.org).

<p align="center">
  <img src="og.png" alt="Block Puzzle Torture Banner" width="600" />
</p>

> **⚠️ Content Warning (Recommended 13+):** Despite the bright, toy-like visuals, this game features cartoon gore, blood, and distressed character reactions. Not recommended for young children.

## 🎬 Gameplay Preview

<p align="center">
  <img src="gameplay.gif" alt="Block Puzzle Torture Gameplay" width="500" />
</p>

## Downloads

Grab the latest pre-built package for your platform from the **[Releases](https://github.com)** page (no Node.js or extra setup required):

* <img src="https://icons8.com" width="16" height="16" /> **Windows (64-bit):** `BlockPuzzle-Windows-x64.zip`
* <img src="https://icons8.com" width="16" height="16" /> **Windows (ARM64):** `BlockPuzzle-Windows-arm64.zip`
* <img src="https://icons8.com" width="16" height="16" /> **macOS (Apple Silicon & Intel):** `BlockPuzzle-macOS-universal.zip`
* <img src="https://icons8.com" width="16" height="16" /> **Linux (64-bit):** `BlockPuzzle-Linux-x64.zip`
* <img src="https://icons8.com" width="16" height="16" /> **Linux (ARM64 / Raspberry Pi):** `BlockPuzzle-Linux-arm64.zip`

## How to Run

### <img src="https://icons8.com" width="18" height="18" /> Windows
1. Extract `BlockPuzzle-Windows-x64.zip` (or the ARM64 zip).
2. Double-click `BlockPuzzle.exe` (keep it inside the extracted folder with its `.dll` and `resources` files).
3. If Windows SmartScreen pops up, click **More info** → **Run anyway**.

### <img src="https://icons8.com" width="18" height="18" /> macOS
1. Extract `BlockPuzzle-macOS-universal.zip`.
2. Right-click `BlockPuzzle.app` → **Open** (needed the first time for unsigned apps).

### <img src="https://icons8.com" width="18" height="18" /> Linux (Native)
1. Extract `BlockPuzzle-Linux-x64.zip` (or the ARM64 zip).
2. Open a terminal inside the extracted folder and run:
   ```bash
   chmod +x BlockPuzzle
   ./BlockPuzzle --no-sandbox
   ```

### <img src="https://icons8.com" width="18" height="18" /> Linux (via Wine)
If running the Windows `.exe` under Wine:
```bash
wine BlockPuzzle.exe --no-sandbox
```

### 🌐 Browser / Offline Fallback (Any Platform)
Download the source code ZIP, extract it, and double-click `index.html` to play directly in any modern web browser.

## Building From Source

```bash
npm install
npx electron .
```

## Credits & Attribution
* **Original Game:** [aaffffffffff123-lang/block-puzzle](https://github.com)
* **Desktop Packaging:** Packaged by Sunvalley24 using [Electron](https://electronjs.org)

## License
The Electron desktop wrapper and build scripts in this repository are licensed under the **MIT License** — feel free to fork or modify them as long as you include credit and the original license notice. Original game code and assets remain the property of their respective creator.
