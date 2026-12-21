# Seer pointer

Put the Seer mascot on a screenshot, so that its hands point at the spots a reader must see.

You give the script a screenshot and one or more points. The script finds a place for the Seer, puts a fingertip on each point, and draws the arms.

![The Seer points at one cell of a table](examples/orders.png)

![The Seer points at two values of a settings page](examples/settings.png)

![The Seer points at three lines of a checklist](examples/checklist.png)

With `--charly`, Charly does the pointing:

![Charly points at one cell of a table](examples/orders-charly.png)

With `--andrei`, Andrei does it:

![Andrei points at one cell of a table](examples/orders-andrei.png)

## Install the skill

The directory `skills/seer-pointer` is an agent skill. Its `SKILL.md` tells an agent how to find the points, run the script, and check the result.

- Claude Code: copy `skills/seer-pointer` to `~/.claude/skills/` (for all projects) or to `.claude/skills/` in a project.
- [dotagents](https://github.com/getsentry/dotagents): `npx @sentry/dotagents add andreiborza/seer-pointer` (for all projects) or `npx @sentry/dotagents --project add andreiborza/seer-pointer` (for one project)

## Tell your agent what to point at

You do not give coordinates. You name the thing in words, and the agent finds the pixels.

**Ask directly**

> Make Seer point at the Refunded status in orders.png.

**Call the skill by name** (Claude Code)

> /seer-pointer orders.png: point at the Refunded status

**Leave the choice to the agent**

> Add Seer to this screenshot.

The agent then picks the 1 to 3 things that matter most for the work in progress, and tells you which ones it picked.

## Use it from your own skills

Your skill or your instructions say what is interesting. The seer-pointer skill does the placement. Add one line to another skill, to `CLAUDE.md`, or to `AGENTS.md`, for example:

> Before you post a screenshot, use the seer-pointer skill to point at what changed.

> When you report a visual defect, use the seer-pointer skill to point at each element that is wrong.

[`examples/calling-skill.md`](examples/calling-skill.md) is a complete small skill that uses the seer-pointer skill in this way.

## Use it from the command line

You need [uv](https://docs.astral.sh/uv/). The script installs its own dependencies (Pillow, NumPy) on the first run.

```bash
uv run skills/seer-pointer/seer_point.py \
  --in examples/orders-input.png --out orders.png \
  --target 672,164 --keep 596,150,664,178 --keep 596,66,652,90 --seed 2
```

This command makes the first image on this page.

- `--target X,Y` is a point in image pixels, with `0,0` at the top left. A fingertip touches it. Put it just beside the text, not on it.
- `--keep X0,Y0,X1,Y1` is a region that the Seer must not cover, for example the text at the target.

Use `--target` and `--keep` more than once for more spots.

## Options

| Option | Use |
| --- | --- |
| `--target X,Y` | A point for a fingertip. |
| `--keep X0,Y0,X1,Y1` | A region that the Seer must not cover. |
| `--pad-left`, `--pad-right`, `--pad-top`, `--pad-bottom` `PX` | Add free space on one side of the image. |
| `--no-expand` | Keep the size of the image. The script then adds no room for the Seer. |
| `--charly` | Use the head of Charly in place of the pyramid. |
| `--andrei` | Use the head of Andrei in place of the pyramid. |
| `--seed N` | Another random pose for the hands that do not point. |
| `--body-size PX` | Width of the body. The default is 30% of the image height, held between 100 and 140 px. |
| `--body CX,CY` | Put the center of the body at this point. |
| `--angle DEG` | Direction of the hand for a target (0 is right, 90 is down). |
| `--extras auto\|none\|open,magnifier,wand` | Set the hands that do not point: a list of `open`, `magnifier`, and `wand`. |

## How the script places the Seer

- The Seer goes to free space first (the page background, or padding), and the arms stay off text. When there is no free space, add padding.
- The eye looks to the side where more hands point. When as many hands point to the left as to the right and the body is above all its targets, the eye looks down.
- The Seer goes a little to the side of its targets, so that each hand points down and to the side, not straight down.
- The script prints a warning when an arm that points is longer than 3 body widths. Then remove keep regions that are not necessary, or add padding near the targets. Do not move the Seer away with `--body`.
- The Seer always has at least 4 arms. It always gets one hand with a magnifier and one open hand (palm up), on opposite sides of the body, and a hand with a wand with 1 target. The magnifier goes to the side where more hands point, when it has room there. With 3 or more targets, a hand that has no room is left out, and the script prints a warning.
- Each arm goes straight down out of the base and then turns to its hand. A long arm has waves.
- An arm comes into its hand from behind. An arm that would turn sharply before its wrist is drawn with wide bends and a straight forearm, when this makes no loop and does not make the arm much longer.
- When an arm still turns sharply at its wrist (a short arm then looks like a leg and a foot), the script adds room behind that hand on that side of the image. If the sharp turn stays, the script prints a warning.
- An arm and its hand are one layer. Where the arms overlap, the script picks the order that hides the least of the hands, so no hand is cut by another arm.
- All of the Seer is in the result. When a part of the Seer leaves the image, or when the Seer needs room behind a hand, the script makes the image larger on that side and prints a note. `--no-expand` keeps the size.
- The same input gives the same result.

## Files

- `skills/seer-pointer/SKILL.md`: the instructions for an agent.
- `skills/seer-pointer/seer_point.py`: the script.
- `skills/seer-pointer/assets/parts/`: the parts of the Seer (two bodies, the hands, the arm textures) and `manifest.json` with the wrist and the fingertip of each part.
- `examples/`: the images on this page, and `calling-skill.md`, an example of a skill that uses this skill.

## License

The script and the skill text are under the [MIT license](LICENSE).

The Seer art (the images in `skills/seer-pointer/assets/parts/`, and the Seer in the example images) belongs to Sentry. It is not under the MIT license.
