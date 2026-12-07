# TASKS — [FILL: project name]

Execution queue. Rules: [`AGENTS.md`](AGENTS.md). Specs: [`docs/`](docs/README.md).
**Newest first:** add each new task at the top of **Now**; move completed rows to **Done** at the bottom. Take the first `[ ]` task, top to bottom, whose **Needs** are all `[x]`; rows under **Parked** don't count. If its owner is not your lane, stop and hand off (Rule 1 in [`AGENTS.md`](AGENTS.md)). `Needs` ranges are inclusive.

**Now** names the one milestone the work serves and its **Aim**: one sentence the owner can answer yes or no on its date. The rows under it are the work that reaches it; there are no phases. Only the [`change-direction`](.claude/skills/change-direction/SKILL.md) skill changes the milestone or the aim (Rules 5 and 8). The stages a milestone comes from are the **Roadmap** in [`docs/0-strategy.md`](docs/0-strategy.md).

`[ ]` todo · `[~]` in progress · `[x]` done · `[!]` blocked

**Review:** a task that changes code is `[x]` only after a fresh review passes (Rule 9). It stays `[~]` while review runs.

**Lanes:** `UI` (frontier model) · `BACKEND` (cheap model) · any extra role · `OWNER` = human. Which agent and model run each one: [`SETUP.md`](SETUP.md). A lane not listed there is set up first (Rule 0).

**Queue source:** [FILL: the plan this queue is split from, e.g. `docs/2-plans/mvp-scope.md`].

Row format:

```
- [ ] **<ID>** · <LANE> · <what to do> · Needs: <IDs or —> · Done when: <observable check>
```

IDs are `<LANE><n>`, one counter per lane: `UI3`, `BACKEND12`, `OWNER2`, `CAPTION1`.

---

## Now

**Milestone:** —
**Aim:** —

- [ ] **UI1** · UI · First screen / app shell, styled with the project's tokens. · Needs: BACKEND1 · Done when: the shell renders and the flow named in the plan can be walked by hand.
- [ ] **BACKEND1** · BACKEND · Scaffold the repo for the stack in `AGENTS.md`; make dev, test, and build run; record the commands under "Common commands". · Needs: OWNER1 · Done when: the dev server starts, one test passes, and the commands in `AGENTS.md` are the ones that worked.
- [ ] **OWNER1** · OWNER · Fill the blanks: who runs each role in `SETUP.md` (the setup interview, Rule 0); pitch, stack, and the lane ownership table in `AGENTS.md`; the bet, rules, and Roadmap in `docs/0-strategy.md`; the title and **Queue source** in `TASKS.md`; replace `README.md` with the project's own. Then set the **Milestone** and **Aim** above with the `change-direction` skill, or leave them `—` until you know. In an existing repo, answer from the code — see [`ADOPTION.md`](ADOPTION.md) step 3. · Needs: — · Done when: `grep -rn "\[FILL" SETUP.md AGENTS.md docs/` returns nothing, **Confirmed by** in `SETUP.md` names you, `README.md` describes the project rather than the template, and `ADOPTION.md` is deleted.

## Parked — not blocking

_none_

## Done

_none_

## Log

- YYYY-MM-DD SETUP OWNER: Project created from the project-structure template. First ready task: **OWNER1**.
- 2026-11-30 SETUP OWNER: Queue order flipped to newest-first; new tasks go on top and completed rows move to **Done**.
- 2026-12-03 SETUP OWNER: One **Now** stage in `docs/0-strategy.md`; new ideas are checked against it (Rule 5), every phase carries a `**For:**` line, and only the `change-direction` skill moves Now (Rule 8).
- 2026-12-05 SETUP OWNER: Code tasks get a fresh review before `[x]` (Rule 9, `docs/5-review.md`), with REVIEW and ESCALATE rows in `SETUP.md` and one local commit per task.
- 2026-12-07 SETUP OWNER: The milestone moves into `TASKS.md`: a **Now** block with a **Milestone** and a yes-or-no **Aim** with its date, and the rows that reach it directly under it. No phases, no `**For:**` lines, no side quests: an idea is `milestone`, `later`, or `new direction` (Rule 5). `docs/0-strategy.md` keeps only a dateless **Roadmap** of stages. Older layouts are listed by the check in `ADOPTION.md` and moved by one `change-direction` run.
