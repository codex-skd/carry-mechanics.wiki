# Compatibility

> Applies to Carry Mechanics across all supported versions.

## Loaders

| Loader | Minecraft | Supported |
| --- | --- | --- |
| NeoForge | 26.3 | Yes — 26.3.0.102 |
| Forge | 26.3 | Yes — 66.1.5 (beta) |
| Fabric | 26.3 | Yes — 0.20.1 (beta) |
| NeoForge | 26.2 | Yes — 26.2.0.57 |
| Forge | 26.2 | Yes — 65.1.6 (beta) |
| Fabric | 26.2 | Yes — 0.19.3 |
| NeoForge | 26.1.2 | Yes — 26.1.2.78 |
| Forge | 26.1.2 | Yes — 64.1.6 (beta) |
| Fabric | 26.1.2 | Yes — 0.19.3 (beta) |
| NeoForge | 1.21.1 | Yes — 21.1.259 |
| Forge | 1.21.1 | Yes — 52.1.21 (beta) |
| Fabric | 1.21.1 | Yes — 0.16.14 (beta) |
| **Forge** | **1.20.1** | **Yes — 47.4.23 (beta)** |
| Fabric | 1.20.1 | Yes — 0.16.14 (beta) |

## Dependencies

**None** on NeoForge and Forge. **The Fabric builds also require Fabric API** (as stated on the
CurseForge page); Carry Mechanics itself declares only `minecraft`, its loader and Fabric API on Fabric.

## An unusually wide version range

| Minecraft | Loader | Version |
| --- | --- | --- |
| 26.3 | NeoForge | 0.0.0-beta.3 |
| 26.3 | Forge | 0.0.0-beta.3 |
| 26.3 | Fabric | 0.0.0-beta.3 |
| 26.2 | NeoForge | 1.1.7 |
| 26.2 | Forge | 0.0.0-beta.3 |
| 26.2 | Fabric | 1.0.9 |
| 26.1.2 | NeoForge | 1.0.10 |
| 26.1.2 | Forge | 0.0.0-beta.3 |
| 26.1.2 | Fabric | 0.0.0-beta.3 |
| 1.21.1 | NeoForge | 1.0.10 |
| 1.21.1 | Forge | 0.0.0-beta.3 |
| 1.21.1 | Fabric | 0.0.0-beta.3 |
| **1.20.1** | **Forge** | **0.0.0-beta.8** |
| 1.20.1 | Fabric | 0.0.0-beta.2 |

Across the five Minecraft versions and three loaders there are fourteen builds. **The NeoForge, Forge and
Fabric lines of the same Minecraft version are versioned independently**: a NeoForge build, a Forge build and a
Fabric build for the same game version can be on different versions, and they are not in step.

**The Forge and Fabric builds are beta on every line except Fabric 26.2** (`1.0.9`). The NeoForge builds
are stable on 1.21.1, 26.1.2 and 26.2, and beta on 26.3.

Java 25 for the 26.x lines, Java 21 for 1.21.1 and Java 17 for 1.20.1. **The Fabric builds also require
Fabric API.**

## Forge support

Forge builds exist for **all five Minecraft versions, 1.20.1 through 26.3**, and every one of them is a
beta. On 1.20.1 the choice is Forge or Fabric — there is no NeoForge 1.20.1 build; on 1.21.1, 26.1.2,
26.2 and 26.3 you can pick NeoForge, Forge or Fabric.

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
