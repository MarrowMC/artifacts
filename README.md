# Artifacts (Unofficial Marrow Port)

An **unofficial, clean-room Marrow port** of [Artifacts](https://github.com/ochotonida/artifacts) (`15.1.3`, MIT, by Wouter Pauwels / `ochotonida` and contributors) for unmodified vanilla Minecraft `26.4.1`, written in Blood `0.0.22` and integrated with [`MarrowMC/accessories`](https://github.com/MarrowMC/accessories) via `accessories.api.v1`.

Not made by, endorsed by, or affiliated with Wouter Pauwels or the upstream contributors.

## Highlights

- **100% functional parity (`125/125` rows in [`PARITY.md`](./PARITY.md)):** All 49 items (1 spawn egg, 3 handheld, 45 wearables) in the `Artifacts` creative tab (`artifacts:main`, icon `artifacts:bunny_hoppers`), with `RARITY_RARE` and `ITEM_FIREPROOF` on all 48 artifacts, 3 `eternal_steak` cooking recipes, and 6 advancements (`Amateur Archaeologist`, `Adventurous Eater`, `Chest Slayer`, and 3 recipe unlocks).
- **All 45 3D wearable models (plus animated Mimic):** 123 cuboid model JSONs under `assets/artifacts/models/item/wearable/` converted from upstream `ModelPart` meshes, including wide/slim third-person and first-person arm gloves, glowing overlays (Night Vision Goggles, Fire Gauntlet, Pickaxe Heater, 4-frame Warp Drive), Pocket Piston swing extension, small/large boots, animated scarf tail and Cloud in a Bottle, cosmetic overrides, and slot visibility.
- **`accessories.api.v1` + `accessories.events.v1` IPC:** Registers all 45 `AccessorySpec` entries (equip sounds and `hide_default_render`), binds `data/accessories/tags/item/{hat,necklace,belt,hand,shoes}.json` and `data/artifacts/accessories/entity/slots.json`, reacts to `SLOT_CHANGED`, and reserves `artifacts:chorus_totem` from vanilla Totem of Undying handling.
- **Movement, survival, and utility abilities:** Fluid walking (`Aqua-Dashers` with step sound and splash/bubble/lava/flame particles, `Strider Shoes` on lava), `Helium Flamingo` mid-air swimming (`Pose.SWIMMING` + 10-bubble HUD + pop SFX), `Charm of Sinking` seabed walking and submerged mining speed, `Flippers` swim speed, `Steadfast Spikes` ice slip resistance, `Plastic`/`Novelty Drinking Hat` eat/drink speed, `Cross Necklace` bonus invulnerability ticks, `Villager Hat` reputation, `Angler's Hat` fishing luck and lure, `Lucky Scarf` Fortune, `Superstitious Hat` Looting (including rare-drop bonus), `Digging Claws` base stone harvest tier, `Golden Hook` XP multiplier, `Night Vision Goggles` flicker-free `0.15` night vision scale, `Scarf of Invisibility` (with optional hidden effect particles), `Kitty Slippers` creeper flee and phantom sweep abort, `Cloud in a Bottle` double jump (with ladder reset), `Rooted Boots`, `Running Shoes`, `Snowshoes`, `Bunny Hoppers`, `Cowboy Hat`, `Charm of Shrinking`, `Crystal Heart`, `Warp Drive`, and `Whoopee Cushion` (`artifacts:fart` `GameEvent`, radius 16, sculk vibration frequency 3).
- **Handheld items and optional durability:** `Umbrella` with upright third-person hold, slow-fall gliding, rain protection, anti-fly-kick, `blocks_attacks` shield blocking, `piercing_weapon`, `attack_animation` (`stab`), `attack_range`, and offhand `equippable`. Non-consuming `Everlasting Beef` and `Eternal Steak` (no dupe, cooldown). `Chorus Totem` with `death_protection`, single-use revive from accessory slot or hand, clear effects, 32-block safe teleport, 10 HP, and activation overlay. Optional `canBeDamaged` + `indestructible` clamping at 1 durability (`minecraft:broken` sprites and disabled use while broken).
- **Combat, effects, and smelting:** Pre-mitigation immunities using true `damage_type_hash` (`Shock Pendant`, `Strider Shoes`, `Warp Drive`, `Charm of Sinking`) and post-mitigation `.LivingDamaged` procs (`Vampiric Glove`, `Fire Gauntlet`, `Withered Bracelet`, `Panic Necklace`, `Obsidian Skull`, `Flame`/`Shock`/`Thorn` Pendants, hurt sounds). `Antidote Vessel` shortens or clears vanilla-applied negative effects. `Snorkel` and other ticking wearables show HUD icons without swirl particles. `Universal Attractor` (`artifacts:magnetism` V) respects `ItemEntity` pickup delay and thrower UUID. `Pickaxe Heater` uses `loot_actors()` and `WorldRead.match_cooking` for `#c:ores` and `#c:raw_materials` (including modded ores).
- **Mimics, campsites, loot, and mob equipment:** Hostile, persistent `artifacts:mimic` rendered via `Mc264MobRenderer` with ground shadow, hurt overlay, animated two-part jaw and teeth, seasonal Christmas/April 1 chest disguise, custom sounds, grounded projectile deflection, XP reward, single-artifact drop, and a real `SpawnEggItem` (spawner binding and dispenser support). Underground `Campsite` generation with lazy `artifacts:chests/campsite_chest` and `artifacts:chests/campsite_barrel` loot tables. All 30 vanilla chest injections, 5 archaeology replacements, cow/mooshroom drops, and natural-spawn artifact equipment for 11 humanoid mobs (3D rendered, persisted, and dropped on death).
- **UI, HUD, audio, and config:** Config-aware tooltips, hotbar cooldown overlay, 10-bubble Helium Flamingo HUD overlay, 7 sound events, 6 unbound keybinds, 19 locales, and a native 3-tab `kit_vanilla` config screen (`General`, `Client`, `Items (48)`).

## Commands & Keybinds

- `/artifacts` or `/artifacts config`: Open the native Artifacts config screen (also reachable via Mod Menu `SCREEN_EVENT_OPEN_CONFIG`).
- `/artifacts toggle <ability>`: Toggle `charm_of_shrinking`, `charm_of_sinking`, `night_vision_goggles`, `scarf_of_invisibility`, or `universal_attractor`.
- `/artifacts campsite` (permission level 2): Place a campsite with lazy chest/barrel loot tables at your position.
- **Keybinds (`Artifacts` category, unbound by default):** Helium Flamingo activate (falls back to Sprint in mid-air when unbound) plus 5 toggle keys.

## Requirements

- Minecraft Java Edition `26.4.1` (unmodified vanilla)
- Marrow `v0.3.9+` (built against `snap-8fa168a6`, `marrow 0.3.8` post-`#713`, `#734`, `#748`, `#796`, `#799`, and `#800`, `SDK_SCHEMA_HASH = 0x945960E9E3034B77`, `sdk: "^0.3.8"`)
- [`MarrowMC/accessories`](https://github.com/MarrowMC/accessories) `^0.0.1`

## License & Attribution

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream `ochotonida/artifacts` (`15.1.3`, commit `4b67278df94e4d3669119f1abb24a1c3a758afe1`): MIT, `Copyright (c) 2019 Wouter Pauwels` ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
