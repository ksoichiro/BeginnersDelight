# Beginner's Delight

**A starter base mod for Minecraft beginners**

A multi-loader Minecraft mod that generates a small starter house at the world spawn point, helping new players survive their first night safely.

![Beginner's Delight Overview](docs/screenshots/featured-for-readme.png)

## Features

- **Starter House at Spawn**: Automatically generates a small shelter at the world spawn point on first world creation
- **Survival Essentials**: The house includes a bed, a chest or barrel with starter items (food, tools, torches), and lighting. Designs with more than one container fill the extra ones with supplies (coal, oak planks, torches, wheat seeds) instead of a duplicate starter kit
- **Multiple Variants**: Randomly selects from multiple house designs for variety
- **Data Pack Structure Pools**: Modpacks can add, remove, replace, and weight starter-house templates. See [the data pack structure pool guide](docs/datapack-structure-pools.md)
- **Modpack Integration**: Configure generation defaults, replace the starter-house pool, or override starter loot. See the [modpack integration guide](docs/modpack-integration.md)
- **Multiplayer Support**: All players spawn at the same location with the starter house
- **Safe Removal**: Uses only vanilla blocks, so the structure remains intact even after removing the mod
- **No Regeneration**: The house is generated only once and never duplicated
- **Per-World Toggle**: Turn the starter house off for a single world from the "Game Rules" screen while creating it, or later with `/gamerule beginnersdelight:generate_starter_house <true|false>`. New worlds default to on; set `[starter_house] auto_generate = false` in `config/beginnersdelight.toml` to make them default to off instead. Existing worlds are unaffected — an already-generated house is never removed, and enabling the rule later generates one on the next server start
- **Village Mode** (optional): Grow a village around the world spawn as players join — each new player gets their own house connected by dirt paths, with decoration buildings (well, shed, storehouse, farm) appearing as the village grows. Enable it in-game with `/beginnersdelight village enable`; players can respawn at their own house. Configurable via a `config/beginnersdelight.toml` file, reloadable in-game with `/beginnersdelight config reload`, or via an in-game settings screen on every supported loader and version — NeoForge's or Forge's mod-list "Config" button, ModMenu if installed on Fabric (MC 1.21.1+ only), or an unbound keybinding on any loader; the host player's edits apply immediately for singleplayer/LAN

## Supported Versions

| Minecraft | Mod Loader |
|-----------|-----------|
| 26.4.1 | Fabric Loader 0.20.0+ with Fabric API 0.170.1+26.4.1 |
| 26.4.1 | NeoForge 26.4.1.11-beta+ |
| 26.4 | Fabric Loader 0.20.0+ with Fabric API 0.169.4+26.4 |
| 26.4 | NeoForge 26.4.0.34-beta+ |
| 26.3 | Fabric Loader 0.18.4+ with Fabric API 0.160.6+26.3 |
| 26.3 | NeoForge 26.3.0.1-beta+ |
| 26.2 | Fabric Loader 0.18.4+ with Fabric API 0.154.2+26.2 |
| 26.2 | NeoForge 26.2.0.16-beta+ |
| 26.1.2 | Fabric Loader 0.18.4+ with Fabric API 0.154.2+26.1.2 |
| 26.1.2 | NeoForge 26.1.2.80+ |
| 26.1.1 | Fabric Loader 0.18.4+ with Fabric API 0.145.4+26.1.1 |
| 26.1.1 | NeoForge 26.1.1.15-beta+ |
| 26.1 | Fabric Loader 0.18.4+ with Fabric API 0.145.1+26.1 |
| 26.1 | NeoForge 26.1.0.19-beta+ |
| 1.21.11 | Fabric Loader 0.17.3+ with Fabric API 0.141.3+1.21.11 |
| 1.21.11 | NeoForge 21.11.37-beta+ |
| 1.21.11 | Forge 61.0.8+ |
| 1.21.10 | Fabric Loader 0.17.3+ with Fabric API 0.138.4+1.21.10 |
| 1.21.10 | NeoForge 21.10.64+ |
| 1.21.10 | Forge 60.1.8+ |
| 1.21.9 | Fabric Loader 0.17.3+ with Fabric API 0.134.1+1.21.9 |
| 1.21.9 | NeoForge 21.9.16-beta+ |
| 1.21.9 | Forge 59.0.5+ |
| 1.21.8 | Fabric Loader 0.17.3+ with Fabric API 0.136.1+1.21.8 |
| 1.21.8 | NeoForge 21.8.52+ |
| 1.21.8 | Forge 58.1.14+ |
| 1.21.7 | Fabric Loader 0.17.3+ with Fabric API 0.129.0+1.21.7 |
| 1.21.7 | NeoForge 21.7.2-beta+ |
| 1.21.7 | Forge 57.0.3+ |
| 1.21.6 | Fabric Loader 0.17.3+ with Fabric API 0.128.1+1.21.6 |
| 1.21.6 | NeoForge 21.6.20-beta+ |
| 1.21.6 | Forge 56.0.9+ |
| 1.21.5 | Fabric Loader 0.17.3+ with Fabric API 0.128.1+1.21.5 |
| 1.21.5 | NeoForge 21.5.96+ |
| 1.21.5 | Forge 55.1.0+ |
| 1.21.4 | Fabric Loader 0.17.3+ with Fabric API 0.119.4+1.21.4 |
| 1.21.4 | NeoForge 21.4.156+ |
| 1.21.4 | Forge 54.1.0+ |
| 1.21.3 | Fabric Loader 0.17.3+ with Fabric API 0.112.1+1.21.3 |
| 1.21.3 | NeoForge 21.3.95+ |
| 1.21.3 | Forge 53.1.7+ |
| 1.21.1 | Fabric Loader 0.17.3+ with Fabric API 0.116.7+1.21.1 |
| 1.21.1 | NeoForge 21.1.209+ |
| 1.21.1 | Forge 52.1.16+ |
| 1.20.1 | Fabric Loader 0.17.3+ with Fabric API 0.92.2+1.20.1 |
| 1.20.1 | Forge 47.4.0+ |
| 1.19.2 | Fabric Loader 0.17.3+ with Fabric API 0.77.0+1.19.2 |
| 1.19.2 | Forge 43.4.0+ |
| 1.18.2 | Fabric Loader 0.17.3+ with Fabric API 0.76.0+1.18.2 |
| 1.18.2 | Forge 40.2.0+ |
| 1.17.1 | Fabric Loader 0.17.3+ with Fabric API 0.46.1+1.17 |
| 1.17.1 | Forge 37.1.1+ |
| 1.16.5 | Fabric Loader 0.17.3+ with Fabric API 0.42.0+1.16 |
| 1.16.5 | Forge 36.2.34+ |

## Requirements

### For Players
- **Minecraft**: Java Edition 26.4.1, 26.4, 26.3, 26.2, 26.1.2, 26.1.1, 26.1, 1.21.11, 1.21.10, 1.21.9, 1.21.8, 1.21.7, 1.21.6, 1.21.5, 1.21.4, 1.21.3, 1.21.1, 1.20.1, 1.19.2, 1.18.2, 1.17.1, or 1.16.5
- **Mod Loader** (choose one for your Minecraft version):
  - **26.4.1**: Fabric Loader 0.20.0+ with Fabric API, OR NeoForge 26.4.1.11-beta+
  - **26.4**: Fabric Loader 0.20.0+ with Fabric API, OR NeoForge 26.4.0.34-beta+
  - **26.3**: Fabric Loader 0.18.4+ with Fabric API, OR NeoForge 26.3.0.1-beta+
  - **26.2**: Fabric Loader 0.18.4+ with Fabric API, OR NeoForge 26.2.0.16-beta+
  - **26.1.2**: Fabric Loader 0.18.4+ with Fabric API, OR NeoForge 26.1.2.80+
  - **26.1.1**: Fabric Loader 0.18.4+ with Fabric API, OR NeoForge 26.1.1.15-beta+
  - **26.1**: Fabric Loader 0.18.4+ with Fabric API, OR NeoForge 26.1.0.19-beta+
  - **1.21.11**: Fabric Loader 0.17.3+ with Fabric API, NeoForge 21.11.37-beta+, or Forge 61.0.8+
  - **1.21.10**: Fabric Loader 0.17.3+ with Fabric API, NeoForge 21.10.64+, or Forge 60.1.8+
  - **1.21.9**: Fabric Loader 0.17.3+ with Fabric API, NeoForge 21.9.16-beta+, or Forge 59.0.5+
  - **1.21.8**: Fabric Loader 0.17.3+ with Fabric API, NeoForge 21.8.52+, or Forge 58.1.14+
  - **1.21.7**: Fabric Loader 0.17.3+ with Fabric API, NeoForge 21.7.2-beta+, or Forge 57.0.3+
  - **1.21.6**: Fabric Loader 0.17.3+ with Fabric API, NeoForge 21.6.20-beta+, or Forge 56.0.9+
  - **1.21.5**: Fabric Loader 0.17.3+ with Fabric API, NeoForge 21.5.96+, or Forge 55.1.0+
  - **1.21.4**: Fabric Loader 0.17.3+ with Fabric API, NeoForge 21.4.156+, or Forge 54.1.0+
  - **1.21.3**: Fabric Loader 0.17.3+ with Fabric API, NeoForge 21.3.95+, or Forge 53.1.7+
  - **1.21.1**: Fabric Loader 0.17.3+ with Fabric API, NeoForge 21.1.209+, or Forge 52.1.16+
  - **1.20.1**: Fabric Loader 0.17.3+ with Fabric API, OR Forge 47.4.0+
  - **1.19.2**: Fabric Loader 0.17.3+ with Fabric API, OR Forge 43.4.0+
  - **1.18.2**: Fabric Loader 0.17.3+ with Fabric API, OR Forge 40.2.0+
  - **1.17.1**: Fabric Loader 0.17.3+ with Fabric API, OR Forge 37.1.1+
  - **1.16.5**: Fabric Loader 0.17.3+ with Fabric API, OR Forge 36.2.34+

### For Developers
- **Java Development Kit (JDK)**: 21 or higher to launch Gradle (MC 26.1+ builds run on JDK 25, auto-provisioned by the Gradle toolchain support)
- **IDE**: IntelliJ IDEA (recommended) or Eclipse

## Building from Source

```bash
git clone https://github.com/ksoichiro/BeginnersDelight.git
cd BeginnersDelight
./gradlew build
```

**Build for a specific version**:
```bash
./gradlew build -Ptarget_mc_version=1.20.1
```

**Output Files** (26.4.1, default):
- `fabric/26.4.1/build/libs/beginnersdelight-<version>+26.4.1-fabric.jar` - Fabric loader JAR
- `neoforge/26.4.1/build/libs/beginnersdelight-<version>+26.4.1-neoforge.jar` - NeoForge loader JAR

**Output Files** (1.20.1):
- `fabric/1.20.1/build/libs/beginnersdelight-<version>+1.20.1-fabric.jar` - Fabric loader JAR
- `forge/1.20.1/build/libs/beginnersdelight-<version>+1.20.1-forge.jar` - Forge loader JAR

**Output Files** (1.21.1):
- `fabric/1.21.1/build/libs/beginnersdelight-<version>+1.21.1-fabric.jar` - Fabric loader JAR
- `neoforge/1.21.1/build/libs/beginnersdelight-<version>+1.21.1-neoforge.jar` - NeoForge loader JAR
- `forge/1.21.1/build/libs/beginnersdelight-<version>+1.21.1-forge.jar` - Forge loader JAR

## Development Setup

### Import to IDE

#### IntelliJ IDEA (Recommended)
1. Open IntelliJ IDEA
2. File → Open → Select `build.gradle` in project root
3. Choose "Open as Project"
4. Wait for Gradle sync to complete

### Run in Development Environment

```bash
# Fabric client (26.4.1)
./gradlew :fabric:runClient

# NeoForge client (26.4.1)
./gradlew :neoforge:runClient

# Fabric client (26.4)
./gradlew :fabric:runClient -Ptarget_mc_version=26.4

# NeoForge client (26.4)
./gradlew :neoforge:runClient -Ptarget_mc_version=26.4

# Fabric client (26.3)
./gradlew :fabric:runClient -Ptarget_mc_version=26.3

# NeoForge client (26.3)
./gradlew :neoforge:runClient -Ptarget_mc_version=26.3

# Fabric client (26.2)
./gradlew :fabric:runClient -Ptarget_mc_version=26.2

# NeoForge client (26.2)
./gradlew :neoforge:runClient -Ptarget_mc_version=26.2

# Fabric client (26.1.2)
./gradlew :fabric:runClient -Ptarget_mc_version=26.1.2

# NeoForge client (26.1.2)
./gradlew :neoforge:runClient -Ptarget_mc_version=26.1.2

# Fabric client (26.1.1)
./gradlew :fabric:runClient -Ptarget_mc_version=26.1.1

# NeoForge client (26.1.1)
./gradlew :neoforge:runClient -Ptarget_mc_version=26.1.1

# Fabric client (26.1)
./gradlew :fabric:runClient -Ptarget_mc_version=26.1

# NeoForge client (26.1)
./gradlew :neoforge:runClient -Ptarget_mc_version=26.1

# Fabric client (1.21.11)
./gradlew :fabric:runClient -Ptarget_mc_version=1.21.11

# NeoForge client (1.21.11)
./gradlew :neoforge:runClient -Ptarget_mc_version=1.21.11

# Fabric client (1.21.10)
./gradlew :fabric:runClient -Ptarget_mc_version=1.21.10

# NeoForge client (1.21.10)
./gradlew :neoforge:runClient -Ptarget_mc_version=1.21.10

# Fabric client (1.21.9)
./gradlew :fabric:runClient -Ptarget_mc_version=1.21.9

# NeoForge client (1.21.9)
./gradlew :neoforge:runClient -Ptarget_mc_version=1.21.9

# Fabric client (1.21.8)
./gradlew :fabric:runClient -Ptarget_mc_version=1.21.8

# NeoForge client (1.21.8)
./gradlew :neoforge:runClient -Ptarget_mc_version=1.21.8

# Fabric client (1.21.7)
./gradlew :fabric:runClient -Ptarget_mc_version=1.21.7

# NeoForge client (1.21.7)
./gradlew :neoforge:runClient -Ptarget_mc_version=1.21.7

# Fabric client (1.21.6)
./gradlew :fabric:runClient -Ptarget_mc_version=1.21.6

# NeoForge client (1.21.6)
./gradlew :neoforge:runClient -Ptarget_mc_version=1.21.6

# Fabric client (1.21.5)
./gradlew :fabric:runClient -Ptarget_mc_version=1.21.5

# NeoForge client (1.21.5)
./gradlew :neoforge:runClient -Ptarget_mc_version=1.21.5

# Fabric client (1.21.4)
./gradlew :fabric:runClient -Ptarget_mc_version=1.21.4

# NeoForge client (1.21.4)
./gradlew :neoforge:runClient -Ptarget_mc_version=1.21.4

# Fabric client (1.21.3)
./gradlew :fabric:runClient -Ptarget_mc_version=1.21.3

# NeoForge client (1.21.3)
./gradlew :neoforge:runClient -Ptarget_mc_version=1.21.3

# Fabric client (1.21.1)
./gradlew :fabric:runClient -Ptarget_mc_version=1.21.1

# NeoForge client (1.21.1)
./gradlew :neoforge:runClient -Ptarget_mc_version=1.21.1

# Forge client (1.21.1)
./gradlew :forge:runClient -Ptarget_mc_version=1.21.1

# Fabric client (1.20.1)
./gradlew :fabric:runClient -Ptarget_mc_version=1.20.1

# Forge client (1.20.1)
./gradlew :forge:runClient -Ptarget_mc_version=1.20.1

# Fabric client (1.19.2)
./gradlew :fabric:runClient -Ptarget_mc_version=1.19.2

# Forge client (1.19.2)
./gradlew :forge:runClient -Ptarget_mc_version=1.19.2

# Fabric client (1.18.2)
./gradlew :fabric:runClient -Ptarget_mc_version=1.18.2

# Forge client (1.18.2)
./gradlew :forge:runClient -Ptarget_mc_version=1.18.2

# Fabric client (1.17.1)
./gradlew :fabric:runClient -Ptarget_mc_version=1.17.1

# Forge client (1.17.1)
./gradlew :forge:runClient -Ptarget_mc_version=1.17.1

# Fabric client (1.16.5)
./gradlew :fabric:runClient -Ptarget_mc_version=1.16.5

# Forge client (1.16.5)
./gradlew :forge:runClient -Ptarget_mc_version=1.16.5
```

## Installation

### For Minecraft 26.4.1

#### Fabric
1. Install Minecraft 26.4.1
2. Install Fabric Loader 0.20.0+
3. Download and install Fabric API 0.170.1+26.4.1
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 26.4.1
2. Install NeoForge 26.4.1.11-beta+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 26.4

#### Fabric
1. Install Minecraft 26.4
2. Install Fabric Loader 0.20.0+
3. Download and install Fabric API 0.169.4+26.4
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 26.4
2. Install NeoForge 26.4.0.34-beta+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 26.3

#### Fabric
1. Install Minecraft 26.3
2. Install Fabric Loader 0.18.4+
3. Download and install Fabric API 0.160.6+26.3
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 26.3
2. Install NeoForge 26.3.0.1-beta+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 26.2

#### Fabric
1. Install Minecraft 26.2
2. Install Fabric Loader 0.18.4+
3. Download and install Fabric API 0.154.2+26.2
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 26.2
2. Install NeoForge 26.2.0.16-beta+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 26.1.2

#### Fabric
1. Install Minecraft 26.1.2
2. Install Fabric Loader 0.18.4+
3. Download and install Fabric API 0.154.2+26.1.2
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 26.1.2
2. Install NeoForge 26.1.2.80+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 26.1.1

#### Fabric
1. Install Minecraft 26.1.1
2. Install Fabric Loader 0.18.4+
3. Download and install Fabric API 0.145.4+26.1.1
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 26.1.1
2. Install NeoForge 26.1.1.15-beta+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 26.1

#### Fabric
1. Install Minecraft 26.1
2. Install Fabric Loader 0.18.4+
3. Download and install Fabric API 0.145.1+26.1
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 26.1
2. Install NeoForge 26.1.0.19-beta+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 1.21.11

#### Fabric
1. Install Minecraft 1.21.11
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.141.3+1.21.11
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 1.21.11
2. Install NeoForge 21.11.37-beta+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 1.21.10

#### Fabric
1. Install Minecraft 1.21.10
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.138.4+1.21.10
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 1.21.10
2. Install NeoForge 21.10.64+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 1.21.9

#### Fabric
1. Install Minecraft 1.21.9
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.134.1+1.21.9
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 1.21.9
2. Install NeoForge 21.9.16-beta+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 1.21.8

#### Fabric
1. Install Minecraft 1.21.8
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.136.1+1.21.8
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 1.21.8
2. Install NeoForge 21.8.52+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 1.21.7

#### Fabric
1. Install Minecraft 1.21.7
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.129.0+1.21.7
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 1.21.7
2. Install NeoForge 21.7.2-beta+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 1.21.6

#### Fabric
1. Install Minecraft 1.21.6
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.128.1+1.21.6
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 1.21.6
2. Install NeoForge 21.6.20-beta+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 1.21.5

#### Fabric
1. Install Minecraft 1.21.5
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.128.1+1.21.5
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 1.21.5
2. Install NeoForge 21.5.96+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 1.21.4

#### Fabric
1. Install Minecraft 1.21.4
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.119.4+1.21.4
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 1.21.4
2. Install NeoForge 21.4.156+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 1.21.3

#### Fabric
1. Install Minecraft 1.21.3
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.112.1+1.21.3
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 1.21.3
2. Install NeoForge 21.3.95+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

### For Minecraft 1.21.1

#### Fabric
1. Install Minecraft 1.21.1
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.116.7+1.21.1
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### NeoForge
1. Install Minecraft 1.21.1
2. Install NeoForge 21.1.209+
3. Copy the NeoForge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with NeoForge profile

#### Forge
1. Install Minecraft 1.21.1
2. Install Forge 52.1.16+
3. Copy the Forge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with Forge profile

### For Minecraft 1.20.1

#### Fabric
1. Install Minecraft 1.20.1
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.92.2+1.20.1
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### Forge
1. Install Minecraft 1.20.1
2. Install Forge 47.4.0+
3. Copy the Forge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with Forge profile

### For Minecraft 1.19.2

#### Fabric
1. Install Minecraft 1.19.2
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.77.0+1.19.2
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### Forge
1. Install Minecraft 1.19.2
2. Install Forge 43.4.0+
3. Copy the Forge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with Forge profile

### For Minecraft 1.18.2

#### Fabric
1. Install Minecraft 1.18.2
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.76.0+1.18.2
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### Forge
1. Install Minecraft 1.18.2
2. Install Forge 40.2.0+
3. Copy the Forge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with Forge profile

### For Minecraft 1.17.1

#### Fabric
1. Install Minecraft 1.17.1
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.46.1+1.17
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### Forge
1. Install Minecraft 1.17.1
2. Install Forge 37.1.1+
3. Copy the Forge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with Forge profile

### For Minecraft 1.16.5

#### Fabric
1. Install Minecraft 1.16.5
2. Install Fabric Loader 0.17.3+
3. Download and install Fabric API 0.42.0+1.16
4. Copy the Fabric JAR to `.minecraft/mods/` folder
5. Launch Minecraft with Fabric profile

#### Forge
1. Install Minecraft 1.16.5
2. Install Forge 36.2.34+
3. Copy the Forge JAR to `.minecraft/mods/` folder
4. Launch Minecraft with Forge profile

## Project Structure

```
BeginnersDelight/
├── common/
│   ├── shared/              # Version-agnostic reference sources (not a Gradle subproject; not built)
│   ├── 26.4.1/              # Common module for MC 26.4.1
│   │   └── src/main/
│   │       ├── java/com/beginnersdelight/
│   │       │   ├── BeginnersDelight.java    # Common entry point
│   │       │   ├── worldgen/                # Structure generation logic
│   │       │   └── registry/                # Registry management
│   │       └── resources/
│   │           └── data/beginnersdelight/   # Structures, loot tables
│   ├── 26.4/ ... 1.16.5/    # Version-specific common modules
├── fabric/
│   ├── base/                # Shared Fabric sources
│   ├── 26.4.1/ ... 1.16.5/  # Version-specific Fabric subprojects
├── neoforge/
│   ├── base/                # Shared NeoForge sources
│   ├── 26.4.1/ ... 1.21.1/  # Version-specific NeoForge subprojects
├── forge/
│   ├── base/                # Shared Forge sources
│   ├── 1.21.1/ ... 1.16.5/ # Version-specific Forge subprojects
├── props/                   # Version-specific properties
├── build.gradle             # Root build configuration (Groovy DSL)
├── settings.gradle          # Multi-module settings
└── gradle.properties        # Version configuration
```

## Technical Notes

- **Build DSL**: Groovy DSL (for Architectury Loom compatibility)
- **Mappings**: Mojang mappings (official Minecraft class names); MC 26.1+ is unobfuscated and uses no mappings
- **Shadow Plugin**: Bundles common module into loader-specific JARs
- **Structure Files**: NBT format, placed in `common/1.21.1/src/main/resources/data/beginnersdelight/structure/`
- **Persistence**: Uses `SavedData` to prevent structure regeneration across server restarts

## Compatibility

Beginner's Delight changes the world spawn area only when it places a starter house or a Village Mode building. It uses vanilla blocks and items, and does not add a runtime dependency beyond Fabric API on Fabric.

For a modpack that also changes spawn handling, terrain, structures, or world generation, test a new world with the complete pack before release. Use the [modpack integration guide](docs/modpack-integration.md) to disable the starter house, choose it per world, or replace its templates. Existing placed structures are not changed by a configuration or data pack update.

## License

This project is licensed under the **GNU Lesser General Public License v3.0 (LGPL-3.0)**.

Copyright (C) 2025 Soichiro Kashima

See the [COPYING](COPYING) and [COPYING.LESSER](COPYING.LESSER) files for full license text.

## Credits

- Built with [Architectury Loom](https://github.com/architectury/architectury-loom)

## Support

For issues, feature requests, or questions:
- Open an issue on [GitHub Issues](https://github.com/ksoichiro/BeginnersDelight/issues)

---

**Developed for Minecraft Java Edition 26.4.1 / 26.4 / 26.3 / 26.2 / 26.1.2 / 26.1.1 / 26.1 / 1.21.11 / 1.21.10 / 1.21.9 / 1.21.8 / 1.21.7 / 1.21.6 / 1.21.5 / 1.21.4 / 1.21.3 / 1.21.1 / 1.20.1 / 1.19.2 / 1.18.2 / 1.17.1 / 1.16.5**
