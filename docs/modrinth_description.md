# Beginner's Delight - Modrinth Description

---

## 🏠 Beginner's Delight - A Safe Start for New Adventurers

**Survive your first night with a ready-made starter base!**

Beginner's Delight automatically generates a small starter house at the world spawn point, giving new players a safe shelter with essential supplies to begin their Minecraft adventure.

---

## ✨ Features

### 🏡 Starter House at Spawn
- **Automatic Generation**: A small wooden house appears at the world spawn point when a new world is created
- **Survival Essentials**: Includes a bed, a chest or barrel with starter items, and torch lighting
- **Multiple Designs**: Randomly selects from several house variants for variety
- **Terrain Adaptive**: Placement adjusts to the local terrain surface

### 🧩 Data Pack Structure Pools
- **Modpack-friendly templates**: Add, remove, replace, and weight starter-house templates with a data pack
- **Loot control per template**: Preserve the containers authored in a structure NBT, or opt into Beginner's Delight starter loot for otherwise empty containers
- **Village Mode included**: The same pool is used for Village Mode player houses
- **Guide and examples**: See the [data pack structure pool guide](https://github.com/ksoichiro/BeginnersDelight/blob/main/docs/datapack-structure-pools.md)

### 📦 Starter Supplies
The starter container — a chest, or a barrel in the one design that has no chest — contains helpful items for early game:
- Food (bread, apples)
- Basic wooden tools
- Torches for lighting

Some house designs come with more than one chest or barrel. Only one of them holds the starter items above; the others are filled with extra supplies: coal, oak planks, torches, and wheat seeds.

### 🎮 Multiplayer Ready
- Works on both singleplayer and multiplayer servers
- All players spawn at the same location near the starter house
- The house is generated only once — no duplicates

### 🏘️ Village Mode (Optional)
- **Grows as players join**: Enable with `/beginnersdelight village enable` and a village forms around the world spawn
- **A house per player**: Each new player gets their own house, connected to the village by dirt paths
- **Decoration buildings**: Wells, sheds, storehouses, and farms appear as the village grows
- **Respawn at home**: Players can respawn at their own house
- **Configurable**: Adjust plot size, path generation, and respawn behavior in a `config/beginnersdelight.toml` file, reloadable in-game with `/beginnersdelight config reload`, or via an in-game settings screen on every supported loader and version — NeoForge's or Forge's mod-list "Config" button, ModMenu if installed on Fabric (MC 1.21.1+ only), or an unbound keybinding on any loader; the host player's edits apply immediately for singleplayer/LAN

### 🎚️ Per-World Toggle
- **Choose per world**: Uncheck `beginnersdelight:generate_starter_house` in the "Game Rules" screen while creating a world to skip the starter house for that world only
- **Change it later**: `/gamerule beginnersdelight:generate_starter_house <true|false>`
- **Pick your default**: New worlds default to on; set `[starter_house] auto_generate = false` in `config/beginnersdelight.toml` to make them default to off
- **Existing worlds are safe**: A house that has already been generated is never removed, and turning the rule on later generates one on the next server start

### 🔧 Safe to Remove
- Built entirely with vanilla blocks (oak wood, cobblestone, etc.)
- The structure remains intact even after removing the mod
- No custom blocks or items that would cause issues

---

## 📖 How It Works

1. **Create a New World**: Start a new world with the mod installed
2. **Spawn Safely**: You'll spawn next to a small house with supplies
3. **Get Started**: Open the chest for starter items and sleep in the bed to set your spawn
4. **Adventure Awaits**: Head out to explore with a safe base to return to!

---

## 🛠️ Technical Details

### Multi-Loader & Multi-Version Support
This mod supports **multiple Minecraft versions and mod loaders**!
- **26.4.1**: Fabric and NeoForge
- **26.4**: Fabric and NeoForge
- **26.3**: Fabric and NeoForge
- **26.2**: Fabric and NeoForge
- **26.1.2**: Fabric and NeoForge
- **26.1.1**: Fabric and NeoForge
- **26.1**: Fabric and NeoForge
- **1.21.11**: Fabric, NeoForge, and Forge
- **1.21.10**: Fabric, NeoForge, and Forge
- **1.21.9**: Fabric, NeoForge, and Forge
- **1.21.8**: Fabric, NeoForge, and Forge
- **1.21.7**: Fabric, NeoForge, and Forge
- **1.21.6**: Fabric, NeoForge, and Forge
- **1.21.5**: Fabric, NeoForge, and Forge
- **1.21.4**: Fabric, NeoForge, and Forge
- **1.21.3**: Fabric, NeoForge, and Forge
- **1.21.1**: Fabric, NeoForge, and Forge
- **1.20.1**: Fabric and Forge
- **1.19.2**: Fabric and Forge
- **1.18.2**: Fabric and Forge
- **1.17.1**: Fabric and Forge
- **1.16.5**: Fabric and Forge
- Download the correct version for your Minecraft version and mod loader
- Shared codebase ensures consistent experience across versions and loaders

### Requirements

#### Minecraft 26.4.1
- **Mod Loader**:
  - Fabric Loader 0.20.0+ with Fabric API 0.170.1+26.4.1, OR
  - NeoForge 26.4.1.11-beta+

#### Minecraft 26.4
- **Mod Loader**:
  - Fabric Loader 0.20.0+ with Fabric API 0.169.4+26.4, OR
  - NeoForge 26.4.0.34-beta+

#### Minecraft 26.3
- **Mod Loader**:
  - Fabric Loader 0.18.4+ with Fabric API 0.160.6+26.3, OR
  - NeoForge 26.3.0.1-beta+

#### Minecraft 26.2
- **Mod Loader**:
  - Fabric Loader 0.18.4+ with Fabric API 0.154.2+26.2, OR
  - NeoForge 26.2.0.16-beta+

#### Minecraft 26.1.2
- **Mod Loader**:
  - Fabric Loader 0.18.4+ with Fabric API 0.154.2+26.1.2, OR
  - NeoForge 26.1.2.80+

#### Minecraft 26.1.1
- **Mod Loader**:
  - Fabric Loader 0.18.4+ with Fabric API 0.145.4+26.1.1, OR
  - NeoForge 26.1.1.15-beta+

#### Minecraft 26.1
- **Mod Loader**:
  - Fabric Loader 0.18.4+ with Fabric API 0.145.1+26.1, OR
  - NeoForge 26.1.0.19-beta+

#### Minecraft 1.21.11
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.141.3+1.21.11, OR
  - NeoForge 21.11.37-beta+, OR
  - Forge 61.0.8+

#### Minecraft 1.21.10
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.138.4+1.21.10, OR
  - NeoForge 21.10.64+, OR
  - Forge 60.1.8+

#### Minecraft 1.21.9
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.134.1+1.21.9, OR
  - NeoForge 21.9.16-beta+, OR
  - Forge 59.0.5+

#### Minecraft 1.21.8
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.136.1+1.21.8, OR
  - NeoForge 21.8.52+, OR
  - Forge 58.1.14+

#### Minecraft 1.21.7
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.129.0+1.21.7, OR
  - NeoForge 21.7.2-beta+, OR
  - Forge 57.0.3+

#### Minecraft 1.21.6
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.128.1+1.21.6, OR
  - NeoForge 21.6.20-beta+, OR
  - Forge 56.0.9+

#### Minecraft 1.21.5
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.128.1+1.21.5, OR
  - NeoForge 21.5.96+, OR
  - Forge 55.1.0+

#### Minecraft 1.21.4
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.119.4+1.21.4, OR
  - NeoForge 21.4.156+, OR
  - Forge 54.1.0+

#### Minecraft 1.21.3
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.112.1+1.21.3, OR
  - NeoForge 21.3.95+, OR
  - Forge 53.1.7+

#### Minecraft 1.21.1
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.116.7+1.21.1, OR
  - NeoForge 21.1.209+, OR
  - Forge 52.1.16+

#### Minecraft 1.20.1
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.92.2+1.20.1, OR
  - Forge 47.4.0+

#### Minecraft 1.19.2
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.77.0+1.19.2, OR
  - Forge 43.4.0+

#### Minecraft 1.18.2
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.76.0+1.18.2, OR
  - Forge 40.2.0+

#### Minecraft 1.17.1
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.46.1+1.17, OR
  - Forge 37.1.1+

#### Minecraft 1.16.5
- **Mod Loader**:
  - Fabric Loader 0.17.3+ with Fabric API 0.42.0+1.16, OR
  - Forge 36.2.34+

### Compatibility
- Works alongside other world generation mods
- Compatible with performance mods (Sodium, Starlight, etc.)
- No conflicts with other mods — uses only vanilla blocks

---

## 🐛 Bug Reports & Suggestions

Found a bug or have a suggestion? Report it on our [GitHub Issues](https://github.com/ksoichiro/BeginnersDelight/issues) page!

---

## 📷 Screenshots

Check out the **Gallery** above for screenshots showcasing:
- The starter house at world spawn
- Interior with bed, chest, and lighting
- Different house variants

---

## 🤝 Credits

- Built with [Architectury Loom](https://github.com/architectury/architectury-loom)

---

## 📜 License & Permissions

**License**: LGPL-3.0 - Copyright (C) 2025 Soichiro Kashima

**Source Code**: Available on [GitHub](https://github.com/ksoichiro/BeginnersDelight)

**Freedom to Use**: ✅ Free to use, modify, and redistribute under LGPL-3.0 terms

**Modpack Inclusion**: ✅ Allowed - You may include this mod in modpacks

**Redistribution**: ✅ Allowed - You may redistribute this mod (must remain LGPL-3.0)

---

## 🔗 Links

- **GitHub Repository**: [https://github.com/ksoichiro/BeginnersDelight](https://github.com/ksoichiro/BeginnersDelight)
- **CurseForge**: [https://www.curseforge.com/projects/1449883](https://www.curseforge.com/projects/1449883)

---

**Developed for Minecraft Java Edition 26.4.1 / 26.4 / 26.3 / 26.2 / 26.1.2 / 26.1.1 / 26.1 / 1.21.11 / 1.21.10 / 1.21.9 / 1.21.8 / 1.21.7 / 1.21.6 / 1.21.5 / 1.21.4 / 1.21.3 / 1.21.1 / 1.20.1 / 1.19.2 / 1.18.2 / 1.17.1 / 1.16.5**

A safe start for every adventure. 🏠
