<div align="center">

# Project Unstable Map

**The entire 1:1 Project Unstable world — rendered in full 3D right inside Minecraft.**  
Press **`J`** to explore 31 iconic builds across the Overworld, Nether, and End, set live in-world waypoints, and navigate without leaking a single base.

**Minecraft `1.21.11` to `26.4.1` · Fabric · 100% Optional · [Download Latest Release](https://github.com/ppie-png/project-unstable-map/releases/latest) · [Discord](https://discord.gg/3XNvgYCVTm)**

![Project Unstable 3D Map Overview](images/overview.png)

</div>

---

> **Optional Server Companion:** The map only unlocks while playing on the **Project Unstable** server. You can always join and play without installing it.

---

## Features

- **Full 3D World, Zero Base Leaks** — Covers the entire playable world up to the exact borders across the **Overworld**, **Nether** (cutaway roof), **End**, and a dedicated **Underground** layer (*Theo's Prison*). Never shows other players or newly loaded chunks.
- **Block-Accurate Exploration** — Terrain you visit yourself upgrades locally on your PC to block-level accuracy (saved in `project-unstable-map`). No Distant Horizons or Bobby needed.
- **31 Iconic Landmarks & Instant Search** — Click any banner or press **`F`** to search and smoothly fly the map camera straight there.
- **Zero-Lag In-World Waypoint** — Right-click anywhere to set a live 3D waypoint with automatic `1:8` Nether conversion and a smooth arrival banner above your hotbar. Renders every frame (Lunar Client HUD Caching compatible).
- **Streamer Mode** — Toggle **`My position: hidden`** (top right) to hide your player arrow, coordinates, and distances everywhere and always open the map centered on Spawn.
- **Tactile Map-Table Audio** — Custom cloth, wood, and tongue-drum sounds tuned to the same key, tied to Minecraft's **UI** volume slider and muteable in one click.

| Spawn Castle & City | Live In-World Waypoint |
| :---: | :---: |
| ![Spawn Castle in 3D](images/spawn.png) | ![In-World Waypoint](images/waypoint.png) |

---

## Install

You need **Minecraft `1.21.11`, `26.1`, `26.2`, `26.3` or `26.4`** (one file fits all of them) with an up-to-date **Fabric Loader (`0.20.1` or later)** and **[Fabric API](https://modrinth.com/mod/fabric-api)**.

1. Download `project-unstable-map-….jar` from the **[latest release](https://github.com/ppie-png/project-unstable-map/releases/latest)** *(or install via Modrinth)*.
2. Drop it into your `mods` folder and launch the game.

When installed from GitHub, the mod automatically checks for signed updates on startup and applies them on the next launch. *(The Modrinth build disables self-updating so Modrinth manages updates natively.)*

---

## Controls

| Action | Input |
| --- | --- |
| Open / Close Map | **`J`** *(rebindable)* or **`Esc`** |
| Move Map | **`W`** **`A`** **`S`** **`D`** *(your movement keys)* or **left-click & drag** |
| Rotate & Tilt | **Right-click & drag** |
| Zoom *(locked to cursor)* | **Mouse wheel** |
| Fly Camera to Landmark | **Click** a name or banner |
| Set / Remove Waypoint | **Right-click** terrain, banner, or waypoint cross |
| Search Landmarks | **`F`**, type a name → **`Enter`** |
| Previous / Next Build | **`←`** / **`→`** arrow keys |
| Jump Back to Yourself | Click **`You`** in the list |
| Audio & Streamer Mode | **Settings** *(top right)* |

---

## Security & Privacy

Every release ships with **`SECURITY.txt`**, listing the exact **SHA-256** checksum and every Java, Minecraft, and Fabric class used by the mod:

- **Zero Telemetry & Zero Account Access** — Never sends data about you, never reads your Minecraft account, and never launches external programs.
- **No Unfair Advantage** — Diamond and Netherite blocks in landmarks render as stone; secret areas like the Diamond Cave are omitted.
- **Encrypted Terrain Snapshot** — Map data is AES-128 encrypted (pure terrain height/color data, zero executable code) and unlocked automatically on join.
- **Signed GitHub Updates** — GitHub self-updates only accept files signed with our private key.

---

## Credits & Disclaimer

- Sounds: [elevenlabs.io](https://elevenlabs.io) *(non-commercial use)*
- Fan project. Not affiliated with the original Unstable SMP creators, Mojang, or Microsoft.
