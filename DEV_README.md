# For the Dirt Digger developer

Dahlonega Gold Belt, version 0.1 (beta). Made and tested on game version 0.5.22 beta.

**If you do only one thing: give us a way to put edited ground into a map.** This map needs three files today: the map, a mod and a 114 MB save. With edited ground in the map, most of what the save does would no longer need it.

It looks close already. Every finished map has an `edits` folder, and when a map loads the log reports what it found there:

    Map edits: um_8bca676e21e2: 0 terrain chunks (0 columns), 0 vegetation chunks, 245 placed, ...

The 245 placed pieces are ours and work well. The terrain chunks are always 0, because Map Maker doesn't write any. Either of these would do:

1. **A "save this site into the map" button.** It would write the open site's edited ground into the map, and ideally its names, auto drive routes and parked machines too.
2. **The file format for `edits/terrain`.** Our map is built by scripts, so we can write the files ourselves.

The rest is listed most useful first. Thank you for Map Maker. It took a real town, its gold and 28 km of old roads.

## Why there is a save file

| In the save | Why it can't be in the map |
|---|---|
| Worn clay roads, ruts, grass strips, gravel piles, slides, washouts, the old cut at the first dig | A finished map holds ground at one point every 8 m, and no edited ground |
| Level, rounded road junctions | Map Maker sets road heights itself |
| 70 names | A map can't carry names |
| Auto drive routes | A map can't carry routes |
| The rusty excavator, dozer and dump truck and the worn wash plant at the old cut | A map can't carry machines |

## 1. Edited ground in the map

As above. If the whole site is too much at once, edited ground alone would help the most. Names come second and routes third.

## 2. Roads that line up where they meet

Today each road's height is worked out alone and smoothed along its length. Where two roads meet, their heights differ: by 2 to 17 cm at most of our junctions, and up to 44 cm at the worst.

- Short roads come out almost flat, so on a slope their ends stand above or below the road they join. We tried 43 short curved roads as rounded corners. Many ended 0.5 to 1.3 m off, and two parked dump trucks tipped over at them. We took them out again.
- Corners are square, so a 20 t tipper has to leave the gravel to turn.

What would fix it:

1. A side road's end takes the height of the road it joins, eased over about 25 m.
2. A corner radius for each junction. 16 m works for our 20 t tipper.
3. A height handle on road points, for when the automatic height is wrong.
4. Extra width on the inside of tight bends.

## 3. A dirt road type and a bare ground brush

Red clay with two wheel tracks and a grass strip down the middle. Every soil and vegetation setting we tried grew grass. Four of our roads are plain dirt, so without the save they are only cleared strips. For gravel roads, an option for grass on the edges and down the middle would help too.

## 4. Names and routes in the map

- Name pins that come with the map.
- Map Maker's own road and creek names shown on the in-game map.
- A way to rename or hide the built-in names.
- Auto drive routes stored with the map.

## 5. Auto drive over Map Maker's bridges

We tried fords instead (builds 31 to 40). Auto drive wades through them well, but a ford is off the game's roads, so without a save it is only grass with a hump. The bridges are back, and auto drive still stops at them.

It stops at the start of the deck with "Actor_... stands on the way" (0.5.13 to 0.5.16, not tried on 0.5.17). Bridges built by the player are fine.

## 6. Mod pieces that turn flat brown

A placed mod piece that hangs slightly over the ground is drawn in one flat, blotchy brown, with no colours or lettering. Setting it a few centimetres deeper fixes it. We tested 272 signs on a grid, then the same grid 6 cm higher. Drawing it normally would save map makers a lot of time. "Snap to ground" in Map Maker would help too.

## 7. Paint mods on the road dump truck

A livery for the 6x4 tandem dump truck (`tk14`) loads, and the log says "wears Boneyard dump truck (22 finishes swapped)", but the truck stays yellow. The same livery works on the 20 t dozer and the 20 t excavator. Also, one value out of range in a livery stops the whole mod from loading, signs included. Skipping only that livery would be kinder.

## 8. Smaller requests

- Southern woods: loblolly and shortleaf pine, white and red oak, hickory, tulip poplar, dogwood, rhododendron, mountain laurel.
- A slider for the mix of trees, instead of one type for each spot.
- Machines, spoil heaps and gravel piles as things to place in Map Maker.
- Older looks for the buildings. We put a livery stable over the gas station to fit 1905.
- Text signs you can type on in the game.
- Go to coordinates on the map.
- Auto drive for lowboys and semis.
- A setting for how far the ground beside creeks is lowered when a map is finished.

## What we can share

Everything here is made by scripts from public data, so any of it can be rebuilt as a test map. We are glad to send the project, the numbers behind this page or a small map that shows one problem.
