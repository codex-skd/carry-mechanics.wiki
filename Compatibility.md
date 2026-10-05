# Compatibility

> Applies to Carry Mechanics across all supported versions.

## Loaders

| Loader | Minecraft | Supported |
| --- | --- | --- |
| NeoForge | 1.21.1 | Yes — 21.1.249 |
| NeoForge | 26.1.2 | Yes — 26.1.2.78 |
| NeoForge | 26.2 | Yes — 26.2.0.57 |
| Fabric | 26.2 | Yes — 0.19.5 |
| **Forge** | **1.20.1** | **Yes — beta** |

## Dependencies

**None.** Carry Mechanics declares only `minecraft` and its loader. Nothing else is required.

## An unusually wide version range

| Minecraft | Loader | Version |
| --- | --- | --- |
| 26.2 | NeoForge | 1.1.0 |
| 26.2 | Fabric | 1.0.2 |
| 26.1.2 | NeoForge | 1.0.2 |
| 1.21.1 | NeoForge | 1.0.1 |
| **1.20.1** | **Forge** | **0.0.0-beta.1** |

**1.20.1 on Forge is a beta** and is a version behind everything else — it is the oldest supported line,
not a peer of the others.

Note also that **the NeoForge and Fabric 26.2 lines version independently**: NeoForge is on 1.1.0 while
Fabric is on 1.0.2. They are not in step, and the Fabric build is not feature-identical.

Java 21 for the 26.x lines; the 1.20.1 Forge branch predates that requirement.

## Forge support

This is the **only Forge branch in the collection**, and it is a beta. If you are on 1.20.1 you need
it; if you are on anything newer, use NeoForge or Fabric.

## Interacting with other carry mods

If another mod also lets you pick up blocks or entities, the two will compete for the same gesture.
Only one can own Left Shift + right-click. If picking up stops working after adding a mod, that is the
first thing to check.

## Configuration side

Everything is in one common config plus datapack tags, so nothing needs coordinating with other mods at
load. See [Configuration](Configuration) and [Tags](Tags).

## Performance

Negligible. The cost is a reach check on interaction, not a per-tick system. Carrying an entity is no
more expensive than not carrying it.

## Content added

None. No items, no blocks, no recipes. **Anything you are carrying when you remove the mod is lost** —
drop what you are holding first.

## Provenance

A modified fork of **Carry On** by Tschipp and PurpliciousCow. Gameplay dynamics differ
substantially: crouch-to-pick-up behaviour, block and entity grab rules, carry conditions and rendering
are all reworked. See [Credits and License](Credits-and-License).
