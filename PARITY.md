# Artifacts 15.1.3 Parity Matrix

- **Upstream:** `ochotonida/artifacts` `15.1.3` (branch `26.1`, commit `4b67278df94e4d3669119f1abb24a1c3a758afe1`, MIT; `26.3` datapack schema reference `14802e85de9f84b0b6b73934b9722971684ec417`)
- **Target:** Standalone Marrow (`snap-8fa168a6`, `marrow 0.3.8`, `SDK_SCHEMA_HASH = 0x945960E9E3034B77`, `ABI_SCHEMA_HASH = 0x85489C13272F9C82`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`, co-loaded with `MarrowMC/accessories` `v0.0.1` (`accessories.api.v1`)
- **Status:** `SHIPPED` (`125/125` `done`, `0` `blocked`, `0` `todo`, `0` stubs)

## Summary

| Category | Total | `done` | `blocked` | Notes |
| --- | ---: | ---: | ---: | --- |
| Items & registration (49) | 49 | 49 | 0 | All 49 items registered, rendered, and wired with Pillar M (`#713`, `#734`) |
| 3D wearable models (45) | 45 | 45 | 0 | 123 model JSONs incl. wide/slim 1st-person gloves, Pocket Piston swing extension, and 2-part Mimic |
| Entity (`MimicEntity`) | 6 | 6 | 0 | `Mc264MobRenderer`, shadow, hurt overlay, animated jaw, seasonal chest, `ENT_HOSTILE`, `SpawnEggItem` |
| Worldgen (`Campsite`) | 4 | 4 | 0 | Full & minimalist placement, canonical `26.4.1` blockstates, dormant mimic, lazy `set_container_loot_table` |
| Loot & mob equipment | 6 | 6 | 0 | 30 chests, 5 archaeology, cow/mooshroom, mimic, campsite bonus, `SPAWN_KIND_FINALIZE` 11-mob equip |
| Data, tags, recipes, advancements | 6 | 6 | 0 | 3 recipes, 6 advancements, 47 repair tags, `accessories` tags, `spears.json`, `game_event` tags |
| UI, HUD, tooltips, audio, keybinds, i18n, config | 9 | 9 | 0 | Config screen, tooltips, cooldown & flamingo HUD, 7 sounds, 6 keybinds, 19 locales, optional durability |
| **Total** | **125** | **125** | **0** | **100.0% complete; 0 `todo`, 0 `blocked`, 0 stubs** |

## 1. Items & Abilities (49)

| ID | Item | Slot | Status | Notes |
| --- | --- | --- | --- | --- |
| `IT-00` | `mimic_spawn_egg` | misc | `done` | Real `SpawnEggItem` via `MSEG` (`ENTITY_DATA`, spawner binding, `useOn`, dispenser), 3D chest-with-teeth icon |
| `IT-01` | `umbrella` | hand | `done` | Upright 3rd-person hold (`spears.json` + `MITX_FLAG_UPRIGHT_SPEAR_HOLD`), `MITX_FLAG_NO_BLOCK_TRANSFORM`, `blocks_attacks`, `piercing_weapon`, `attack_animation` (`stab`), `attack_range`, `minimum_attack_charge`, `damage_type`, `equippable(offhand)`, `break_sound`, `weapon`, slow-fall `gravity -0.875`, `TRAIT_NO_RAIN`, `TRAIT_ALLOW_FLOATING`, `PLAYER_FLAG_{USING_ITEM,SWINGING}` |
| `IT-02` | `everlasting_beef` | hand | `done` | Nutrition 3 / sat 0.3, non-consuming `EV_FLAG_ITEM_FINISH_USE` (no-dupe), 15s cooldown, cow/mooshroom 1/500 drop |
| `IT-03` | `eternal_steak` | hand | `done` | Nutrition 8 / sat 0.8, non-consuming (no-dupe), 15s cooldown, 3 cooking recipes, burning cow/mooshroom drop |
| `IT-04` | `plastic_drinking_hat` | hat | `done` | `TRAIT_STAT_DRINKING_SPEED_MULT` (`+150%`) and `TRAIT_STAT_EATING_SPEED_MULT` (`+50%`), 3D model, tooltip, config |
| `IT-05` | `novelty_drinking_hat` | hat | `done` | `TRAIT_STAT_DRINKING_SPEED_MULT` (`+150%`) and `TRAIT_STAT_EATING_SPEED_MULT` (`+50%`), lore tooltip, 3D model |
| `IT-06` | `snorkel` | hat | `done` | Water Breathing 30s (or infinite), `PLAYER_FLAG_UNDER_WATER` pause, `entity_effect_ex` `EFFECT_APPLY_SHOW_ICON` (no particles) |
| `IT-07` | `night_vision_goggles` | hat | `done` | Toggleable Night Vision (`SHOW_ICON`, no particles), flicker-free `TRAIT_STAT_NIGHT_VISION_SCALE` (`0.15`), glowing 3D overlay |
| `IT-08` | `villager_hat` | hat | `done` | `TRAIT_STAT_VILLAGER_REPUTATION` (`+75` in `Villager.updateSpecialPrices`), 3D model |
| `IT-09` | `superstitious_hat` | hat | `done` | `entity_set_traits` Looting bonus (`+1`, count and `LootItemRandomChanceWithEnchantedBonusCondition` rare drops) |
| `IT-10` | `cowboy_hat` | hat | `done` | Dynamic `+40%` `movement_speed` on ridden `PlayerVitals.vehicle`, removed cleanly on dismount/unequip/leave |
| `IT-11` | `anglers_hat` | hat | `done` | `TRAIT_STAT_FISHING_LUCK` (`+1`) and `TRAIT_STAT_FISHING_LURE` (`+1`, capped at 25s), 3D model |
| `IT-12` | `lucky_scarf` | necklace | `done` | `entity_set_traits` Fortune bonus (`+1`, `ApplyBonusCount`), animated 3D scarf + cloak |
| `IT-13` | `scarf_of_invisibility` | necklace | `done` | Toggleable Invisibility (`SHOW_ICON`), `hideWhenInvisible`, `TRAIT_HIDE_EFFECT_PARTICLES` when `hidesEffectParticles` |
| `IT-14` | `cross_necklace` | necklace | `done` | Piglin-safe, `TRAIT_STAT_BONUS_INVULN_TICKS` (`+20` ticks), 2s cooldown on `.LivingDamaged`, 3D model |
| `IT-15` | `panic_necklace` | necklace | `done` | Speed I (8s) on post-mitigation `.LivingDamaged` + 2s cooldown + cooldown overlay |
| `IT-16` | `shock_pendant` | necklace | `done` | Lightning immunity (`combat_damage_extra`) + 25% `minecraft:lightning_bolt` strike on `.LivingDamaged` when `sees_sky` + 2s cooldown |
| `IT-17` | `flame_pendant` | necklace | `done` | 40% ignite attacker (10s) on `.LivingDamaged` + optional wearer Fire Resistance + 2s cooldown |
| `IT-18` | `thorn_pendant` | necklace | `done` | 50% `minecraft:thorns` `2..=6` damage on `.LivingDamaged` (no self/recursive proc) + 2s cooldown |
| `IT-19` | `charm_of_sinking` | necklace | `done` | Toggleable `TRAIT_SINK_IN_WATER` + `TRAIT_NO_WATER_MINE_PENALTY` + `oxygen_bonus +1.5` + underwater fall immunity |
| `IT-20` | `charm_of_shrinking` | necklace | `done` | Toggleable `minecraft:scale -0.50` (`ADD_MULTIPLIED_TOTAL`), persisted across save/relaunch |
| `IT-21` | `cloud_in_a_bottle` | belt | `done` | Server-authoritative 1-per-arc double jump, `PLAYER_FLAG_ON_CLIMBABLE` reset, `safe_fall_distance +3`, sprint/Jump Boost math, exhaustion, stat, sound, spinning 3D cloud |
| `IT-22` | `obsidian_skull` | belt | `done` | Fire Resistance 30s on post-mitigation fire `.LivingDamaged` + 60s cooldown + cooldown overlay |
| `IT-23` | `antidote_vessel` | belt | `done` | Piglin-safe, caps/clears non-infinite `#artifacts:antidote_vessel_cancellable` effects via `entity_effect_ex` `EFFECT_APPLY_REPLACE_SHORTER` + 2s cooldown |
| `IT-24` | `universal_attractor` | belt | `done` | Piglin-safe, toggleable `artifacts:magnetism` V (`SHOW_ICON`), pulls up to 50 items, skips `ED_FLAG_PICKUP_DELAY` and matching thrower UUID |
| `IT-25` | `crystal_heart` | belt | `done` | `minecraft:max_health +10` (30 HP / 15 hearts) |
| `IT-26` | `helium_flamingo` | belt | `done` | `TRAIT_SWIM_IN_AIR` (`Pose.SWIMMING` mid-air flight), `SwimData` charge/deplete/recharge, pop sound, cooldown, keybind (Sprint fallback), 10-bubble HUD, 3D floatie |
| `IT-27` | `chorus_totem` | belt | `done` | `minecraft:death_protection` default component + single-use save from accessory slot or hand, clears effects, 32-block safe teleport, 10 HP, particles, sound, `Ui.display_item_activation` |
| `IT-28` | `warp_drive` | belt | `done` | Non-consuming Ender Pearl throw costing 2 hunger, 20t pearl cooldown, pearl damage immunity, 4-frame glowing 3D overlay |
| `IT-29` | `digging_claws` | hand | `done` | `block_break_speed +30%` and `TRAIT_STAT_BASE_HARVEST_TIER` (`2` = stone tier) |
| `IT-30` | `feral_claws` | hand | `done` | `minecraft:attack_speed +30%` (`ADD_MULTIPLIED_BASE`) |
| `IT-31` | `power_glove` | hand | `done` | `minecraft:attack_damage +4` |
| `IT-32` | `fire_gauntlet` | hand | `done` | Ignites melee target for 8s on `.LivingDamaged`, glowing 3D wide/slim + first-person model |
| `IT-33` | `pocket_piston` | hand | `done` | `minecraft:attack_knockback +0.75`, 3D wide/slim + first-person model with 2px `PLAYER_FLAG_SWINGING` head extension |
| `IT-34` | `vampiric_glove` | hand | `done` | Post-mitigation `.LivingDamaged` melee lifesteal (`20%` of actual HP lost, cap 6) matching `#artifacts:is_melee` |
| `IT-35` | `golden_hook` | hand | `done` | Piglin-safe, `TRAIT_STAT_XP_DROP_MULT` (`+50%`, plus Mimic XP), 3D wide/slim + first-person model |
| `IT-36` | `onion_ring` | hand | `done` | Edible (nutrition 2, triggers `adventurous_eater`), Haste II `6s` per food point restored on `EV_FLAG_ITEM_FINISH_USE` |
| `IT-37` | `pickaxe_heater` | hand | `done` | Auto-smelts `#c:raw_materials` from `#c:ores` via `WorldWrite.loot_actors()` and `WorldRead.match_cooking(COOKING_SMELTING)` (Fortune-preserving, Silk Touch-safe, modded-ore-ready) + XP |
| `IT-38` | `withered_bracelet` | hand | `done` | 30% Wither II (8s) on post-mitigation melee `.LivingDamaged` + 2s cooldown |
| `IT-39` | `aqua_dashers` | shoes | `done` | `TRAIT_WALK_ON_ALL_FLUIDS` while sprinting (`!break_surface_tension`), `artifacts:block.water.step` sound, splash/bubble/lava/flame sprint particles, small/large 3D boots |
| `IT-40` | `bunny_hoppers` | shoes | `done` | `jump_strength +40%`, `safe_fall_distance +10`, `fall_damage_multiplier`, rabbit hurt sound on `.LivingDamaged`, 3D model |
| `IT-41` | `kitty_slippers` | shoes | `done` | `TRAIT_REPEL_CREEPERS` (6-block flee + target veto), `TRAIT_REPEL_PHANTOMS` (16-block sweep abort + cat hiss), cat equip & hurt sounds, 3D model |
| `IT-42` | `running_shoes` | shoes | `done` | Dynamic `+40%` `movement_speed` and `+0.5` `step_height` while sprinting, 3D small/large boots |
| `IT-43` | `snowshoes` | shoes | `done` | `TRAIT_WALK_ON_POWDER_SNOW` + dynamic `+30%` `movement_speed` on snow |
| `IT-44` | `steadfast_spikes` | shoes | `done` | `knockback_resistance +1.0` and `TRAIT_STAT_ICE_SLIP_RESISTANCE` (`1.0` on `#minecraft:ice`) |
| `IT-45` | `flippers` | shoes | `done` | `TRAIT_STAT_SWIM_SPEED_MULT` (`+70%` water travel and `jumpInLiquid`), 3D model |
| `IT-46` | `rooted_boots` | shoes | `done` | `+1` food / `+1.0` sat every 10s on `#artifacts:rooted_boots_grass` + eat sound + Onion Ring hook + `apply_bonemeal` after eating |
| `IT-47` | `strider_shoes` | shoes | `done` | `TRAIT_WALK_ON_LAVA` while sneaking (`!break_surface_tension`) + hot floor/campfire immunity |
| `IT-48` | `whoopee_cushion` | hat | `done` | Equip sound + 12% rising-edge sneak & double-jump fart sound + `artifacts:fart` `GameEvent` (radius 16, sculk vibration frequency 3) |

## 2. 3D Wearable Models (45)

- **45/45 `done`:** All 45 wearables (119 wearable + 4 Mimic = 123 JSON models under `assets/artifacts/models/item/wearable/`) are converted with exact `ModelPart` box-UV coordinates and attached via `Gpu.entity_attachments_set` (26 cached `minecraft:custom_model_data` `MCP1` patches), including `SLIM_ONLY`/`WIDE_ONLY` on both third-person and first-person arm gloves, `ATTACH_FLAG_FULLBRIGHT` overlays (`night_vision_goggles`, `fire_gauntlet`, `pickaxe_heater`, `warp_drive` `ov0..ov3`), `Pocket Piston` 2px extended head on main-arm `PLAYER_FLAG_SWINGING`, small/large boots, `BeltModel` 4-slot `CharmPose`, `ScarfModel` animated cloak, `CloudInABottleModel` spinning/bobbing cloud, cosmetic-slot shadowing, visibility toggle, and `accessories` empty-renderer binding (`artifacts:custom`).

## 3. `MimicEntity` (6)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `MIM-01` | Registration (`14/16 x 14/16`, 60 HP, 0.8 speed, 5 dmg, 0.8 KB res, `MISC`) | `done` | `defs.blood` + `mimic.blood` |
| `MIM-02` | AI (dormancy, 20t throttle, wake, attack, peaceful panic, random face, hop, melee) | `done` | `mimic.blood` (with transient-to-live handle upgrade) |
| `MIM-03` | Projectile deflection (grounded), 4 sounds, 10 XP (`Golden Hook`-scaled), single-drop artifact, `.msav` persistence | `done` | Verified live |
| `MIM-04` | `MimicRenderer` (chest + teeth + tongue, animated `lid`/`bottom`, shadow, hurt overlay, Christmas/April 1 texture) | `done` | `ENT_MOB_RENDERER` + 2-part `ATTACH_BONE_ROOT` + `ATTACH_FLAG_HURT_OVERLAY` + `minecraft:local_time` (`12-24..26`, `04-01`) |
| `MIM-05` | `Enemy` interface, `SoundSource.HOSTILE`, persistent, dormant no-drown/no-fluid-push, silent default sounds | `done` | `ENT_HOSTILE \| ENT_PERSISTENT \| ENT_SILENT_DEFAULT_SOUNDS \| ENT_NO_DROWN \| ENT_NO_FLUID_PUSH` |
| `MIM-06` | `SpawnEggItem` spawner-block right-click, `ENTITY_DATA`, and dispenser support | `done` | `pack.set_item_spawn_egg` (`MSEG`) |

## 4. Underground `Campsite` Worldgen (4)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `CMP-01` | Placement filters (`campsiteCount`, `rarity 1/10`, `minY..maxY`, `environment_scan` 8, `CeilingHeightFilter(6)`, `SurfaceFlatnessFilter(>=6)`) | `done` | `campsite.blood` via `HOOK_CHUNK_GEN` |
| `CMP-02` | Full `CampsiteFeature` (rounded 5x3x5 clear, floor, campfire, barrels or bed+barrel+light, crafting+decor, furnace+chimney) | `done` | Canonical sorted `26.4.1` blockstate strings |
| `CMP-03` | `SuspiciousChestFeature` (minimalist), trapped chest + TNT (`0.125`), dormant Mimic (`mimicChance = 0.3`) | `done` | `campsite.blood` |
| `CMP-04` | Lazy `RandomizableContainer.setBlockEntityLootTable` on placed chests/barrels | `done` | `WorldWrite.set_container_loot_table` (`campsite_chest` & `campsite_barrel`) |

## 5. Loot & Mob Equipment (6)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `LT-01` | 30 vanilla chest injections + `ArtifactRarityAdjustedChance` | `done` | `loot.blood` |
| `LT-02` | 5 archaeology replacements (`archaeologyChance = 1/16`) | `done` | `loot.blood` (`loot_clear` + `loot_add`) |
| `LT-03` | `cow` & `mooshroom` `everlasting_beef` (1/500, player kill, `eternal_steak` on fire) | `done` | `loot.blood` |
| `LT-04` | `artifacts:artifact`, `drinking_hat` (3:1), `artifacts:entities/mimic` single drop | `done` | Respects live `generateAsLoot` |
| `LT-05` | `artifacts:chests/campsite_chest` & 10 `campsite_barrel/*` `26.4.1` JSON tables | `done` | All 108 loot tables parse cleanly on `26.4.1` |
| `LT-06` | Natural-spawn mob artifact equipment (11 humanoid mobs, `0.0015`) | `done` | `SPAWN_KIND_FINALIZE` -> `accessories.api.v1` `SET_SLOT` (with persisted `ART1` v2 `SavedMobEquip` + `S2C_MOB_EQUIP` 3D render + death drop when `accessories` `v0.0.1` has no pre-existing holder) |

## 6. Data, Tags, Recipes, Advancements (6)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `DAT-01` | `data/accessories/tags/item/{hat,necklace,belt,hand,shoes}.json` + `entity/slots.json` | `done` | Verified live with `accessories` `v0.0.1` |
| `DAT-02` | `artifacts` item/block/entity_type/damage_type/mob_effect tags (incl. 47 `repairs_*`) | `done` | `#c:leathers` / `#c:glass_blocks/colorless` optional + vanilla entries |
| `DAT-03` | `minecraft:piglin_loved`, `minecraft:spears`, `enchantable/{equippable,vanishing}`, `c:capturing_not_supported` | `done` | Zero tag warnings |
| `DAT-04` | 3 `eternal_steak` recipes (smelting, smoking, campfire cooking) | `done` | `mrcp2=3` |
| `DAT-05` | 6 advancements (3 gameplay + 3 recipe unlocks, `26.4.1` schema) | `done` | Verified live |
| `DAT-06` | `minecraft:tags/game_event/{vibrations,warden_can_listen}` (`artifacts:fart`) | `done` | Registered via `MGEV` (radius 16, freq 3); verified live on `sculk_sensor` |

## 7. UI, HUD, Audio, Keybinds, Locales, Config (9)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `UI-01` | `artifacts:main` creative tab (icon `bunny_hoppers`, all 49 items) | `done` | Verified live |
| `UI-02` | Config-aware tooltips (`Cosmetic`, `Broken`, `Disabled`, lore, abilities, `When Equipped`, cooldowns) | `done` | Verified live |
| `UI-03` | `CooldownOverlayRenderer` beside hotbar (positive/negative offset) | `done` | Verified live |
| `UI-04` | `HeliumFlamingoOverlay` (10-bubble bar, 3 sprites, pop sound, jitter, offset) | `done` | Verified live |
| `UI-05` | Native 3-tab `kit_vanilla` config screen (`General`, `Client`, `Items (48)` + detail) + `OPEN_CONFIG` + `/artifacts config` | `done` | Verified live at 720p & 3440x1440 (`6.25%` / `0.15%` defaults + durability toggles) |
| `UI-06` | 7 sound events + 7 `.ogg` files + subtitles | `done` | Verified via silent `--audio-wav` |
| `UI-07` | 6 unbound `TBL_KEYBIND`s (`artifacts:artifacts` category) + `/artifacts toggle` | `done` | `defs.blood` + `lib.blood` |
| `UI-08` | All 19 upstream locales (`assets/artifacts/lang/*.json`) | `done` | `mloc2=6470`, 0 em dashes |
| `UI-09` | Optional `canBeDamaged` + `indestructible` (clamp at 1 durability, disable broken use, `minecraft:broken` `_broken` sprites) | `done` | `MITX_FLAG_INDESTRUCTIBLE_AT_ONE` + `ITEM_RT_INDESTRUCTIBLE_{ON,OFF}` + `item_set_default_components_snbt` (`max_damage`) |
