# Carry Mechanics

**Carry Mechanics** lets you pick up, carry and place blocks (keeping their contents: chests, furnaces, spawners…) and living entities with your bare hands. No items or tools: crouch, right-click, and carry it where you want.

> Carry Mechanics is a fork of **Carry On** by **Tschipp** and **PurpliciousCow**, with its own gameplay dynamics (crouch-to-pick-up, grab rules, carry conditions and rendering), distributed under **LGPL-3.0-or-later**. It is not affiliated with or endorsed by the Carry On authors. See [Credits and license](Credits-and-License).

## Versions

| Minecraft | Loader | Carry Mechanics | Java | Branch |
|---|---|---|---|---|
| 1.20.1 | Forge 47.4.23 | 0.0.0-beta.1 | 17 | `minecraft/1.20.1/forge-47.4.23/main` |
| 1.21.1 | NeoForge 21.1.249 | 1.0.1 | 21 | `minecraft/1.21.1/neoforge-21.1.249/main` |
| 26.1.2 | NeoForge 26.1.2.78 | 1.0.2 | 25 | `minecraft/26.1.2/neoforge-26.1.2.78/main` |
| 26.2 | NeoForge 26.2.0.57 | 1.1.0 | 25 | `minecraft/26.2/neoforge-26.2.0.57/main` |
| 26.2 | Fabric Loader 0.19.3 + Fabric API | 1.0.2 | 25 | `minecraft/26.2/fabric-0.19.3/main` |
| 26.2 | NeoForge 26.2.0.45-beta *(legacy)* | 1.0.8 | 25 | `minecraft/26.2/neoforge-26.2.0.45-beta/main` |
| 26.2 | NeoForge 26.2.0.41-beta *(legacy)* | 1.0.6 | 25 | `minecraft/26.2/neoforge-26.2.0.41-beta/main` |
| 26.2 | NeoForge 26.2.0.37-beta *(legacy)* | 1.0.7 | 25 | `minecraft/26.2/neoforge-26.2.0.37-beta/main` |

### What is the same everywhere

- How picking up, carrying, placing and stacking work ([Carrying](Carrying)).
- The config options and their defaults ([Configuration](Configuration)).
- The whitelist/blacklist tags ([Tags](Tags)), the datapack scripts ([Scripts](Scripts)) and the `/carrymechanics` command ([Commands](Commands)).

### What changes between builds

- **Config file**: NeoForge and Forge use `carry_mechanics-common.toml` and `carry_mechanics-client.toml` (with an in-game config screen); Fabric uses `config/carry_mechanics.json`.
- **Hostile pickup exceptions**: the `hostile_pickup_whitelist` tag exists on every build except NeoForge 26.1.2 and Fabric 26.2.
- The legacy NeoForge 26.2 betas behave like the current 26.2 build; the current NeoForge 26.2 build is 26.2.0.57.

## Pages

- [Getting started](Getting-Started): installation and controls.
- [Carrying](Carrying): what can be picked up, what happens while carrying, placing and stacking.
- [Configuration](Configuration) · [Tags](Tags) · [Scripts](Scripts) · [Commands](Commands)
- [Credits and license](Credits-and-License)

Source code: [codex-skd/carry-mechanics](https://github.com/codex-skd/carry-mechanics) · Bugs and suggestions: [issue tracker](https://github.com/codex-skd/carry-mechanics/issues)
