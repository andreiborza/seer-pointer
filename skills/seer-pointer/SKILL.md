---
name: seer-pointer
description: Put the Seer mascot on a screenshot so that its hands point at one or more spots. Use when asked to annotate a screenshot with Seer, to make Seer point at something in an image, or to show a reader where to look in a screenshot. Also use when another skill or instruction refers to the seer-pointer skill.
---

# Seer pointer

The script `seer_point.py` in the directory of this skill draws the Seer mascot on a screenshot. Each target gets a hand, and the fingertip of that hand touches the target. A drawn arm connects each hand to the body.

It needs [uv](https://docs.astral.sh/uv/). The script installs its own dependencies (Pillow, NumPy) on the first run.

## Input

The caller is a person, or another skill or instruction that refers to this skill.

- **An image.** The path of a screenshot (PNG or JPEG).
- **What to point at, in words.** For example "the Refunded status" or "the two values that changed". The caller does not have to give coordinates: you find them in steps 1 and 2. If the caller gives coordinates or regions, use them.
- **No target named.** Pick the things in the image that matter most for the request in progress, 1 to 3 of them. Tell the caller which ones you picked.

## Output

- The path of the new image. By default, write a new file next to the input (`<name>-seer.png`). Write over the input only when the caller asks for it.
- One line for each hand that points: what it points at.
- If you cannot place the Seer (there is nothing to point at, or there is no room and padding does not help), say so and give back the image with no change.

## Steps

1. **Look at the image.** Open the screenshot with Read. Find each spot that the reader must see. Use one target for each spot.
2. **Pick each target.** A target is a point in the pixels of the image file (`x,y`, with `0,0` at the top left). If your view of the image is scaled down, get the size of the file and scale your coordinates up. Put it just beside the text or the element, on the free side, so the fingertip touches it and covers nothing. For a row in a table, a few pixels after the end of the text is a good point.
3. **Mark the keep regions.** `--keep x0,y0,x1,y1` marks a region that the reader must see: the text or the element at the target. The body and the hands never cover a keep region, and the arms stay off it when they can. Use one `--keep` for each region. Also keep the labels that a reader needs to understand the target, for example the header of the column and the name of the row.
4. **Run the script.**

   ```bash
   uv run <skill-dir>/seer_point.py --in shot.png --out shot-seer.png \
     --target <x>,<y> [--target <x>,<y> ...] \
     --keep <x0>,<y0>,<x1>,<y1> [--keep ...]
   ```

   `--in` and `--out` can be the same file.
5. **Check the result.** Open the output with Read and compare it with the list below. If something is wrong, change the options and run the script again.

## What the script does

- **Place.** The Seer goes to free space first (the page background, or padding), and the arms stay off text, when the arms do not become much longer. When there is no free space, the Seer can cover parts of the image that are not in a keep region.
- **Body.** When the body is above all its targets (for example at the top of the image), the script uses the front view, where the eye looks down. In all other cases the body looks to the side that has more targets.
- **Arms.** The Seer always has at least 3 arms.
  - 1 target: the script adds one open hand and one hand with a magnifier.
  - 2 targets: the script adds one hand with a magnifier. When the magnifier has no room, an open hand takes its place.
  - 3 targets: the script adds one hand with a magnifier, when the magnifier has room.
  - 4 or more targets: all hands point.
- **Arm shape.** Each arm goes straight down out of the base and then turns to its hand. A long arm has waves.
- **Pose.** The same input gives the same result. `--seed <n>` gives a different pose for the added hands.

## Options

| Option | Use |
| --- | --- |
| `--target X,Y` | A point for a fingertip. Repeat it for more targets. |
| `--keep X0,Y0,X1,Y1` | A region that the Seer must not cover. Repeat it for more regions. |
| `--pad-left`, `--pad-right`, `--pad-top`, `--pad-bottom` `PX` | Add free space on one side of the image. Targets and keep regions stay in the pixels of the input image. |
| `--seed N` | Another random pose for the added hands. |
| `--body-size PX` | Width of the body. The default is 30% of the image height (padding does not count), held between 100 and 140 px. |
| `--body CX,CY` | Put the center of the body at this point. The default is `auto`. |
| `--angle DEG` | Direction of the hand for a target (0 is right, 90 is down). One value for each target, in the order of the targets. |
| `--extras auto\|none\|open,magnifier` | Set the added hands by hand. `none` adds no hands. |

## When there is no room

- If the image has no free space near the targets, add padding. About 1.5 times the body width is sufficient.
- The hands point down or to the side. They do not point up by more than 30 degrees. So free space above or beside a target helps most: add the padding at the top, the left, or the right, on the side nearest to the targets. Padding at the bottom helps only when the target is near the bottom edge.
- If the script stops with a message that there is no room (for a hand, for the body, or for the added hands), add padding or use a larger capture.
- If the script prints a warning that an arm leaves the image, add padding on that side.

## Check the result

- Each fingertip touches its target.
- No hand and no part of the body covers a keep region.
- The Seer does not cover a label that the reader needs to understand a target. If it does, add a keep region for that label and run the script again.
- Each arm is one smooth piece and joins its hand with no visible line.
- No arm goes across the body.
- It is clear at once which hands point. The added hands are close to the body on short arms.
- Each added hand is whole and inside the image.

If an added hand lies on a pointing arm, an arm is very long, or the pose looks stiff, try another `--seed`, more padding, or a `--body` place. Use `--body`, `--angle`, and `--body-size` only when the automatic result is wrong.
