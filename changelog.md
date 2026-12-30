# Changelog

## 2.6.1

- Restored missing splash and lingering potion recipes on Fabric 26.3 and 26.4. Returning, Displacement, and Resurfacing can be made splash, and their lingering forms remain blocked without interrupting other bottles in the brewing stand.
- Fixed identical horizontal slabs splitting without crouching and made KneeSlab and mixed-slab settings apply consistently across slab and step types. (#40)
- Fixed vertical slabs, steps, and vertical steps placing through entities. (#40)
- Fixed step rotation when placing against the edge of an existing step. (#40)
- Fixed duplicate Quark chat icons when Bits and Balance Item Sharing is disabled. (#41)

## 2.6.0

- Added Fabric 26.4 support.
- Added a blacklist for dynamic slab and step generation.
- Added Sounds mod compatibility for ore variants.
- Improved server performance and chunk generation.
- Fixed Rapid Fire Jump activating under taller ceilings.
- Fixed Quick Harvesting failing to replant crops.
- Fixed slab duplication, incorrect textures, drops, and tool durability.
- Fixed missing azalea sign textures and editor crashes.
- Fixed Sable compatibility on dedicated servers.

## 2.5.11

- Fixed Issue #36

## 2.5.10

- Fixed Night Vision staying dim after being refreshed.
- Fixed a startup crash when Bits and Balance and Shine are installed together.
- Fixed glass panes and iron bars failing to connect to vertical slabs and assembled vertical steps.
- Fixed mobs trying to move through vertical slabs and steps, including underwater.
- Fixed exposed slab and step faces disappearing beside stairs, stonecutters, and other blocks.

## 2.5.9

- Added and organized RRV groups for Vertical Slabs, Steps, and Vertical Steps.
- Fixed the Dog disc’s RRV category.

## 2.5.8

- Fixed missed ore replacements, including veins that cross chunk borders.
- Spread Cascading mining work across server ticks to reduce lag spikes.
- Fixed generated recipe caches being migrated repeatedly.
- Added Reliable Recipe Viewer support on Fabric 1.21.11, 26.1, 26.2, and 26.3.
- Fixed Azalea wood generation with CliffTree.

## 2.5.7

- Fixed Azalea recipes staying enabled when the woodset was off on Fabric.
- Fixed the Dog music disc appearing in unrelated creative tabs with Cider Core on NeoForge.

## 2.5.6

- Dedicated servers now load generated recipes during startup, avoiding a second datapack reload on Fabric and NeoForge.
- Sped up wood stonecutting recipe generation and slab and step recipe lookups.
- Fixed unnecessary reloads when Vertical Slabs or Steps are disabled.
- Fixed potion tags failing to load when some custom potions are disabled.

## 2.5.5

- Fixed an extra datapack reload during world creation

### 1.21.1 NeoForge

- Fixed Azalea recipes staying enabled.
- Fixed Step recipes missing after restart.

## 2.5.4

- Improved loading times, performance, and Step compatibility.

## 2.5.3

- Reduced unnecessary recipe reloads when loading worlds.

## 2.5.2

- Fixed issue #30

## 2.5.1

- Fixed issue #29: Wood stonecutting recipes can now be disabled.
- Reduced Fabric JAR size by removing unused packaged slab assets.
- Reduced coal-vein generation overhead across all versions.

## 2.5.0

- Added Blindness potions brewed via an Ink Sac. These will reduce entities view / targeting distance to 3 blocks when hit by blindness.
- Added Fortune support for Brushes.
- Added a reworked brushing loot pool.
- Fixed brushing XP rewards being higher on older Minecraft versions.
- Added an item blacklist for Fortune Brush drop bonuses.
- Replaced individual log-filter toggles with a Blocked Messages list, including our existing filtered messages.
- Fixed a compatability issue with Flashback.
- Fixed Upgrade Aquatic Thatch rendering for our slab variants.
- Fixed an Enhanced Slab mixin conflict warning.
- Fixed NeoForge mention pings playing in the world instead of only for the mentioned client.

## 2.4.3

-Fixed issue #28

## 2.4.2

**Back up your world before updating, just in case!**

- Fixed Enhanced Slab features (Steps, Mixed Slabs, etc) not being able to be copied via mods like WorldEdit, Litematica, etc. Tested with WorldEdit and Litematica. Tested world conversions between 2.4.0 and 2.4.1 to 2.4.2. Should work perfectly.
- New Ore-Smelting XP increase feature (I am terrible with names) with configurable amounts. Providing Silk Touch with a little more use.
- New Glow Goo decay feature that is disabled by default. In preparation for another upcoming feature. :)

## 2.4.1

- Further optimization for Steps, Vertical Steps and Vertical Slabs
- Fixed Issue #26
- Added support for AsyncParticles for Steps, Vertical Steps, and Vertical Slabs
- Added support for Chat Patches' Timestamp feature for BaB Chat Heads

## 2.4.0

- Fixed issues #24 and #25
  - Added Litematica and EMI support. However, they may still have some minor issues.
- Goat Horn Purposes (I really need better name ideas) feature is WIP and disabled within this release.
- Added Arrow Priority feature which allows you to set which arrow you would like your Bow / Crossbow to use on the fly via a keybind.
- Added a new recipe for the Enchanting Table which requires two diamond blocks instead of two diamonds. Disabled by default.

## 2.3.6

- Fixed B&B recipe sync
- Fixed Azalea tree generation for 26.3
- Added the Cascading enchantment
  - Inspired by vein mining; however, instead breaking blocks all at once. It breaks them one by one for a nicer visual cue. :)

## 2.3.5

- Fixed issue #21 and updated to 26.3

## 2.3.4

- Fixed issue #21
  - Restored Returning teleportation across dimensions and fixed teleporting to incorrect coordinates.

## 2.3.3

- Fixed Kiln recipe and Kiln-related recipes not showing up in JEI

## 2.3.2

- Fixed issue #19
  - Restored right-click interactions when JEI context-aware keybindings are present.

## 2.3.1

- Fixed issue #18
  - Restored correct pickaxe mining speed and drops for the stone ore variants.
