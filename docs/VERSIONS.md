# Supported versions

The current Forge version is `0.4.0.2604001`: Minecraft 26.4, Forge `[67.0.8,68)`, Java 25, Iron Age Furniture `[0.4.0.2604001,0.5)`, BOP `[26.3.0.0.31,26.4)`, GlitchCore `[26.3.0.0.6,26.4)` and TerraBlender `[26.3.0.0.10,26.4)`. Use the published Forge 26.4 files of every dependency.

Choose the add-on release that matches both your Minecraft version and mod loader. Forge and NeoForge use separate files but preserve the same furniture identities in saved worlds.

| Add-on version | Minecraft | Mod loader | Iron Age Furniture | Biomes O' Plenty |
|---|---|---|---|---|
| `0.4.0.2604001` | `26.4` | Forge `[67.0.8,68)` | `0.4.0.2604001` and later `0.4.x` patches | `26.3.0.0.31` and newer Forge 26.4 files |
| `0.4.2.2603001` | `26.3` | Forge `[66.0.2,67)` | `0.4.1.2603001` and later `0.4.x` patches | Stable `26.3.0.0.7` and newer, below `26.4` |
| `0.4.1.2603001` | `26.3` | Forge `[66.0.2,67)` | Exactly `0.4.1.2603001` | Stable `26.3.0.0.7` and newer, below `26.4` |
| `0.4.0.2603001` | `26.3` | Forge `[66.0.2,67)` | Exactly `0.4.0.2603001` | Stable `26.3.0.0.7` and newer, below `26.4` |
| `0.3.0.2603001` | `26.3` | Forge `66.0.2` or compatible | `0.3.0.2603001` up to, but not including, `0.4.0` | `26.3.0.0.2` up to, but not including, `26.4` |
| `0.3.0.2603002` | `26.3` | NeoForge `26.3.0.1-beta` or compatible | `0.3.0.2603002` up to, but not including, `0.4.0` | `26.3.0.0.2` up to, but not including, `26.4` |

All required mods must be installed together. If a newer release changes its compatibility range, use the requirements shown on that release's download page and in Minecraft's Mods screen.

## Understanding the add-on version

The first three numbers are the add-on's feature version. The final number identifies the Minecraft target and loader:

- `260300` means Minecraft 26.3.
- The final `1` means Forge.
- The final `2` means NeoForge.

For example, `0.3.0.2603001` is feature release 0.3.0 for Minecraft 26.3 on Forge, while `0.3.0.2603002` is the matching NeoForge build.
