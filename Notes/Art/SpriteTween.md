# Sprite Tween

In-betweens between two hand-drawn poses. Open `tools/sprite-tween/index.html` (double-click it, or use the game server at `tools/sprite-tween/`).

Pixsplat stays the drawing tool. Export the start pose and the end pose as PNG from the same canvas, at 1× scale. The page slides each pixel toward the pixel of the same color in the other pose, then snaps to the grid. Paint any frame that looks wrong. That frame stays put, and the open frames around it recalculate.

## Hand-off

- **Sprite strip** — one horizontal PNG, frames left to right, for the game.
- **Frames zip** — one PNG per frame, for bringing the poses back into Pixsplat.

## How the match behaves

Pixels of one color only travel to pixels of that same color, so the palette stays the colors you drew. A pixel that is the same color on the same cell in both poses stays there. Pixels that differ travel only a short gap when the rest of that color is already sitting still, so a foot does not drag the outline with it. A color used more in the end pose grows in. A color used less shrinks away. Leave a little empty margin around the pose so a moving part is not clipped.

A move of N pixels needs about N − 1 in-betweens to land on every pixel along the way. Fewer frames means some steps jump. More frames repeats a picture once the step is already one pixel.

An upscaled PNG made of solid blocks (a 16×16 drawing saved at 128×128) is read back down to the real pixels. Check **Pixels are already 1×** when the file is already at game size and happens to contain flat blocks.

## Ghost sheet test

`tools/sprite-tween/samples/ghost-sheet.png` is 32×96, three frames of 32×32 stacked. Each frame is a pair of ghosts. The right ghost matches the left one, with the tail two pixels further right.

| File | Pose |
|---|---|
| `tools/sprite-tween/samples/ghost-start.png` | Eyes forward |
| `tools/sprite-tween/samples/ghost-mid.png` | Blink, eyes shut |
| `tools/sprite-tween/samples/ghost-end.png` | Eyes to the side, brows in |

Drop start and end on the tween page for the long move. The blink is not on that path. Drop start and mid, then mid and end, to test the blink on its own.

## Piko's walk

Robot sheets are three poses: neutral, one step, the other step. The game plays them neutral, step, neutral, other step. `assets/sprites/npcs/piko.png` is that loop with two in-betweens on every step, so the file is 192×96: 12 columns of 16×32, three rows (down, up, side). Column 0 is still the stand, which is what she holds while idle.

The drawn front and back only move an arm and a foot, so those rows stay small. The side row is the stride. A sheet wider than three columns is already in play order, and the game runs the whole row in the old 600ms so the extra frames do not slow the step.

[[SPRITE_MAP]]
