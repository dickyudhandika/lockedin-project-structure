---
name: change-direction
description: "Change the project's Now stage on purpose: show where the project stands, grill the owner on the new direction, write the new Now line in docs/0-strategy.md, sort the open phases in TASKS.md into milestone, side quest, or parked, and log the change. Use when the owner says 'change direction' or 'new milestone', when an idea's verdict is 'new direction', or when the owner asks to set an empty Now line. Any agent, any role; the owner answers."
---

# change-direction

The **Now** line in `docs/0-strategy.md` names the one stage the work serves. This skill is the only way it changes (Rule 8 in `AGENTS.md`). Run the five steps in order, in one session, with the owner. Write no code.

## 1. Show where the project stands

Read `docs/0-strategy.md`, `TASKS.md`, and `docs/1-ideas/`. Show the owner, in one short message:

- **Now:** the current stage and its gate, or "not set".
- **Open phases:** every phase in `TASKS.md` that still has `[ ]`, `[~]`, or `[!]` rows: its name, its `**For:**` label (or "unsorted"), and how many rows are open.
- **Ideas waiting:** ideas whose verdict is `later` or `park`, or still empty.
- **Last change:** the latest `DIRECTION` line in the Log, or "never".

**First change only.** If the Log has no `DIRECTION` line yet and `docs/0-strategy.md` has a `**Came from:**` line (the research or bet the project started from), read the milestones or conclusions there now. They are a starting point for the stages, not something to keep in sync: never read them again on a later run.

## 2. Grill the new direction

Use the [`grilling`](../grilling/SKILL.md) skill. The decisions to settle:

- **The Now stage:** a row already in the stages table, or a new one.
- **What ships** in it, and its **gate**: the number or event that says go.
- **What is not part of it**, said out loud, so the next idea can be checked against it.

Stop when the owner confirms you share the same picture.

## 3. Write the Now line

In `docs/0-strategy.md`, under "Stages and gates":

1. Add or edit the stage's row: Stage · What ships · Gate to continue. Keep finished stages in the table.
2. Set `**Now:** <stage>`, with the stage name exactly as it reads in the Stage column.

## 4. Sort the open phases

For every phase with open rows, propose one label, and show the whole list at once:

- `milestone`: it serves the new Now stage.
- `side quest`: worth keeping, but not the milestone.
- `park`: not now.

The owner changes any line, then confirms. Then:

- **Kept phases:** set the `**For:**` line directly under the `## Phase` heading, adding it if it is missing.
- **Parked phases:** move the whole phase under **Parked — not blocking**: its heading (as `###`), its intro, and its open rows, unchanged. Add `Parked YYYY-MM-DD at a direction change.` under the heading. A later direction change can move it back up the same way.
- **Ideas:** an idea whose verdict was `new direction` and that led to this run becomes `milestone`.

Never delete a row, and never change a row's text or ID. Leave `[~]` rows where they are unless the owner says otherwise.

## 5. Log it

Add one line to the **Log** in `TASKS.md`, the same way Rule 4 does:

`YYYY-MM-DD DIRECTION OWNER: Now <old stage, or "not set"> → <new stage>. Why: <the owner's reason, in their words>. Parked: <phase names, or "none">.`

Then name the first ready task for the new Now stage (Rule 1, step 3) in one line.
