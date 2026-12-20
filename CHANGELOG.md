# Iron Age Furniture Biomes O' Plenty Add-on 0.4.0.2604001

- Port the complete Phase 4 Forge 26.3 add-on to Minecraft 26.4 and Forge 67.
- Keep all fourteen BOP wood families, existing furniture identities and world-upgrade mappings.
- Support the matching 26.4 core and BOP stack, with compatible core patch updates.
- Update the Eclipse setup, including local Java 25 patch support.

# Changelog

## 0.4.2.2603001

- Allow later Iron Age Furniture 0.4.x patches, including the tallow recipe fix, without rejecting them as incompatible.

## 0.4.1.2603001

- Adds translated names for hidden furniture parts and older compatibility entries in all seventeen language files, so HUD mods show readable names.
- Requires Iron Age Furniture `0.4.1.2603001`. Furniture identities, recipes and world-upgrade behaviour are unchanged.

## 0.4.0.2603001

- Adds wingbacks, thrones, wooden beds and canopy beds, including doubles, in all sixteen colours for the fourteen supported BOP woods.
- Adds removable shields that keep their names, damage, enchantments and banner patterns. Empty shield chairs show just their wooden frame.
- Places furniture in the core's Chairs, Benches and Beds tabs, with translated labels and English fallbacks.
- Preserves the original 546 furniture identities and retired-wood recovery, and extends older-world support to the new furniture.
- Supports stable BOP `26.3.0.0.7` and newer 26.3 builds. Requires the matching Forge core `0.4.0.2603001`, GlitchCore `26.3.0.0.5` or newer and TerraBlender `26.3.0.0.9` or newer.

## 0.3.0.2603001

First release for Minecraft 26.3 on Forge.

- Brings the same 14 Biomes O' Plenty wood families and 546 furniture registrations to Forge 66.
- Keeps the historical Iron Age Furniture registry names used by the NeoForge build and older integrated versions.
- Includes recipes, recipe-book unlocks, translations and models for the complete furniture catalog.
- Migrates red-only and sixteen-colour legacy padded benches, including nested inventory items, without repeating completed conversions.
- Maps every furniture form made from a retired Biomes O' Plenty wood to the documented visual alternative.
- Checks the complete 546-entry integrated-core registry contract during automated Forge runtime tests.
- Supports Biomes O' Plenty from `26.3.0.0.2` through the current `26.3.0.0.4` release line.
- Tested successfully with TerraBlender `26.3.0.0.5`; documents the upstream Forge server crash in TerraBlender `26.3.0.0.6` so players can avoid that combination.
- Loads legacy padded-bench compatibility entries without missing-model warnings while they are being upgraded.

## 0.3.0.2603002

First release for Minecraft 26.3 on NeoForge.

- Adds 546 Iron Age Furniture blocks and items made from all 14 supported Biomes O' Plenty wood families.
- Adds matching crafting recipes, recipe-book unlocks, names and models.
- Supports furniture saved by earlier versions that included Biomes O' Plenty integration.
- Preserves red padded benches from existing 1.10 and 1.12 worlds and recognises all sixteen colours used by the newer legacy format.
- Replaces furniture made from retired Biomes O' Plenty woods with documented visual alternatives during migration.
- Loads legacy padded-bench compatibility entries without missing-model warnings while they are being upgraded.
