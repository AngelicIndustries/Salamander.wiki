# Expression editor

The expression editor prepares a skin's eyes and brows for [Just Expressions](https://modrinth.com/resourcepack/just-expressions) and the animated-eye editions of [Fresh Moves](https://modrinth.com/resourcepack/tras-fresh-player), whose player models Salamander draws (see [Player models](Player-Models)). It moved here from Even Mo' Bends in Salamander 0.0.3.

## Opening it

* In a world: Mods, Salamander, Config, **Expression editor**. It edits your own skin, and uploads go to Wawel Auth's active account. The button is only there in a world.
* With [Wawel Auth](https://github.com/AngelicIndustries/WawelAuth) 1.0.6 or newer: the face button at the end of the row of skin and cape buttons under the account, after Remove cape (tooltip **Edit expressive skin**), edits the selected account's skin, also from the main menu. Saved files are named after that account and uploads go to it. **Back** returns to the account manager.
* From another mod: `industries.angelic.salamander.api.skin.ExpressionEditor.open(parent)` opens it on the player's skin; **Back** returns to `parent`.

**Back** and `Esc` go back where the editor was opened from; `Esc` first closes an open color picker.

## The screen

One page, no steps:

| Area | What it does |
| --- | --- |
| Face (left) | The skin's face, 8x8, with the features of the open tab outlined. Drag over the eyes to place them; click a row to move them there. |
| Tabs: **Eyes**, **Brows**, **Extras** (middle) | The features, their shapes and colors. |
| Preview (right) | With Just Expressions or Fresh Moves enabled: the pack's own player model wearing the draft, drawn by Salamander's player renderer as in game and framed on the head. It moves as the pack moves it; the head turns a little toward the mouse, and dragging turns it. The face on the left then stays still. Without such a pack: a 3D head of the editor's own (hat layer in 3D, as on players) whose pupils follow the mouse, which blinks every few seconds and raises its brows while the pointer is on it; **Blink**, **Look around** and **Surprised** play those moves, and a line says a pack is needed to see the expressions in game. |
| Under the face | What the editor found or did, then what the packs can't show yet, each with a fix button where there is one. |
| Bottom | **Back**, **Save skin PNG**, and with Wawel Auth its Upload Skin button (tooltip **Upload skin to <provider>**), shown only where Wawel Auth shows that button for the account's provider (not for Ely.by or LittleSkin by default). Saving and uploading wait until no problem is listed. |

In windows narrower than 380 GUI pixels, the face shrinks from 16 to 12 pixels per texel, the preview and its moves go under the face, and the text goes under the tabs; the hint shows as the face's tooltip.

The pack's preview needs a world for its stand-in player: the one you play in, or Wawel Auth's preview world from the account manager. Opened by another mod at the main menu, the editor shows its own head and says so.

## A new skin: the first draft

A skin without pack data opens with a draft already made from it:

* **Eyes:** every shape and row the packs support is scored on the face layer by how much its pixels look like eyes (different from the skin, with a white or a light and dark pair in a row) and not like a strand of hair, a mouth or a brow line above. The best one is placed.
* **Pupils:** in each eye row the least white pixel is the pupil's color and the whitest is the white's. A 2x1 eye whose outer pixel is the pupil takes the outer-pupil layout.
* **Brows:** a darker row above the eyes, with skin around it, becomes paired, wide-set or joined brows. The cover under each brow is the skin next to it.
* **Lids:** the skin above each eye column, or the face's skin color when that pixel isn't skin (a lash line, a brow).

The text under the face says what was found, for example `Found 2x1 eyes on row 4, pupils inside. Brows on row 3.`, or that no eyes were found clearly (the draft then has 2x1 eyes on row 4). **Detect again** redoes this on any skin.

A skin that already holds pack data opens as it is, with no detection, and saves back unchanged unless edited.

## Eyes tab

* **Shape:** thumbnails of the shapes the packs support, drawn like the editor's face icon (light eyes, dark pupils): 2x1, 2x2, 2x3, 3x1, wide-set 2x1, and one-pixel-wide eyes that only blink. Hover one for its name.
* **Row**, **Up**, **Down:** move the eyes within the rows their shape allows.
* **Mirror:** on, both eyes change together; off, click a side of the face to edit only that eye.
* **Pick pupils:** click an eye pixel to make it the pupil, or the pupil to make it white. Only 2x1 eyes can have the pupil on either pixel; other shapes keep theirs in one place, and the editor says so. A hand pick beats what was detected, and stays when the eyes move. If the eyes then take a shape that can't store it, a note says they keep their pupils inside.
* **Swatches:** **White**, **Pupil**, **Lid**. Click one to open the color picker; while it is open, clicking the face takes that pixel's color. A swatch with stripes has several colors (for example pupils shaded per row); choosing a color sets them all. Colors chosen by hand stay when the eyes move; the others follow the skin under the new position.
* **Paint lids by hand:** paint each lid column with the Lid brush (the swatch becomes the brush). The face shows the eyes closed while this is on. Right-click puts the skin color back.

## Brows tab

* **Moving brows:** on or off. Off also removes the outer brows.
* **Shape:** paired (rows 2 to 5), wide-set or joined (row 3).
* **Row**, **Up**, **Down**, **Mirror**, or click a row on the face.
* **Swatches:** **Brow** and **Under brow** (the cover that shows where the brow was once it moves).
* **Paint brows by hand:** paint brow pixels with the Brow brush; right-click puts the skin's pixel back.

## Extras tab

* **Outer brows:** brows on the hat layer, rows 2 to 5, with their own color.
* **Eyelashes:** two pixels above each eye and two along its outer edge, with **Top** and **Side** colors. The packs draw them for 2x2 eyes at the bottom (rows 5 and 6) only; otherwise the button is off and says why.

## Problems and fixes

What the packs can't show is listed under the face, most important first. If they don't all fit, a line says how many more follow.

| Problem | Fix |
| --- | --- |
| The hat layer covers the eyes (the packs draw eyes on the face layer) | **Move to face**: each hat pixel over an eye is drawn onto the face and cleared from the hat, so the face looks as before |
| Eyelashes without 2x2 eyes at the bottom | **Remove eyelashes** |
| A lid column with several colors (from painting by hand) | **Use one color** |
| A joined brow whose two middle pixels differ | **Use one color** |
| Two-wide eyes with two whites in a row | **Use one white** |
| Brows or outer brows placed where the packs can't move them | **Remove brows** / **Remove outer brows** |
| An old 64x32 skin | **Make it 64x64**: the layout 1.8 made, its left arm and leg copied from the right ones, with the same transparency rules |
| No eyes placed | Drag over them on the face |
| HD skin (not 64x64 or 64x32) | None: the packs only read those sizes. Only the message and **Back** show |

`Ctrl+Z` undoes an edit or a fix; `Ctrl+Y` (or `Ctrl+Shift+Z`) redoes it.

## Saving and uploading

**Save skin PNG** saves the skin. Wawel Auth's Upload Skin button uploads it after asking before it replaces the account's skin; for an offline account it becomes the account's local skin. Saving doesn't change your active skin or enable a pack: use the file as your skin and enable Just Expressions or the Animated Eyes edition of Fresh Moves.

## Skin format

The editor writes the shared layout used by Just Expressions 1.2.1 and Fresh Moves 3.1.1:

* Face-layer 2x1, 2x2 and 2x3 eyes, 2x1 eyes with outer pupils, 3x1 eyes, wide-set eyes, and one-pixel-wide blinking eyes.
* Paired, wide-set and joined eyebrows, with their colors and covers.
* Outer-layer eyebrows, and eyelashes for bottom 2x2 eyes.

It accepts 64x64 and 64x32 skins and keeps every visible skin pixel, except hat pixels a **Move to face** fix moves. Only unambiguous current pack data is loaded; old Mo' Bends and ETF expression data is not imported. Saving clears the reserved expression areas before writing, so stray corner pixels don't become black eyes or brows. See the [pack skin guide](https://github.com/IthanMendoza/Fresh-Moves/wiki) for the format.

See [Development](Development#expression-pack-test) for checking the editor's layout against the original pack ZIPs.
