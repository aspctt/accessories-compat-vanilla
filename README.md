# <p align=center style="text-align: center;"> Accessories Compat: Vanilla </p>

<p align="center" style="text-align: center;">
	<img alt="Available for" src="https://img.shields.io/badge/Available_for-1.21.1-blue">
	<img alt="Requires" src="https://img.shields.io/badge/Requires-Accessories-blueviolet">
	<img alt="License" src="https://img.shields.io/badge/License-LGPL--3.0--only-red">
</p>

<p align="center" style="text-align: center;">
	<img alt="Available for Fabric" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/supported/fabric_vector.svg">
	<img alt="Available for NeoForge" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/supported/neoforge_vector.svg">
	<img alt="Won't support Forge" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/unsupported/forge_vector.svg">
</p>

<p align="center" style="text-align: center;">
	<a alt="Buy Me a Coffee" href="https://buymeacoffee.com/aspctt"><img alt="Buy Me a Coffee" height="40" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact/donate/buymeacoffee-singular_vector.svg"></a>
</p>

<p align="center" style="text-align: center;">
	<a alt="Available on GitHub" href="https://github.com/aspctt/accessories-compat-vanilla"><img alt="Available on GitHub" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact-minimal/available/github_vector.svg"></a>
	<a alt="Available on Modrinth" href="https://modrinth.com/mod/accessories-compat-vanilla"><img alt="Available on Modrinth" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact-minimal/available/modrinth_vector.svg"></a>
	<a alt="Available on CurseForge" href="https://www.curseforge.com/minecraft/mc-mods/accessories-compat-vanilla"><img alt="Available on CurseForge" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact-minimal/available/curseforge_vector.svg"></a>
</p>

## Description

