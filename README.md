# Artifacts (Unofficial Marrow Port)

An **unofficial, clean-room Marrow port** of [Artifacts](https://github.com/ochotonida/artifacts) (`15.1.3`, MIT, by Wouter Pauwels / `ochotonida` and contributors) for unmodified vanilla Minecraft `26.4.1`, written in Blood `0.0.22` and integrated with [`MarrowMC/accessories`](https://github.com/MarrowMC/accessories) via `accessories.api.v1`.

Not made by, endorsed by, or affiliated with Wouter Pauwels or the upstream contributors.

## Status

**Working slice (untagged, awaiting Marrow core primitives before `v0.0.1`).** See [`PARITY.md`](./PARITY.md) for the full item-by-item parity matrix and remaining `GAP-ART-01..08` core gaps.

### What works live on Minecraft `26.4.1` (co-loaded with `accessories`)

- **All 49 items** (1 spawn egg, 3 handheld, 45 wearables) in the `Artifacts` creative tab (`artifacts:main`, icon `artifacts:bunny_hoppers`), with `RARITY_RARE` and `ITEM_FIREPROOF` on all 48 artifacts, plus 3 `eternal_steak` cooking recipes and 6 advancements (including `Amateur Archaeologist`, `Adventurous Eater`, and `Chest Slayer`).
- **All 45 3D wearable models** (115 cuboid model JSONs converted from upstream `ModelPart` meshes, wide/slim arms, glowing overlays for Night Vision Goggles, Fire Gauntlet, Pickaxe Heater, and 4-frame Warp Drive, small/large boots, animated scarf tail and Cloud in a Bottle, first-person arm gloves, cosmetic overrides, and slot visibility) rendered via `Gpu.entity_attachments_set` and `minecraft:custom_model_data`.
- **`accessories.api.v1` + `accessories.events.v1` IPC:** Registers all 45 `AccessorySpec` entries (equip sounds + `hide_default_render`), binds `data/accessories/tags/item/{hat,necklace,belt,hand,shoes}.json` and `data/artifacts/accessories/entity/slots.json`, reacts to `SLOT_CHANGED`, and reserves `artifacts:chorus_totem` from vanilla Totem-of-Undying handling.
- **Working abilities:** Static and dynamic `AttributeInstance` modifiers (Crystal Heart, Charm of Shrinking, Charm of Sinking oxygen, Cloud in a Bottle, Bunny Hoppers, Digging Claws speed, Feral Claws, Power Glove, Pocket Piston, Steadfast Spikes knockback, Running Shoes, Snowshoes, Cowboy Hat mount speed, Umbrella slow-fall gravity), retained traits (Piglin-safe, Powder Snow walk, Lucky Scarf Fortune, Superstitious Hat Looting count), ticking effects (Snorkel, Night Vision Goggles, Scarf of Invisibility, Universal Attractor `artifacts:magnetism` item pull), Rooted Boots, Whoopee Cushion, Cloud in a Bottle double jump, Everlasting Beef and Eternal Steak (non-consuming, no-dupe, cooldown), Onion Ring, Warp Drive, Chorus Totem (single-use save, clear effects, random 32-block teleport, 10 HP, activation animation), combat immunities and procs (Shock/Flame/Thorn Pendants, Panic Necklace, Obsidian Skull, Fire Gauntlet, Vampiric Glove, Withered Bracelet, Strider Shoes hot floor, Bunny/Kitty hurt sounds), and Pickaxe Heater vanilla raw-ore smelting.
- **Loot, Mimic AI, and Campsites:** All 30 vanilla chest injections, 5 archaeology replacements, cow/mooshroom Everlasting Beef (Eternal Steak when on fire), `artifacts:artifact` and `artifacts:entities/mimic` single-drop rolls with live `artifactRarity` and `generateAsLoot`, server-side `MimicEntity` AI/sounds/projectile deflection/XP/spawn-egg placement and dispensing, and deterministic Overworld `HOOK_CHUNK_GEN` campsite placement.
- **UI, HUD, audio, and config:** Config-aware tooltips, hotbar cooldown overlay, 10-bubble Helium Flamingo HUD overlay, 7 sound events (all 7 `.ogg` assets), 6 unbound keybinds, 19 locales, `/artifacts config` and `/artifacts toggle <ability>`, `SCREEN_EVENT_OPEN_CONFIG`, and a native 3-tab `kit_vanilla` config screen (`General`, `Client`, `Items (48)`).

### Remaining Marrow core gaps (no hacks or stubs)

- `GAP-ART-01`: Extended wearable traits and per-entity stat scalars (fluid walking for Aqua-Dashers/Strider Shoes, mid-air swimming/sinking for Helium Flamingo/Charm of Sinking, Flippers swim speed, Steadfast Spikes ice friction, Drinking Hats eat/drink speed, Cross Necklace `invulnerableTime`, Villager Hat reputation, Angler's Hat fishing luck/lure, Superstitious Hat rare-drop Looting condition, Digging Claws base harvest tier, Golden Hook XP multiplier, Umbrella rain block and anti-fly-kick, Scarf hide-all-effect-particles, Night Vision Goggles `nightVisionScale`, Kitty Slippers creeper flee and phantom sweep abort).
- `GAP-ART-02`: `MarrowEntity` custom `MobRenderer` (chest + teeth + Christmas texture + shadow + hurt flash), `Enemy`/persistence/sound/dormant-fluid metadata, and `SpawnEggItem` spawner binding for `artifacts:mimic`.
- `GAP-ART-03`: Default/runtime `DataComponents` for Umbrella (`BLOCKS_ATTACKS`, `PIERCING_WEAPON`, `SWING_ANIMATION`, `ATTACK_RANGE`, `MINIMUM_ATTACK_CHARGE`, `DAMAGE_TYPE`, `EQUIPPABLE` offhand, `SpearAnimations` upright pose), `DEATH_PROTECTION`, and optional indestructible-at-1-durability clamping.
- `GAP-ART-04`: Zero-ABI `rtw_player_effect` fix so `duration_ticks <= 0` removes vanilla-applied effects (Antidote Vessel) plus `showIcon` flag on `CMD_EFFECT_SYNC`.
- `GAP-ART-05`: `WorldWrite.set_container_loot_table` (`RandomizableContainer.setBlockEntityLootTable`) for lazy campsite chest/barrel loot tables.
- `GAP-ART-06`: `LootContextInfo` actor entity ID and server-side `RecipeType.SMELTING` lookup for modded ores (Pickaxe Heater).
- `GAP-ART-07`: Separate `damage_type_hash` and post-mitigation `actuallyHurt` flag on `HOOK_COMBAT_DAMAGE`.
- `GAP-ART-08`: `Mc264Wearables.onSubmitFirstPersonHand` `SLIM_ONLY`/`WIDE_ONLY` filter, `ItemEntity` pickup-delay/thrower fields, `GameEvent` (`artifacts:fart` vibration frequency 3), post-spawn `EntitySpawnEvent` entity ID for natural mob artifact equipment, and `PLAYER_FLAG_{ON_CLIMBABLE,USING_ITEM,SWINGING}`.

## License & Attribution

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream `ochotonida/artifacts` (`15.1.3`, commit `4b67278df94e4d3669119f1abb24a1c3a758afe1`): MIT, `Copyright (c) 2019 Wouter Pauwels` ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
