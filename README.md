# DragonsDogma2

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0891b2?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-65a30d?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-ea580c?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-16a34a?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

**DragonsDogma2** is a community‑driven, open‑source framework that extends the gameplay experience of *Dragon’s Dogma: Dark Arisen* by providing advanced scripting capabilities, custom content integration, and comprehensive mod support.
The project is built on a modular architecture, allowing developers of all skill levels to contribute, experiment, and create unique gameplay enhancements—everything from new quests and AI behaviors to UI tweaks and performance optimizations.

This repository is intended for modders, hobby developers, and enthusiasts who want to explore the inner workings of *Dragon’s Dogma: Dark Arisen* and bring fresh ideas to the game. Whether you are a seasoned mod creator or just beginning, the documentation below will guide you through setup, configuration, usage, troubleshooting, and frequently asked questions.

---

## 📚 Overview

*DragonsDogma2* is a **modding framework** that offers:

- A **runtime environment** that injects custom scripts into the game’s engine without altering the original binaries.
- **API bindings** to expose native game functions, data structures, and events to user scripts.
- A **mod loader** that automatically scans, validates, and loads third‑party mods from a dedicated folder.
- **Debugging utilities** such as logging, stack traces, and memory snapshots to help developers identify and resolve issues.
- **Extensive documentation** and a growing community of contributors who share tutorials, sample mods, and best practices.

The framework is intentionally lightweight: it injects a single DLL into the game process, then delegates all heavy lifting to Lua scripts. This design ensures that the core game remains stable while giving modders the flexibility to change almost any aspect of the gameplay.

---

## 🚀 Key Features

- **Scriptable Game Engine** – Use Lua to modify NPC behaviors, quests, item properties, and more.
- **Mod Loader** – Organize mods in `Mods/` with a simple JSON manifest. The loader resolves dependencies, checks signatures, and loads them in order.
- **Event System** – Hook into in‑game events (e.g., `OnPlayerEnterArea`, `OnEnemyDefeated`) and run custom logic.
- **Dynamic Asset Replacement** – Swap textures, models, and audio files at runtime without re‑installing the game.
- **Performance Profiling** – Built‑in profiler tracks CPU usage per mod and per script, helping you keep frame rates high.
- **Cross‑Platform Support** – Works on Windows (64‑bit) with the official *Dragon’s Dogma: Dark Arisen* installation.
- **Extensive API** – Expose core game objects (`Player`, `Enemy`, `Item`, `World`) to Lua, along with helper functions for math, string manipulation, and data serialization.
- **Community Library** – A curated set of reusable libraries for common tasks (e.g., pathfinding, UI overlays, quest management).
- **Versioning & Updates** – The framework is versioned independently of the game, ensuring that new releases of *Dragon’s Dogma* are supported without breaking existing mods.
- **Secure Mod Validation** – Optional cryptographic signatures verify mod integrity, protecting users from accidental corruption.
- **Documentation & Tutorials** – Step‑by‑step guides on creating a mod, writing scripts, and using the debugger.

---

## 🛠️ Configuration

### 1. Install the Framework

1. Download the latest release from the *Releases* section.
2. Extract the contents to a folder of your choice (e.g., `C:\Mods\DragonsDogma2`).
3. Copy the `DragonsDogma2.dll` to the game's installation directory (`C:\Program Files (x86)\Steam\steamapps\common\Dragon’s Dogma: Dark Arisen\`).

> **Tip:** Keep the DLL in the root directory; the launcher will automatically load it when the game starts.

### 2. Set Up Mod Folder

Create a `Mods` folder inside the framework directory:

```
C:\Mods\DragonsDogma2\Mods\
```

Every mod should reside in its own sub‑folder and contain a `manifest.json` file that describes its metadata:

```json
{
 "name": "Epic Quest Pack",
 "version": "1.0.0",
 "author": "Jane Doe",
 "description": "Adds new quests and characters.",
 "dependencies": [],
 "scripts": [
    "scripts/main.lua"
 ],
 "assets": {
    "models": ["models/hero.obj"],
    "textures": ["textures/hero.png"]
 }
}
```

