# Tags

> Applies to all versions. `hostile_pickup_whitelist` does not exist on NeoForge 26.1.2 and Fabric 26.2.

What can be carried is controlled with block and entity type **tags** in the `carry_mechanics` namespace. Change them with a datapack: `data/carry_mechanics/tags/block/…` and `data/carry_mechanics/tags/entity_type/…` (on Forge 1.20.1 the folders are `blocks/` and `entity_types/`).

| Tag | Type | Used when |
|---|---|---|
| `carry_mechanics:block_blacklist` | block | `useWhitelistBlocks = false` (default): these blocks **cannot** be picked up. |
| `carry_mechanics:block_whitelist` | block | `useWhitelistBlocks = true`: **only** these blocks can be picked up. |
| `carry_mechanics:entity_blacklist` | entity type | `useWhitelistEntities = false` (default): these entities cannot be picked up. |
| `carry_mechanics:entity_whitelist` | entity type | `useWhitelistEntities = true`: only these entities can be picked up. |
| `carry_mechanics:stacking_blacklist` | entity type | `useWhitelistStacking = false` (default): nothing can be stacked on these entities. |
| `carry_mechanics:stacking_whitelist` | entity type | `useWhitelistStacking = true`: only these entities can have others stacked on them. |
| `carry_mechanics:hostile_pickup_whitelist` | entity type | Hostile mobs in this tag can be picked up even with `pickupHostileMobs = false`. |

The lists add to the other rules in [Carrying](Carrying): for example a block in the whitelist still needs a block entity unless `pickupAllBlocks = true`.

All lists are empty by default, except `hostile_pickup_whitelist`, which contains `warlockery:goblin` and `warlockery:hobgoblin` (optional entries, ignored if that mod is not installed).

## Example

`data/carry_mechanics/tags/block/block_blacklist.json` (`tags/blocks/` on Forge 1.20.1) in a datapack, to forbid carrying spawners and ender chests:

```json
{
  "values": [
    "minecraft:spawner",
    "minecraft:ender_chest"
  ]
}
```
