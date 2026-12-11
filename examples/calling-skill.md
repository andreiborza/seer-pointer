# Example: a skill that uses the seer-pointer skill

This is a complete small skill. It does not know how to place the Seer. It only says what is interesting, and it refers to the seer-pointer skill for the placement.

To try it, save the block below as `SKILL.md` in a directory `visual-defect-report` next to the `seer-pointer` skill (for example `~/.claude/skills/visual-defect-report/SKILL.md`).

```markdown
---
name: visual-defect-report
description: Write a report for a visual defect in a web page or an app, with a screenshot in which Seer points at the defect. Use when asked to report a layout problem, a wrong label, or another defect that a person can see.
---

# Visual defect report

1. Get a screenshot that shows the defect. If the person gave you one, use it. If not, take one of the page or the window.
2. Use the seer-pointer skill on the screenshot.
   - Point at each element that is wrong, to a maximum of 3.
   - Do not point at elements that are correct.
   - The elements that are wrong must stay fully visible.
3. Write the report:
   - One sentence that says what is wrong.
   - The steps to see the defect.
   - The screenshot from step 2, and one line for each hand that says what it points at.
4. If the seer-pointer skill cannot place the Seer, use the screenshot with no Seer and say so in the report.
```

The same pattern works for other tasks. Change steps 1 and 3, and change the rules in step 2 for what is interesting:

- A changelog entry: point at the new button or the new setting.
- A how-to guide: point at the control that the reader must click in each step.
- A review of a dashboard: point at the numbers that are out of range.