Accessories Compat: Vanilla lets you wear the elytra and the Totem of Undying in [Accessories](https://github.com/wisp-forest/accessories) slots. It merges [Elytra Slot](https://github.com/illusivesoulworks/elytraslot) and [Charm of Undying](https://github.com/illusivesoulworks/charmofundying) by Illusive Soulworks into one mod, built directly on the Accessories API instead of Curios or Trinkets. NeoForge and Fabric get the same features.

### Elytra

* Goes in the **cape** slot and flies exactly as it would in the chest slot, so you can wear a chestplate at the same time.
* Wears down while gliding and stops working at one durability, as in the chest slot.
* Gives the attributes it would give in the chest slot, such as Apotheosis affixes, gems and bonus modifiers. An elytra with armour of its own, like the Tarantula Hawk Elytra, adds that armour on top of your chestplate's.
* Is drawn on the player and on armor stands, using the player's own elytra or cape texture when they have one, and hides the cape it covers. The slot's visibility toggle and cosmetic slots apply to it.
* Plays the elytra's equip sound and cannot be equipped while another elytra is worn in the chest slot.
* Modded elytras that use the vanilla model are recognised and drawn with their own texture: Deeper Darker, Alex's Mobs Continued, Enderite Mod, Mythic Metals, Mekanism, Mana and Artifice, Wooden Elytra, LieOnLion's Enderite, Nether Elytra, Crystal Mod and Lil' Wings.
* Deeper Darker's Soul Elytra boosts from the slot with its boost key, firing a rocket on NeoForge and dashing with a sonic boom on Fabric, as it does from the chest slot on each loader.
* Elytra Trims 3.10.0 or newer draws its trims, banner patterns, dyes and other effects on the elytra in the slot, and its setting for hiding the cape texture on elytras applies there too.

### Totem of Undying

* Goes in the **charm** slot and saves you from death without being held. A totem in the charm slot is used before a held one.
* Plays the full activation, with particles and sound for everyone nearby and the totem animation on the wearer's screen.
* Counts in statistics and triggers the "Postmortal" advancement, like a held totem.
* Is drawn on the wearer's chest, where the [client config](#configuration) can move it or hide it.
* Also supports Biome Makeover's Enchanted Totem, Netherite Extras' Totem of Neverdying and Totem of Infinity's infinite totems. Friends & Foes' totems are drawn as well, while their effects stay with Friends & Foes.

### Datapacks

Which items fit which slot is decided by the `accessories:cape` and `accessories:charm` item tags, so a datapack can move them. The cape tag takes everything in `accessoriescompatvanilla:elytra`, the tag that also decides what flies from the slot. Saved in a datapack as `data/accessoriescompatvanilla/tags/item/elytra.json`, this file adds another mod's elytra to it:

```json
{
  "values": ["examplemod:example_elytra"]
}
```

An elytra added like this flies but is not drawn, since the mod does not know its texture.

## Differences from Elytra Slot and Charm of Undying

* **No Caelus API on NeoForge.** Flight comes from three small hooks on the places vanilla checks the chest slot, so other mods that control when a glide starts, like Do Another Barrel Roll's jump activation, keep working.
* **The totem's display options are a client setting** rather than a server one, and need no config library. See [Configuration](#configuration).
* The elytra goes in the cape slot on both loaders. Elytra Slot used Curios' back slot on NeoForge and Trinkets' cape slot on Fabric.

### Not supported

These integrations from the original mods are not part of this one:

* MinecraftCapes: its capes are not used as the accessory elytra's texture. Elytra Slot did this on NeoForge only.
* Wavey Capes: its cape is not hidden under an accessory elytra.
* Fabric Waystones: the Void Totem does not work from the charm slot. Charm of Undying did this on Fabric only.

## Configuration

`config/accessoriescompatvanilla-client.json` is written on first launch:

| Option | Default | Meaning |
|---|---|---|
| `renderTotem` | `true` | Whether an equipped totem is drawn on its wearer |
| `totemOffsetX` | `0.0` | Moves the drawn totem sideways, in blocks |
| `totemOffsetY` | `0.0` | Moves the drawn totem down, in blocks |
| `totemOffsetZ` | `0.0` | Moves the drawn totem backwards, in blocks |

Setting `totemOffsetY` to `0.1`, for example, hangs the totem a tenth of a block lower. The offsets run from -100 to 100, on the same axes as Charm of Undying's `xOffset`, `yOffset` and `zOffset`. The file is read when the game starts, so changes apply on the next launch.

## Installation

Place the jar for your loader in the mods folder of your Minecraft instance, alongside Accessories and its dependencies. It is needed on both the client and the server.

**REMOVE ANY OLD VERSIONS BEFORE INSTALLING**, and do not install it alongside Elytra Slot or Charm of Undying.

## Dependencies

* Minecraft 1.21.1
* NeoForge 21.1.250 or newer, or Fabric Loader 0.16.0 or newer with Fabric API
* Accessories 1.1.0-beta.53 or newer, which itself needs owo-lib

## Building

```
./gradlew build                          # build every declared target
./gradlew :1.21.1-neoforge:build         # build one
./gradlew :1.21.1-neoforge:runClient     # run one, sharing the root run/ directory
```

The build is organised with [Stonecutter](https://stonecutter.kikugie.dev/), which compiles one source tree for several targets. Each target is a subproject under `versions/`, named `<minecraft version>-<loader>`, declared in `settings.gradle.kts` and configured by its own `gradle.properties`. Two are declared, `1.21.1-neoforge` and `1.21.1-fabric`. Each loader has its own build script, `build.neoforge.gradle.kts` and `build.fabric-remap.gradle.kts`, and `common.gradle.kts` holds what they share.

Jars are written to `versions/<target>/build/libs`, named `AccessoriesCompatVanilla-<version>+<minecraft version>-<loader>.jar`, each with a matching `-sources.jar` in Mojang's names.

Almost all of the mod is shared. Code only one loader can compile lives in its own package, `neoforge` or `fabric`, which the other target leaves out, and `accessoriescompatvanilla-neoforge.mixins.json` is left out of the Fabric jar with it.

### Releasing

`./gradlew publishMods` uploads every target with its sources jar to Modrinth and CurseForge, using [mod-publish-plugin](https://modmuss50.github.io/mod-publish-plugin/). It also creates one GitHub release for the version, with the main jars attached. Each platform gets the targets one at a time, from the oldest Minecraft version to the newest, with NeoForge before Fabric on the same version. The notes come from the version's section of `CHANGELOG.md`, and the portals list each jar for the Minecraft versions in `release_minecraft_versions`.

Releases normally go out through the Release workflow in the Actions tab, started by hand with Run workflow. Push the version's tag first, since the workflow stops unless the tag exists and marks the commit it is building. Ticking "dry run" shows what would be uploaded without sending anything. The workflow reads two tokens from the repository's Actions secrets and uses its own for GitHub. `MODRINTH_TOKEN` is a Modrinth personal access token that can create, read and write versions, and `CURSEFORGE_TOKEN` is a CurseForge API token.

To publish from your own machine instead, set those two tokens and a `GITHUB_TOKEN` that can write the repository's contents as environment variables, then run `./gradlew publishMods`. With any of the three missing, the run is a dry run, which uploads nothing and writes what it would have sent under each project's `build/publishMods`.

## Licensing

Accessories Compat: Vanilla is licensed under the GNU Lesser General Public License, version 3 only (LGPL-3.0-only). See [LICENSE](./LICENSE), [COPYING](./COPYING) and [COPYING.LESSER](./COPYING.LESSER).

It contains code derived from Elytra Slot and Charm of Undying, Copyright (C) 2019-2022 Illusive Soulworks, licensed LGPL-3.0-or-later and used here under version 3. Please note the copyrights and trademarks in [NOTICE](./NOTICE).

## Credits

### Core Team

* aspctt - code, project lead

### Built on

* Illusive Soulworks - [Elytra Slot](https://github.com/illusivesoulworks/elytraslot) and [Charm of Undying](https://github.com/illusivesoulworks/charmofundying), which this mod ports and merges
* Wisp Forest - [Accessories](https://github.com/wisp-forest/accessories), whose slots it fills
* NeoForged - [NeoForge](https://github.com/neoforged/NeoForge), and the MDK this project started from
* FabricMC - Fabric Loader and Fabric API
