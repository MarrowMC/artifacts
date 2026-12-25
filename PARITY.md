# Artifacts 15.1.3 Parity Matrix

- **Upstream:** `ochotonida/artifacts` `15.1.3` (branch `26.1`, commit `4b67278df94e4d3669119f1abb24a1c3a758afe1`, MIT; `26.3` datapack schema reference `14802e85de9f84b0b6b73934b9722971684ec417`)
- **Target:** Standalone Marrow (`snap-bb690a97`, `SDK_SCHEMA_HASH = 0xEFD215AE648041DD`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`, co-loaded with `MarrowMC/accessories` (`accessories.api.v1`)
- **Status:** `BLOCKED_ON_CORE` (untagged working slice; `0` stubs, `0` `todo`, `0` workarounds)

## Summary

| Category | Total | `done` | `blocked` | Notes |
| --- | ---: | ---: | ---: | --- |
| Items & registration (49) | 49 | 23 | 26 | All 49 items register & render; 26 have 1+ sub-ability awaiting `GAP-ART-01..08` |
| 3D wearable models (45) | 45 | 44 | 1 | All 45 (115 JSONs) render live; slim first-person glove filter & Pocket Piston swing extension await `GAP-ART-08` |
| Entity (`MimicEntity`) | 6 | 3 | 3 | AI, sounds, deflection, XP, single-drop done; `MobRenderer`, `Enemy`/metadata, `SpawnEggItem` spawner bind blocked |
| Worldgen (`Campsite`) | 4 | 3 | 1 | Full & minimalist placement + filters + dormant mimic done; lazy `setBlockEntityLootTable` blocked |
| Loot & mob equipment | 6 | 5 | 1 | 30 chests, 5 archaeology, cow/mooshroom, mimic, campsite bonus done; natural mob spawn equip blocked |
| Data, tags, recipes, advancements | 6 | 5 | 1 | 3 recipes, 6 advancements, 47 repair tags, `accessories` tags done; `game_event` tags await `GAP-ART-08` |
| UI, HUD, tooltips, audio, keybinds, i18n, config | 9 | 8 | 1 | Config screen, tooltips, cooldown & flamingo HUD, 7 sounds, 6 keybinds, 19 locales done; optional durability clamping blocked |
| **Total** | **125** | **91** | **34** | **72.8% complete; 0 `todo`, 0 stubs** |

## 1. Items & Abilities (49)

| ID | Item | Slot | Status | Notes / Gap |
| --- | --- | --- | --- | --- |
| `IT-00` | `mimic_spawn_egg` | misc | `blocked:GAP-ART-02` | 3D chest-with-teeth icon, `useOn` spawn, dispenser spawn done; vanilla `SpawnEggItem` spawner-block binding & `ENTITY_DATA` blocked |
| `IT-01` | `umbrella` | hand | `blocked:GAP-ART-01,03,08` | Slow-fall `gravity -0.875` + `MOVE_NO_FALL_DAMAGE` + 3D model + weapon stats done; `BLOCKS_ATTACKS`, `PIERCING_WEAPON`, `SWING_ANIMATION`, `ATTACK_RANGE`, `EQUIPPABLE(OFFHAND)`, `SpearAnimations` upright pose, `isInRain`, `clientIsFloating`, `USING_ITEM`/`SWINGING` blocked |
| `IT-02` | `everlasting_beef` | hand | `done` | Nutrition 3 / sat 0.3, non-consuming `EV_FLAG_ITEM_FINISH_USE` (no-dupe), 15s cooldown, cow/mooshroom 1/500 drop |
| `IT-03` | `eternal_steak` | hand | `done` | Nutrition 8 / sat 0.8, non-consuming (no-dupe), 15s cooldown, 3 cooking recipes, burning cow/mooshroom drop |
| `IT-04` | `plastic_drinking_hat` | hat | `blocked:GAP-ART-01` | Item, 3D model, tooltip, config done; per-entity `eating_speed` / `drinking_speed` in `LivingEntity.startUsingItem` blocked |
| `IT-05` | `novelty_drinking_hat` | hat | `blocked:GAP-ART-01` | Item, 3D model, lore tooltip, config done; per-entity `eating_speed` / `drinking_speed` blocked |
| `IT-06` | `snorkel` | hat | `blocked:GAP-ART-04` | Water Breathing 30s (or infinite) + `PLAYER_FLAG_UNDER_WATER` check done; `showIcon` (`GAP-ART-04`) blocked |
| `IT-07` | `night_vision_goggles` | hat | `blocked:GAP-ART-01` | Toggleable Night Vision + glowing 3D overlay done; `GameRenderer.nightVisionScale` (`0.15`, no flicker) blocked |
| `IT-08` | `villager_hat` | hat | `blocked:GAP-ART-01` | Item, 3D model, tooltip, config done; `Villager.updateSpecialPrices` reputation bonus (`+75`) blocked |
| `IT-09` | `superstitious_hat` | hat | `blocked:GAP-ART-01` | `entity_set_traits` Looting count bonus done; `LootItemRandomChanceWithEnchantedBonusCondition` rare-drop hook blocked |
| `IT-10` | `cowboy_hat` | hat | `done` | Dynamic `+40%` `movement_speed` on ridden `PlayerVitals.vehicle`, removed cleanly on dismount/unequip/leave |
| `IT-11` | `anglers_hat` | hat | `blocked:GAP-ART-01` | Item, 3D model, tooltip, config done; `EnchantmentHelper.getFishingLuckBonus` & `getFishingTimeReduction` blocked |
| `IT-12` | `lucky_scarf` | necklace | `done` | `entity_set_traits` Fortune bonus (`+1`, `ApplyBonusCount`), animated 3D scarf + cloak |
| `IT-13` | `scarf_of_invisibility` | necklace | `blocked:GAP-ART-01` | Toggleable Invisibility + `hideWhenInvisible` done; `hidesEffectParticles` (`LivingEntity.tickEffects`) blocked |
| `IT-14` | `cross_necklace` | necklace | `blocked:GAP-ART-01` | Piglin-safe, cooldown, 3D model done; `Entity.setInvulnerableTime` bonus (`+20` ticks) blocked |
| `IT-15` | `panic_necklace` | necklace | `done` | Speed I (8s) on hurt + 2s cooldown + cooldown overlay (note: post-armor `actuallyHurt` refinement in `GAP-ART-07`) |
| `IT-16` | `shock_pendant` | necklace | `done` | Lightning immunity + 25% `minecraft:lightning_bolt` strike when `sees_sky` + 2s cooldown |
| `IT-17` | `flame_pendant` | necklace | `done` | 40% ignite attacker (10s) + optional wearer Fire Resistance + 2s cooldown |
| `IT-18` | `thorn_pendant` | necklace | `done` | 50% `minecraft:thorns` `2..=6` damage (no self/recursive proc) + 2s cooldown |
| `IT-19` | `charm_of_sinking` | necklace | `blocked:GAP-ART-01` | Toggleable `oxygen_bonus +1.5` + underwater fall immunity done; disable swimming/buoyancy & underwater mining speed penalty blocked |
| `IT-20` | `charm_of_shrinking` | necklace | `done` | Toggleable `minecraft:scale -0.50` (`ADD_MULTIPLIED_TOTAL`), verified live (`0.5` -> `1.0` -> persisted on reload) |
| `IT-21` | `cloud_in_a_bottle` | belt | `blocked:GAP-ART-08` | Server-authoritative 1-per-arc double jump, `safe_fall_distance +3`, sprint/Jump Boost math, exhaustion, stat, sound, spinning 3D cloud done; `PLAYER_FLAG_ON_CLIMBABLE` ladder reset blocked |
| `IT-22` | `obsidian_skull` | belt | `done` | Fire Resistance 30s on fire damage + 60s cooldown + cooldown overlay (verified live) |
| `IT-23` | `antidote_vessel` | belt | `blocked:GAP-ART-04` | Piglin-safe, 9-effect cap + 2s cooldown wired; `rtw_player_effect` drops `duration <= 0` for vanilla-applied effects |
| `IT-24` | `universal_attractor` | belt | `blocked:GAP-ART-08` | Piglin-safe, toggleable `artifacts:magnetism` V, pulls up to 50 items (verified live); `ItemEntity.hasPickUpDelay()` & `thrower` UUID blocked |
| `IT-25` | `crystal_heart` | belt | `done` | `minecraft:max_health +10` (verified live: 30 HP / 15 hearts) |
| `IT-26` | `helium_flamingo` | belt | `blocked:GAP-ART-01` | `SwimData` charge/deplete/recharge, pop sound, cooldown, keybind, 10-bubble HUD, 3D floatie done; real mid-air `Pose.SWIMMING` physics blocked |
| `IT-27` | `chorus_totem` | belt | `done` | Single-use save from accessory slot or hand (denies `accessories` vanilla totem handler), clears effects, 32-block safe teleport, 10 HP, particles, sound, `Ui.display_item_activation` (verified live) |
| `IT-28` | `warp_drive` | belt | `done` | Non-consuming Ender Pearl throw costing 2 hunger (`spawn_entity_nbt` with `Owner` + `Motion`), 20t pearl cooldown, pearl damage immunity, 4-frame glowing 3D overlay |
| `IT-29` | `digging_claws` | hand | `blocked:GAP-ART-01` | `block_break_speed +30%` done (verified live: 130%); per-player `Player.hasCorrectToolForDrops` base tool tier (`STONE`) blocked |
| `IT-30` | `feral_claws` | hand | `done` | `minecraft:attack_speed +30%` (`ADD_MULTIPLIED_BASE`) |
| `IT-31` | `power_glove` | hand | `done` | `minecraft:attack_damage +4` (verified live: 6 with Umbrella) |
| `IT-32` | `fire_gauntlet` | hand | `done` | Ignites melee target for 8s (`entity_set_fire`), glowing 3D wide/slim + first-person model |
| `IT-33` | `pocket_piston` | hand | `done` | `minecraft:attack_knockback +0.75`, 3D wide/slim + first-person model |
| `IT-34` | `vampiric_glove` | hand | `blocked:GAP-ART-07` | Melee lifesteal (`20%`, cap 6) wired; exact post-armor `actuallyHurt` `damageDealt` & separate `damage_type_hash` blocked |
| `IT-35` | `golden_hook` | hand | `blocked:GAP-ART-01` | Piglin-safe, 3D model, tooltip, config done; `LivingEntity.dropExperience` `+50%` multiplier blocked |
| `IT-36` | `onion_ring` | hand | `done` | Edible (nutrition 2, triggers `adventurous_eater`), Haste II `6s` per food point restored on `EV_FLAG_ITEM_FINISH_USE` |
| `IT-37` | `pickaxe_heater` | hand | `blocked:GAP-ART-06` | Vanilla raw iron/copper/gold auto-smelt (Fortune-preserving, Silk Touch-safe) + XP done; `LootContextInfo.this_entity_id` & `RecipeType.SMELTING` lookup for modded ores blocked |
| `IT-38` | `withered_bracelet` | hand | `done` | 30% Wither II (8s) on melee hit + 2s cooldown |
| `IT-39` | `aqua_dashers` | shoes | `blocked:GAP-ART-01` | Item, 3D small/large winged boots, tooltip, config, `break_surface_tension` done; `canStandOnFluid` (all fluids while sprinting) + step sound/particles blocked |
| `IT-40` | `bunny_hoppers` | shoes | `done` | `jump_strength +40%`, `safe_fall_distance +10`, `fall_damage_multiplier`, rabbit hurt sound, 3D model |
| `IT-41` | `kitty_slippers` | shoes | `blocked:GAP-ART-01` | Cat equip & hurt sounds, 3D model done; Creeper `AvoidEntityGoal` + target veto & Phantom sweep abort/hiss blocked |
| `IT-42` | `running_shoes` | shoes | `done` | Dynamic `+40%` `movement_speed` and `+0.5` `step_height` while sprinting, 3D small/large boots |
| `IT-43` | `snowshoes` | shoes | `done` | `TRAIT_WALK_ON_POWDER_SNOW` + dynamic `+30%` `movement_speed` on snow |
| `IT-44` | `steadfast_spikes` | shoes | `blocked:GAP-ART-01` | `knockback_resistance +1.0` done; `#minecraft:ice` `Block.getFriction` slip resistance blocked |
| `IT-45` | `flippers` | shoes | `blocked:GAP-ART-01` | Item, 3D model, tooltip, config done; `travelInWater` + `jumpInLiquid` swim speed (`+70%`) blocked |
| `IT-46` | `rooted_boots` | shoes | `done` | `+1` food / `+1.0` sat every 10s on `#artifacts:rooted_boots_grass` + eat sound + Onion Ring hook + `apply_bonemeal` after eating |
| `IT-47` | `strider_shoes` | shoes | `blocked:GAP-ART-01` | Hot floor / campfire immunity done (verified live); `canStandOnFluid` (lava while sneaking) blocked |
| `IT-48` | `whoopee_cushion` | hat | `blocked:GAP-ART-08` | Equip sound + 12% rising-edge sneak & double-jump fart sound + 3D model done; `artifacts:fart` `GameEvent` (vibration freq 3) blocked |

## 2. 3D Wearable Models (45)

- **44/45 `done`:** All 45 wearables (115 JSON models under `assets/artifacts/models/item/wearable/`) are converted with exact `ModelPart` box-UV coordinates and attached via `Gpu.entity_attachments_set` (`rz = 180`, `DISPLAY_CTX_NONE`, 20 cached `minecraft:custom_model_data` `MCP1` patches), including wide/slim gloves, `ATTACH_FLAG_FULLBRIGHT` overlays (`night_vision_goggles`, `fire_gauntlet`, `pickaxe_heater`, `warp_drive` `ov0..ov3`), small/large boots (`aqua_dashers`, `running_shoes`, `rooted_boots`, `strider_shoes`), `BeltModel` 4-slot `CharmPose`, `ScarfModel` animated cloak, `CloudInABottleModel` spinning/bobbing cloud, cosmetic-slot shadowing, visibility toggle, and `accessories` empty-renderer binding (`artifacts:custom`).
- **1/45 `blocked:GAP-ART-08`:** `Mc264Wearables.onSubmitFirstPersonHand` does not filter `SLIM_ONLY`/`WIDE_ONLY` (so slim-arm players see the wide glove in first person until the 4-line host fix lands), and `PocketPistonModel` swing extension awaits `PLAYER_FLAG_SWINGING` / `swingTime`.

## 3. `MimicEntity` (6)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `MIM-01` | Registration (`14/16 x 14/16`, 60 HP, 0.8 speed, 5 dmg, 0.8 KB res, `MISC`) | `done` | `defs.blood` + `mimic.blood` |
| `MIM-02` | AI (dormancy, 20t throttle, wake, attack, peaceful panic, random face, hop, melee) | `done` | `mimic.blood` |
| `MIM-03` | Projectile deflection (grounded), 4 sounds, 10 XP, single-drop artifact, `.msav` persistence | `done` | Verified live (`ART_CHECK_ADV_MIMIC_OK`, `ART_CHECK_MIMIC_DROP_OK`) |
| `MIM-04` | `MimicRenderer` (chest + teeth, animated `lid`/`bottom`, shadow `0.45`, hurt flash, Christmas/April 1 texture) | `blocked:GAP-ART-02` | `Mc264Adapter` binds `NoopRenderer` to all `MarrowEntity` types |
| `MIM-05` | `Enemy` interface, `SoundSource.HOSTILE`, `removeWhenFarAway = false`, dormant `isPushedByFluid`/`decreaseAirSupply`, suppress generic hurt/death sound | `blocked:GAP-ART-02` | `MarrowEntity` lacks these flags/overrides |
| `MIM-06` | `SpawnEggItem` spawner-block right-click & `ENTITY_DATA` | `blocked:GAP-ART-02` | `Mc264ItemProps` has no `SpawnEggItem` path |

## 4. Underground `Campsite` Worldgen (4)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `CMP-01` | Placement filters (`campsiteCount`, `rarity 1/10`, `minY..maxY`, `environment_scan` 8, `CeilingHeightFilter(6)`, `SurfaceFlatnessFilter(>=6)`) | `done` | `campsite.blood` via `HOOK_CHUNK_GEN` |
| `CMP-02` | Full `CampsiteFeature` (rounded 5x3x5 clear, floor cobbling/oak planks, campfire, barrels or bed+barrel+light, crafting+decor, furnace+chimney) | `done` | Exact `campsite.json` weighted palettes |
| `CMP-03` | `SuspiciousChestFeature` (minimalist), trapped chest + TNT (`0.125`), dormant Mimic (`mimicChance = 0.3`) | `done` | `campsite.blood` |
| `CMP-04` | Lazy `RandomizableContainer.setBlockEntityLootTable` on placed chests/barrels | `blocked:GAP-ART-05` | No `WorldWrite.set_container_loot_table` opcode |

## 5. Loot & Mob Equipment (6)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `LT-01` | 30 vanilla chest injections + `ArtifactRarityAdjustedChance` | `done` | `loot.blood`; verified live (`ART_CHECK_LOOT_BONUS_OK`) |
| `LT-02` | 5 archaeology replacements (`archaeologyChance = 1/16`) | `done` | `loot.blood` (`loot_clear` + `loot_add`) |
| `LT-03` | `cow` & `mooshroom` `everlasting_beef` (1/500, player kill, `eternal_steak` on fire) | `done` | `loot.blood` |
| `LT-04` | `artifacts:artifact`, `drinking_hat` (3:1), `artifacts:entities/mimic` single drop | `done` | Respects live `generateAsLoot` |
| `LT-05` | `artifacts:chests/campsite_chest` & 10 `campsite_barrel/*` `26.4.1` JSON tables | `done` | All 108 loot tables parse cleanly on `26.4.1` |
| `LT-06` | Natural-spawn mob artifact equipment (11 humanoid mobs, `0.0015`) | `blocked:GAP-ART-08` | `roll_mob_equipment` done; `HOOK_ENTITY_SPAWN` is pre-spawn only (no `entity_id`/`uuid`) |

## 6. Data, Tags, Recipes, Advancements (6)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `DAT-01` | `data/accessories/tags/item/{hat,necklace,belt,hand,shoes}.json` + `entity/slots.json` | `done` | Verified live with `accessories` |
| `DAT-02` | `artifacts` item/block/entity_type/damage_type/mob_effect tags (incl. 47 `repairs_*`) | `done` | `#c:leathers` / `#c:glass_blocks/colorless` marked optional + vanilla entries |
| `DAT-03` | `minecraft:piglin_loved`, `enchantable/{equippable,vanishing}`, `c:capturing_not_supported` | `done` | Zero tag warnings |
| `DAT-04` | 3 `eternal_steak` recipes (smelting, smoking, campfire cooking) | `done` | `mrcp2=3`, recipe unlock toast verified live |
| `DAT-05` | 6 advancements (3 gameplay + 3 recipe unlocks, `26.4.1` schema) | `done` | `amateur_archaeologist` & `chest_slayer` verified live |
| `DAT-06` | `minecraft:tags/game_event/{vibrations,warden_can_listen}` (`artifacts:fart`) | `blocked:GAP-ART-08` | Omitted until `GameEvent` registration exists to keep `--strict-logs` clean |

## 7. UI, HUD, Audio, Keybinds, Locales, Config (9)

| ID | Feature | Status | Notes |
| --- | --- | --- | --- |
| `UI-01` | `artifacts:main` creative tab (icon `bunny_hoppers`, all 49 items) | `done` | Verified live (`15_creative_tab_720p.png`) |
| `UI-02` | Config-aware tooltips (`Cosmetic`, `Broken`, `Disabled`, lore, abilities, `When Equipped`, cooldowns) | `done` | Verified live (`05`, `06`) |
| `UI-03` | `CooldownOverlayRenderer` beside hotbar (positive/negative offset) | `done` | Verified live (`09_cooldown_overlay_720p.png`) |
| `UI-04` | `HeliumFlamingoOverlay` (10-bubble bar, 3 sprites, pop sound, jitter, offset) | `done` | `hud.blood` |
| `UI-05` | Native 3-tab `kit_vanilla` config screen (`General`, `Client`, `Items (48)` + detail) + `OPEN_CONFIG` + `/artifacts config` | `done` | Verified live at 720p & 3440x1440 |
| `UI-06` | 7 sound events + 7 `.ogg` files + subtitles | `done` | Silent WAV verified (`mean -24.7 dB`, `max -1.1 dB`) |
| `UI-07` | 6 unbound `TBL_KEYBIND`s (`artifacts:artifacts` category) + `/artifacts toggle` | `done` | `defs.blood` + `lib.blood` |
| `UI-08` | All 19 upstream locales (`assets/artifacts/lang/*.json`) | `done` | `mloc2=6470`, 0 em dashes |
| `UI-09` | Optional `canBeDamaged` + `indestructible` (clamp at 1 durability, disable `CONSUMABLE`/`BLOCKS_ATTACKS`, `artifacts:needs_repair`) | `blocked:GAP-ART-03` | Default `canBeDamaged = false` upstream; `minecraft:broken` wired for `_broken` sprites |
