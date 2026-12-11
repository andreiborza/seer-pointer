# Seer pointer

Put the Seer mascot on a screenshot, so that its hands point at the spots a reader must see.

You give the script a screenshot and one or more points. The script finds a place for the Seer, puts a fingertip on each point, and draws the arms.

![The Seer points at one cell of a table](examples/orders.png)

![The Seer points at two values of a settings page](examples/settings.png)

![The Seer points at three lines of a checklist](examples/checklist.png)

## Use it as an agent skill

The directory `skills/seer-pointer` is an agent skill. Its `SKILL.md` tells an agent how to pick the points, run the script, and check the result.

- Claude Code: copy `skills/seer-pointer` to `~/.claude/skills/` (for all projects) or to `.claude/skills/` in a project.
- [dotagents](https://github.com/getsentry/dotagents): `dotagents add andreiborza/seer-pointer`

Then ask the agent, for example: "Make Seer point at the Refunded status in this screenshot."

## Use it from the command line

You need [uv](https://docs.astral.sh/uv/). The script installs its own dependencies (Pillow, NumPy) on the first run.

```bash
uv run skills/seer-pointer/seer_point.py \
  --in examples/orders-input.png --out orders.png \
  --target 672,164 --keep 596,150,664,178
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
| `--seed N` | Another random pose for the hands that do not point. |
| `--body-size PX` | Width of the body. The default is 30% of the image height, held between 100 and 140 px. |
| `--body CX,CY` | Put the center of the body at this point. |
| `--angle DEG` | Direction of the hand for a target (0 is right, 90 is down). |
| `--extras auto\|none\|open,magnifier` | Set the hands that do not point. |

## How the script places the Seer

- The Seer goes to free space first (the page background, or padding), and the arms stay off text. When there is no free space, add padding.
- When the body is above all its targets, the eye looks down. In all other cases the body looks to the side that has more targets.
- The Seer always has at least 3 arms. With 1 target, it also holds an open hand and a magnifier. With 2 targets, it also holds a magnifier. With 3 or more targets, all hands point.
- The same input gives the same result.

## Files

- `skills/seer-pointer/SKILL.md`: the instructions for an agent.
- `skills/seer-pointer/seer_point.py`: the script.
- `skills/seer-pointer/assets/parts/`: the parts of the Seer (two bodies, the hands, the arm textures) and `manifest.json` with the wrist and the fingertip of each part.
- `examples/`: the images on this page.

## License

The script and the skill text are under the [MIT license](LICENSE).

The Seer art (the images in `skills/seer-pointer/assets/parts/`, and the Seer in the example images) belongs to Sentry. It is not under the MIT license.
