# Configuration

> Applies to all versions. The options and defaults are the same everywhere; the file format depends on the loader.

## Where the options live

| Build | Files | Notes |
|---|---|---|
| NeoForge (1.21.1, 26.x) and Forge 1.20.1 | `config/carry_mechanics-common.toml` (section `settings` and `whitelist`) and `config/carry_mechanics-client.toml` (section `client`) | Also editable in-game from the mod list (*Config* button). |
| Fabric 26.2 | `config/carry_mechanics.json` | One flat JSON object with the same option names. Created with the defaults on the first launch and read when the game starts: restart after editing it. |

The **common** options decide what can be carried, so on a server they are taken from the server.

## Common options

| Option | Default | Range | Description |
|---|---|---|---|
| `maxDistance` | `2.5` | 0 – 10 | Maximum distance to the block or entity to pick it up. |
| `maxEntityHeight` | `2.5` | 0 – 10 | Tallest entity that can be picked up. |
| `maxEntityWidth` | `1.5` | 0 – 10 | Widest entity that can be picked up. |
| `blockSlownessMultiplier` | `1.0` | 0 – 10 | Multiplies the Slowness level when carrying a block. |
| `entitySlownessMultiplier` | `1.0` | 0 – 10 | Multiplies the Slowness level when carrying an entity. |
| `heavyTiles` | `true` | | Blocks with more stored data give more Slowness. |
| `heavyEntities` | `true` | | Bigger entities give more Slowness. |
| `pickupAllBlocks` | `false` | | Allow blocks without a block entity (plain blocks). |
| `pickupHostileMobs` | `false` | | Allow hostile mobs (always allowed in Creative). |
| `slownessInCreative` | `true` | | Apply Slowness in Creative too. |
| `allowBabies` | `false` | | Let baby animals be picked up even if the entity lists would reject them. |
| `stackableEntities` | `true` | | Allow stacking a carried entity on another entity. |
| `maxEntityStackLimit` | `10` | 1 – 100 | Maximum entities in one stack. |
| `hitWhileCarrying` | `false` | | Allow breaking blocks and attacking while carrying. |
| `dropCarriedWhenHit` | `false` | | Reserved: has no effect in the current versions. |
| `pickupUnbreakableBlocks` | `false` | | Allow unbreakable blocks (always allowed in Creative). |
| `useScripts` | `true` | | Use datapack [scripts](Scripts). |
| `entitySizeMattersStacking` | `true` | | A bigger entity cannot be stacked on a smaller one. |
| `useWhitelistBlocks` | `false` | | Blocks: use `block_whitelist` instead of `block_blacklist` (see [Tags](Tags)). |
| `useWhitelistEntities` | `false` | | Entities: use `entity_whitelist` instead of `entity_blacklist`. |
| `useWhitelistStacking` | `false` | | Stacking: use `stacking_whitelist` instead of `stacking_blacklist`. |

## Client options

| Option | Default | Description |
|---|---|---|
| `renderArms` | `true` | Reserved: has no effect in the current versions. |
| `renderNameTag` | `true` | Reserved: has no effect in the current versions. |
