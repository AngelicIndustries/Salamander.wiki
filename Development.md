# Development

## Building

From the Salamander repository, run:

```sh
./gradlew build
```

The build runs the unit tests on the build JVM and Java 8.

## Resource-pack regression tests

To include the original-pack regression tests, download these ZIPs separately and keep their filenames:

* [Fresh Animations 1.10.5](https://modrinth.com/resourcepack/fresh-animations/version/1.10.5): `FreshAnimations_v1.10.5.zip`
* [Fresh Animations: Spiders 2.2](https://modrinth.com/resourcepack/fresh-animations-spiders/version/2.2.0): `FA+Spiders-v2.2.zip`
* FA+Player 1.1, Fresh Animations' player extension: `FA+Player-v1.1.zip`
* [Just Expressions 1.2.1](https://modrinth.com/resourcepack/just-expressions/version/1.2.1): `JustExpressions_v1.2.1.zip`
* [Fresh Moves 3.1 with eyes](https://modrinth.com/resourcepack/tras-fresh-player/version/4uyHvhnf): `-1.21.2 Fresh Moves v3.1 (With Animated Eyes).zip`
* [Fresh Moves 3.1 without eyes](https://modrinth.com/resourcepack/tras-fresh-player/version/lHNQh6Gv): `-1.21.2 Fresh Moves v3.1 (No Animated Eyes).zip`
* [Fresh Moves 3.1.1 with eyes](https://modrinth.com/resourcepack/tras-fresh-player/version/BX6pU42f): `+1.21.3 Fresh Moves v3.1.1 (With Animated Eyes).zip`
* [Fresh Moves 3.1.1 without eyes](https://modrinth.com/resourcepack/tras-fresh-player/version/JFOw2pGN): `+1.21.3 Fresh Moves v3.1.1 (No Animated Eyes).zip`

* [Cozy Critters 1](https://modrinth.com/resourcepack/cozy-critters/version/88K0clYD): `cozy-critters-1-19-4.zip`

Set `SALAMANDER_CEM_PACK_DIR` to the directory containing the files:

```sh
SALAMANDER_CEM_PACK_DIR=/path/to/packs ./gradlew build
```

These optional tests exercise all 114 Fresh Animations models, its model-selection rules, and the spider extension across animation frames. FA+Player is compiled and animated through held items and swimming, for both player sizes. When the Just Expressions ZIP is present, they also check its wide and slim models, facial geometry, and animations. The Fresh Moves checks exercise both player sizes across movement states, overlay alignment, native arm poses, static hands, and body variables shared with capes and elytra. Cozy Critters checks exercise its original random-texture rules, including weighted variants and baby/biome conditions. The packs are not bundled with Salamander.

See [Custom entity models](Custom-Entity-Models) for supported targets, configuration, and adding compatibility for other backports.

## Expression pack test

To check the [expression editor](Expression-Editor)'s eye, brow, outer-layer brow and eyelash slots against the original Just Expressions and Fresh Moves ZIPs, for both classic and slim models, list them in `EXPRESSION_PACKS`:

```sh
EXPRESSION_PACKS='/path/to/JustExpressions_v1.2.1.zip:/path/to/FreshMoves-3.1.1-AnimatedEyes.zip' ./gradlew test --tests '*ExpressionPackTest' --rerun-tasks
```

Separate the ZIPs with your operating system's path separator (`:` on Linux and macOS, `;` on Windows). Without the variable, the test is skipped.

## Debug models

Set `debug.debugMode=true` in `config/salamander/salamander.cfg` on the client and server, then restart.

The sampler cycles through the creeper, bat, render-layer, NPC, magma-spider, and jester models when right-clicked. Sneak-right-click to go backward.

```text
/summon salamander.debug_model ~ ~ ~
/summon salamander.debug_citadel_fly ~ ~ ~
/summon salamander.debug_citadel_dragon ~ ~ ~
```
