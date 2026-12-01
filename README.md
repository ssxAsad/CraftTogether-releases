# CraftTogether — Official Releases

**CraftTogether** is a modern, high-performance Minecraft server manager and host for Windows & macOS, built for effortless multiplayer with friends.

> 👉 **[Download Latest Release](https://github.com/ssxAsad/CraftTogether-releases/releases/latest)**

---

## Downloads

| Platform | File | Notes |
| :--- | :--- | :--- |
| **Windows (Installer)** | `CraftTogether Setup <version>.exe` | Recommended for most Windows 10/11 (64-bit) users |
| **Windows (Portable)** | `CraftTogether-Portable-<version>.exe` | Run directly without installing |
| **macOS (Apple Silicon)** | `CraftTogether-macOS-arm64-<version>.dmg` | M1 / M2 / M3 / M4 Macs |
| **macOS (Intel)** | `CraftTogether-macOS-x64-<version>.dmg` | Intel-based Macs |

---

## Key Features

- **Server Engines:** PaperMC, PurpurMC, Forge (`1.12.2+`), NeoForge (`1.20.1+`), Fabric, and Vanilla Mojang.
- **Multi-Version Java & Auto-Selection:** Supports Java `8`, `11`, `16`, `17`, `21`, and `25` with automatic version matching and portable OpenJDK downloads.
- **Smart RAM Management:** Decimal RAM allocation (e.g., `3.5 GB`) with automatic host memory protection and Aikar's G1GC JVM optimization.
- **Plugins & Mods:** 1-click plugin catalog, Spiget search, custom `.jar`/`.zip` plugin import (Paper/Purpur), and `.zip`/`.jar` modpack upload (Forge/NeoForge/Fabric).
- **Bedrock Cross-Play:** 1-click GeyserMC + Floodgate setup so mobile, console, and Bedrock players can join your Java server.
- **Zero-Hassle Multiplayer:** Built-in PlayIt.gg tunnel support, UPnP port forwarding, and LAN discovery.

---

## Quick Installation

### Windows
1. Download `CraftTogether Setup <version>.exe` (or `CraftTogether-Portable-<version>.exe`) from the [Releases page](https://github.com/ssxAsad/CraftTogether-releases/releases/latest).
2. Run the installer or portable executable and choose your Light/Dark theme and server workspace folder.

### macOS (Unsigned Test Build)
1. Open the `.dmg` matching your Mac (`arm64` for Apple Silicon or `x64` for Intel) and drag **CraftTogether** into **Applications**.
2. Run this once in **Terminal** before opening:
   ```bash
   xattr -cr /Applications/CraftTogether.app
   ```
3. Launch **CraftTogether** — Java runtimes and PlayIt.gg download automatically into your chosen workspace folder.

---

> This repository hosts official compiled releases and release notes for CraftTogether.