### 3. Configure Logging

Edit `config.json` in the framework root to adjust logging verbosity:

```json
{
 "logLevel": "info", // options: debug, info, warning, error
 "logFile": "logs/dragonsdogma2.log",
 "maxFileSizeMB": 10
}
```

The log file records all events, script errors, and profiling data, making debugging straightforward.

### 4. Optional Security Settings

If you wish to enable signature verification for mods, add the following to `config.json`:

```json
{
 "enableSignatureVerification": true,
 "publicKey": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkq...\n-----END PUBLIC KEY-----"
}
```

Only mods signed with the corresponding private key will load, ensuring that the mod content has not been tampered with.

---

## 📖 Usage Steps

Below is a step‑by‑step guide to getting your first mod running.

### Step 1: Create a Mod Folder

```bash
mkdir C:\Mods\DragonsDogma2\Mods\MyFirstMod
cd C:\Mods\DragonsDogma2\Mods\MyFirstMod
```

### Step 2: Write the Manifest

Create `manifest.json` with minimal fields:

```json
{
 "name": "MyFirstMod",
 "version": "0.1.0",
 "author": "YourName",
 "description": "Hello, world!",
 "scripts": ["scripts/hello.lua"]
}
```

### Step 3: Add a Script

Create the directory `scripts` and add `hello.lua`:

```lua
-- hello.lua
local function greet()
    print("[MyFirstMod] Hello from DragonsDogma2!")
end

-- Register the function to run when the game starts
dragonsdogma.registerEvent("OnGameStart", greet)
```

The `dragonsdogma` global is provided by the framework and exposes the event registration API.

### Step 4: Launch the Game

1. Start *Dragon’s Dogma: Dark Arisen* normally.
2. The framework will load `DragonsDogma2.dll`, read the `Mods` folder, and execute `hello.lua`.
3. Check the console or the log file for the greeting message.

### Step 5: Debugging

If the script does not run:

- Open `logs/dragonsdogma2.log` to see error messages.
- Ensure that the file paths in the manifest match the actual locations.
- Verify that the Lua syntax is correct (the framework uses Lua 5.4).
- Use `dragonsdogma.debugPrint("message")` to output custom messages from scripts.

### Step 6: Advanced Features

Once you are comfortable with the basics, explore:

- **Custom UI Elements** – Use the `dragonsdogma.ui` module to create overlays.
- **Quest System** – Hook into `OnQuestStart` and `OnQuestComplete`.
- **Dynamic Asset Replacement** – Place new textures in `assets/textures/` and reference them via `dragonsdogma.asset.loadTexture("mytexture.png")`.
- **Performance Profiling** – Run `dragonsdogma.profile.start()` in your script to measure execution time.

---

## 🛠️ Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Game crashes on launch | DLL conflict or incompatible framework version | Ensure `DragonsDogma2.dll` matches your game version. Remove any other mod loaders. |
| Mods not loading | Wrong folder structure or manifest error | Verify `Mods/YourMod/manifest.json` exists and contains valid JSON. |
| Script errors | Syntax mistake or missing API call | Check the log file for stack traces. Use the online Lua reference included in the docs. |
| Performance drop | Heavy scripts or infinite loops | Profile the script with `dragonsdogma.profile`. Optimize loops, limit update frequency. |
| Asset replacement not visible | Asset path incorrect or caching issue | Clear the game cache (`C:\Users\<User>\AppData\Local\Dragon’s Dogma\Cache`) and restart. |

**Common pitfalls**:

- **Case sensitivity** – Windows is case‑insensitive, but the framework treats file names case‑sensitively when loading assets. Keep names consistent.
- **Script execution order** – If two mods modify the same object, the order is determined by the alphabetical order of the mod folder names. Use the `dependencies` field in the manifest to enforce order.
- **Memory leaks** – Lua tables that are never released can accumulate. Use `collectgarbage()` in your scripts when you’re done with large data structures.

---
