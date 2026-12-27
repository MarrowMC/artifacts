# Changelog

## 2026-12-27 v0.0.4

### Highlights

- The Warp Drive works again with Ender Pearls on Marrow `v0.3.17` and newer. ([#7](https://github.com/MarrowMC/artifacts/pull/7))
- Requires Marrow `v0.3.17`.

**Full Changelog**: https://github.com/MarrowMC/artifacts/compare/v0.0.3...v0.0.4

## 2026-12-26 v0.0.3

### Highlights

- Widened the `accessories` dependency requirement from `^0.0.1` to `~0.0.1` so Artifacts co-loads with both Accessories `v0.0.1` and `v0.0.2`.
- Replaced the raw `artifacts.upstream` and `artifacts.wiki` link keys in `marrow.blood` with `Upstream` and `modmenu.wiki` so Mod Menu shows clean, readable link labels.
- Audited `campsite_count: 40` and all underground campsite placement filters against upstream `ochotonida/artifacts` `15.1.3` and confirmed exact parity (no change needed).

### Compatibility and Metadata

#### Bug fixes

- Changed `Dep { id: "accessories", req: "^0.0.1" }` to `req: "~0.0.1"` in `marrow.blood` (and updated `README.md`), because Marrow's caret rule restricts `^0.0.1` to `0.0.1` only and blocked `accessories` `v0.0.2`.
- Changed Mod Menu `links` keys in `marrow.blood` from `artifacts.upstream` and `artifacts.wiki` to `Upstream` and `modmenu.wiki` (resolving to `Upstream` and localized `Wiki`).

## 2026-12-25 v0.0.2

### Highlights

- Restored the upstream third-person `Umbrella` display transform to match Marrow's fixed `UPRIGHT_SPEAR_X_ROT` (`MarrowMC/marrow#799`, fixing `#788`).
- Enabled `include_c_tags: true` in `marrow.blood` (`MarrowMC/marrow#748`) so `#c:ores` and `#c:raw_materials` bundle automatically without passing `--include-c-tags`.
- Verified against Marrow snapshot `8fa168a6` (`SDK_SCHEMA_HASH = 0x945960E9E3034B77`, including `#796`, `#799`, and `#800`).

### Rendering and Packaging

#### Bug fixes

- Reset `thirdperson_righthand` and `thirdperson_lefthand` in `assets/artifacts/models/item/umbrella_held.json` from the temporary `rotation: [45, 0, 0]` / `translation: [0, 9, 7]` offset back to upstream `rotation: [0, 0, 0]` / `translation: [0, 0, 2]` so the Umbrella stays vertically upright on Marrow `8fa168a6+` (`v0.3.9+`).

#### Improvements

- Declared `include_c_tags: true` in `marrow.blood` for automatic `c:*` convention tag bundling during `marrow fuse`.

## 2026-12-25 v0.0.1

### Highlights

- Initial unofficial, clean-room Marrow port of `ochotonida/artifacts` `15.1.3` (MIT) for unmodified vanilla Minecraft `26.4.1`, reaching `125/125` parity rows in `PARITY.md`.
- Co-loads with `MarrowMC/accessories` `^0.0.1` over `accessories.api.v1` and `accessories.events.v1` with all 49 items, all 45 3D wearable models, animated Mimics, underground campsites, and a native 3-tab config screen.
- Requires Marrow `v0.3.9+` (built against `30d416ce`, `SDK_SCHEMA_HASH = 0x001D17BC454B0E6D`, following Marrow core PRs `#713` and `#734`).

### Items and Abilities

#### Improvements

- Added all 49 items (1 spawn egg, 3 handheld, 45 wearables) in the `Artifacts` creative tab (`artifacts:main`, icon `artifacts:bunny_hoppers`), plus 3 `eternal_steak` cooking recipes and 6 advancements.
- Wired all movement, survival, and utility traits and scalars: `Aqua-Dashers` (water/fluid sprinting with step sound and particles), `Strider Shoes` (sneaking on lava + hot-floor immunity), `Helium Flamingo` (mid-air swimming, charge/recharge, pop SFX, 10-bubble HUD), `Charm of Sinking`, `Flippers`, `Steadfast Spikes`, `Plastic` and `Novelty Drinking Hat`, `Cross Necklace`, `Villager Hat`, `Angler's Hat`, `Lucky Scarf`, `Superstitious Hat`, `Digging Claws`, `Golden Hook`, `Night Vision Goggles`, `Scarf of Invisibility`, `Kitty Slippers`, `Cloud in a Bottle`, `Running Shoes`, `Snowshoes`, `Bunny Hoppers`, `Rooted Boots`, `Cowboy Hat`, `Charm of Shrinking`, `Crystal Heart`, `Onion Ring`, `Warp Drive`, and `Whoopee Cushion` (`artifacts:fart` game event, radius 16, sculk vibration frequency 3).
- Added `Umbrella` default components (`blocks_attacks`, `piercing_weapon`, `attack_animation`, `attack_range`, `minimum_attack_charge`, `damage_type`, `equippable` offhand, `break_sound`, `weapon`), upright third-person hold, slow-fall gliding, rain protection, and anti-fly-kick.
- Added `Chorus Totem` `death_protection` and single-use revive from accessory slots or hands, non-consuming `Everlasting Beef` and `Eternal Steak`, and optional `canBeDamaged` plus `indestructible` clamping at 1 durability.
- Wired `Antidote Vessel` to shorten or clear vanilla-applied negative effects, `Snorkel` and ticking wearables to show HUD icons without particles, `Universal Attractor` (`artifacts:magnetism` V) to skip items with pickup delay or matching thrower UUID, and `Pickaxe Heater` to smelt `#c:raw_materials` from `#c:ores` via `loot_actors()` and `WorldRead.match_cooking`.
- Split combat handling into pre-mitigation immunities (using `combat_damage_extra` `damage_type_hash`) and post-mitigation `.LivingDamaged` procs (`Vampiric Glove`, `Fire Gauntlet`, `Withered Bracelet`, `Panic Necklace`, `Obsidian Skull`, `Flame`/`Shock`/`Thorn` Pendants, and hurt sounds).

### Entities, Worldgen, and Loot

#### Improvements

- Added hostile, persistent `artifacts:mimic` rendered via `Mc264MobRenderer` with ground shadow, hurt overlay, animated two-part jaw and teeth, seasonal Christmas and April 1 chest disguise, custom sounds, grounded projectile deflection, 10 XP reward (scaled by `Golden Hook`), single-artifact drop, and a real `SpawnEggItem` (spawner binding and dispenser support).
- Added deterministic Overworld underground `Campsite` and minimalist `SuspiciousChest` generation with lazy `artifacts:chests/campsite_chest` and `artifacts:chests/campsite_barrel` loot tables, plus op-only `/artifacts campsite`.
- Added all 30 vanilla chest loot injections, 5 archaeology replacements, cow/mooshroom drops, live `artifactRarity` and `generateAsLoot` filtering, and natural-spawn artifact equipment for 11 humanoid mobs via `SPAWN_KIND_FINALIZE`.

### Rendering, UI, and Config

#### Improvements

- Added 3D cuboid models for all 45 wearables (wide/slim third-person and first-person arm gloves, glowing overlays, Pocket Piston swing extension, small/large boots, animated scarf and Cloud in a Bottle, cosmetic overrides, and visibility toggles).
- Added config-aware tooltips, hotbar cooldown overlay, 10-bubble Helium Flamingo HUD overlay, 7 sound events, 6 unbound keybinds, 19 locales, `/artifacts config`, `/artifacts toggle <ability>`, and a native 3-tab `kit_vanilla` config screen (`General`, `Client`, `Items (48)`).

### Credits

- Thanks to Wouter Pauwels (`ochotonida`), `florensie`, and all upstream `ochotonida/artifacts` contributors for the original MIT-licensed mod and assets.
