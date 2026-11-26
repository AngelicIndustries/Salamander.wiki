# Custom entity models (CEM)

Salamander loads OptiFine-format `.jem` models, `.jpm` parts, animations, and model-selection `.properties` from resource packs, in OptiFine's `optifine/cem/` and EMF's `emf/cem/` folders. CEM is independent of GeckoLib and Citadel: packs replace models of existing entities, vanilla or from other mods; they do not create new entities or convert arbitrary GeckoLib assets into resource-pack replacements.

## Installing resource packs

Place the original resource-pack ZIPs in your instance's `resourcepacks` folder and enable them in Minecraft's resource-pack list.

For [Fresh Animations: Spiders 2.2](https://modrinth.com/resourcepack/fresh-animations-spiders/version/2.2.0), place it above [Fresh Animations 1.10.5](https://modrinth.com/resourcepack/fresh-animations/version/1.10.5). The spider extension imports animation parts from the base pack, so both are needed. All of Fresh Animations 1.11.2 loads as well.

Current vanilla texture names are mapped to their 1.7.10 counterparts for existing targets, respecting resource-pack priority. Legacy villager profession clothes are retained when a modern pack supplies only the base skin.

Models load as in EMF: an animation naming a missing part, an expression that can't be parsed, or an unknown attachment is skipped with a warning in the log, and the rest of the model loads.

## Configuration and rendering

CEM and emissive textures work without Angelica. Angelica and shaders are also supported. Chests, signs and skulls that Angelica draws from its cached meshes still take pack models and emissive textures.

Settings are in the `cem` category of `config/salamander/salamander.cfg`, and in the config screen's **Custom entity models** button. Reload resources after changing model or emissive settings.

| Setting | Default | Purpose |
| --- | --- | --- |
| `hooks` | `true` | Install the CEM hooks at all; needs a restart. When off, no CEM code runs: pack models, player models, random and emissive textures are ignored. Player skins and GeckoLib models keep working. |
| `enabled` | `true` | Load custom entity models from resource packs. |
| `playerModels` | `true` | Load player models, capes, and EFR elytra from player packs. |
| `emissiveTextures` | `true` | Render emissive textures. |
| `compiledAnimations` | `true` | Compile pack animations to JVM bytecode instead of interpreting them. Same results, less CPU. |
| `batchedGeometry` | `true` | Draw each part tree of a pack model in as few draws as possible. Player models with skin layers keep per-part draws. |
| `angelicaBatching` | `true` | With Angelica's entity batching on, hand pack model parts to Angelica's batcher, as vanilla parts are. |
| `exportModels` | `false` | Write other mods' and vanilla mobs' entity models as `.jem` files; see [Model exporter](#model-exporter). |
| `serverAnimationSignals` | `true` | Synchronize aggression and melee-attack signals when both client and server support Salamander's CEM channel. |

With `angelicaBatching`, Angelica keeps batching the renderers that draw pack models. With 100 Fresh Animations cows, draw calls per frame dropped from 509 to 24, for 11% more FPS, 31% more under shaders. It needs an Angelica with its entity batching API; with older Angelicas, pack models draw as before. Turned on in game, it reaches renderers Angelica already stopped batching only after a restart.

Removing the models or disabling CEM restores native rendering. Malformed models fall back to the native renderer and produce a resource-specific log message. Beds use client rendering proxies; they do not add tile entities to saved worlds.

## Optional server support

CEM works without Salamander on the server. When both sides support its optional CEM channel, the server supplies aggression and melee-attack signals. Otherwise the pack uses client-observable inputs, and attack-specific animation can be less accurate.

Disable synchronization with `cem.serverAnimationSignals`. This feature does not alter AI or combat.

## Supported targets

The target set covers vanilla 1.7.10, the corresponding entities in Et Futurum Requiem, and other mods' entities. Newer Minecraft entities without a 1.7.10 implementation are deliberately left unmapped.

| Targets | Coverage |
| --- | --- |
| Vanilla living entities | All CEM mob targets, including giant, dragon, horse variants, and native wool, saddle, armor, collar, slime, and charge layers |
| Vanilla vehicles and projectiles | Boat, minecart variants, end crystal, arrow, wither skull, and lead knot |
| Vanilla blocks | Single/double/trapped/ender chests, signs, five skull types, enchanting books, and beds |
| Et Futurum Requiem | Fox, bee, rabbit, endermite, husk, stray and outer layer, zombie villager, shulker, shulker bullet, armor stand (`armor_stand_small` for small ones), mooshroom, snow golem, dragon, crystal, tipped arrow, boats/chest boats/rafts/chest rafts, wood signs, banners, shulker boxes, and dyed beds |
| Other mods | Living entities, projectiles and vehicles; see [Other mods' entities](#other-mods-entities) |
| Armor | EMF's armor models; see [Armor models](#armor-models) |

## Other mods' entities

As in EMF, another mod's entity takes the pack model `assets/<modid>/optifine/cem/<entity_name>.jem`, with no code in that mod. `emf/cem/` works too, as does EMF's older `assets/minecraft/optifine/cem/modded/<modid>/<entity_name>.jem`.

* `<modid>` and `<entity_name>` come from the entity's Forge registration, in lower snake case: `WildBoar` is `wild_boar`, `TFKobold` is `tf_kobold`.
* Entities registered under a global ID, as older mods do, use their entity list name under the mod whose packages hold the class. A `modid.Name` name loses its `modid.` prefix.
* Parts are named after the model's fields, since 1.7.10 models have no part names of their own.
* Mods can name their parts differently, or send an entity to another model, through the [mod API](#for-mod-developers).

### Model exporter

With `cem.exportModels=true`, each other mod's entity model, and each vanilla mob's, is written the first time it is drawn to `salamander/cem-export/<modid>/<entity_name>.jem` in the game directory (`minecraft` for vanilla). The files hold part names, pivots, boxes and texture coordinates, open in Blockbench, and load back as the same model: a starting point for packs. The log names each file written. Rotations are left out; the game's own animation poses the parts.

## Armor models

Biped armor uses EMF's armor models when a pack has them, most specific first. For a baby zombie's leggings: `zombie_baby_inner_armor`, `zombie_inner_armor`, `baby_inner_armor`, `inner_armor`; the other armor pieces use `outer_armor` alike.

* Players use `player_...`, and slim players `player_slim_...` then `player_...`.
* Small armor stands use `armor_stand_small_...`.
* Zombified piglins fall back to the piglin's armor models.

Armor takes the wearer's pack model pose.

## Attachments

Packs place items and blocks at OptiFine's and EMF's attachment points: `left_handheld_item` and `right_handheld_item`, `head_item` (skulls and pumpkins on heads), `witch_item` (the witch's potion), `enderman_block`, and `fox_item` (Et Futurum's fox).

## Emissive textures

As in ETF, an emissive texture glows on every entity and block entity, with or without a pack model. It sits next to the texture it belongs to, named with the `_e` suffix (`cow_e.png`), or the pack's own suffix from `suffix.emissive` in `assets/minecraft/optifine/emissive.properties`. Random textures use the mask belonging to the selected variant.

It is drawn as in ETF's default mode: the model's cut-out layer at full brightness over the model. It stays opaque under shaders.

## Animations

Animations use OptiFine's expressions and EMF's additions:

* Functions: `keyframe`, `keyframeloop`, all easings, `catmullrom`, `hermite`, `cubicbezier`, `quadbezier`, `degdiff`, `raddiff`, `catch`, `randomb`, `e`, `nan`, and `nbt()`. `random(seed)` gives OptiFine's values.
* Variables: `global_var`, `global_varb`, `height_above_ground`, `is_hovered`, `is_player_first_person`, `is_player_third_person`, `is_player_third_person_reversed`, and the player variables listed on [Player models](Player-Models).
* Render properties: `render.shadow_*`, `render.leash_offset_*`, `render.leash_holder_offset_*` and `render.fire_*`.
* `sizeAddX`, `sizeAddY` and `sizeAddZ` on boxes.

## Compatibility limits

[Player models](Player-Models) covers Just Expressions and Fresh Moves, including capes and EFR elytra. [Random entity textures](Random-Entity-Textures) covers numbered variants and texture-selection rules.

Animation inputs or rule facts for mechanics absent from 1.7.10, such as glowing entities or villager trade levels, retain their unavailable/default values.

## For mod developers

`industries.angelic.salamander.api.cem.CemApi` lets other mods extend pack models, as EMF's animation API does. Register on the client during initialization: models compile when resource packs load, and only see what is registered by then. Draw-time calls arrive on the render thread.

| Method | Purpose |
| --- | --- |
| `registerEntity(entityClass, model)` | Draw entities of this exact class with the pack model `model`: `"mymod:wild_boar"` for `assets/mymod/optifine/cem/wild_boar.jem`, or a vanilla name such as `"zombie"` to share its packs. |
| `registerParts(modelClass, parts)` | Name a model's parts for packs, in place of its field names. |
| `registerVariable(modId, name, value)` | An animation variable read for the entity or block entity being drawn. |
| `registerFunction(modId, name, method)` | An animation function: a public static method taking and returning doubles. |
| `pauseAnimations(subject)`, `pauseAnimations(subject, parts...)`, `resumeAnimations(subject)` | Pause a pack model's animations for an entity or block entity, whole or by part; paused parts keep their vanilla pose. |
| `registerPauseCondition(predicate)` | Pause the animations of everything the predicate holds for. |
| `lockToVanillaModel(subject)`, `unlockFromVanillaModel(subject)`, `registerVanillaModelCondition(predicate)` | Keep an entity or block entity on its vanilla model, whatever the packs hold. |
| `registerAnimationHook(hook)` | An `AnimationHook` around every animation run: `onAnimationStart` can cancel a run, leaving the vanilla pose for that frame; `onAnimationEnd`; `onPoseCopy` before armor takes its wearer's pose. |
| `currentSubject()` | The entity or block entity whose model is being drawn. |
| `playerPackCoverage(player)` | What the pack player model a player draws with covers: `NONE`, `FACE` (the vanilla body, with additions and animations only on the head, such as Just Expressions) or `BODY` (anything else, such as Fresh Moves). Worked out once per loaded model. |
| `drawPlayerPackFace(player, limbSwing, limbSpeed, age, headYaw, headPitch, scale)` | For a mod drawing the player itself: draws a `FACE` pack's face at the current GL matrix, which must be the mod's head bone in the vanilla head's frame. The pack's animations run as usual; the head's own turn and the vanilla head and hat cubes are left to the mod. |
| `excludeModel(model)` | Keeps pack models off a model the mod draws itself, such as Even Mo' Bends' player. |
| `playerPackSource(player)`, `packModelSource(subject, model, texture)` | The name of the resource pack whose model draws a player, or an entity with that model and texture; null when none does. |

A player pack counts as `FACE` when every player part it defines keeps vanilla's boxes (wide or slim arms, texture offsets or the same per-face UVs), it adds geometry only under the head, headwear and ears, and its animations write only those additions and the head's and headwear's rotations. A head replaced without vanilla's head cube, a part turned, scaled, retextured, moved or removed, or an animation of any other part makes it `BODY`.

Variable and function names are lower case letters, digits and underscores, and can't reuse a name expressions already know. Entities are known by their UUID as the client sees it and block entities by their position; a failing condition counts as not holding.

Mapping is by exact class, so unrelated mod models are not silently treated as vanilla models. See [Development](Development#resource-pack-regression-tests) for testing against the original resource packs.
