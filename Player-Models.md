# Player models

Salamander's first EMF player-pack milestone supports [Just Expressions 1.2.1](https://modrinth.com/resourcepack/just-expressions/version/1.2.1) on Minecraft 1.7.10. It loads the original ZIP without converting its models.

## Using Just Expressions

1. Enable the resource pack in Minecraft's normal resource-pack list.
2. Prepare your skin using the [pack author's eye and eyebrow guides](https://github.com/IthanMendoza/Fresh-Moves/wiki). The extra pixels select and supply the animated facial features. Leave the original face intact, as the guide instructs.
3. Upload that prepared skin through your normal skin provider. Other players with prepared skins also animate on your client.

Player models are enabled by default. Set `cem.playerModels=false` in `config/salamander/salamander.cfg` and reload resources to disable them while keeping mob CEM enabled. The main `cem.enabled` setting disables both.

No server component or modern-skin mod is required for this milestone. Salamander preserves the original skin pixels for CEM, including transparency and the lower half of modern skins. Legacy skins are expanded with mirrored left limbs. These CEM textures are separate from the textures used by native rendering.

Wide and slim models use `player.jem` and `player_slim.jem`. First-person hands use the pack's geometry with the native hand pose; body animations do not move the hand. Removing the pack or disabling player models restores native rendering.

## Supported scope

The loader checks both `optifine/cem` and `emf/cem`, including per-model subdirectories. Resource-pack priority wins; within the same priority, EMF directories win, then subdirectories. Relative JPM imports and the existing CEM animation functions work in either directory. The `distance` animation input is available for the pack's detail adjustments.

This is the first player compatibility milestone, not complete EMF or ETF support. Fresh Moves, additional EMF functions and player-cape models, general ETF random textures, and ETF skin features remain later work.

## Validation

The packaged mod was checked on Forge 1.7.10 with Java 8 in isolated Xvfb clients, both standalone and with Et Futurum Requiem, Angelica 2.2.11, and Complementary Reimagined 5.8.1. Checks covered wide and slim skins, blinking and eye movement, armor and held items, first-person hands, resource reloads, pack removal, and disabling CEM.

Skin checks included original downloaded pixels, dynamic textures, legacy skins, default skins, and slim metadata arriving through the skin callback. The last case also checks that assigning a network entity ID does not lose the selected model. These checks do not establish compatibility with every shader or player-rendering mod.

## WawelAuth integration

Explicit WawelAuth compatibility is deferred while [draft PR #19](https://github.com/JackOfNoneTrades/WawelAuth/pull/19) settles. The design review used commit `4458bd2773781f9ef26a5d79c798155d07f8d6f9`, which introduces `IModelBipedModern` and changes overlay visibility and translucent render passes.

Salamander currently uses vanilla player, model, skin-decoding, and texture hooks. It refreshes bindings when a renderer swaps native arm objects. It does not depend on WawelAuth's current implementation or call the draft API. Compatibility with WawelAuth's overlay rendering is not yet established.

The future adapter needs to bind the draft's actual overlay parts, respect each layer's disabled/flat/volumetric state, and coordinate CEM replacements with its translucent passes and voxel meshes.

See [Development](Development#resource-pack-regression-tests) for tests using the original pack.
