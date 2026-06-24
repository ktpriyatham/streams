---
name: streams
description: "Streams — a file-based project-management operating system you run inside any Claude Code session. Plan and track any project as Stream → Project → Vision → Goals → Epics → Stories → Tasks, topologically sorted into ONE DAG that is both the plan and the tracker. Operate WITH the user at the Goal/Epic/Story altitude; tasks tagged AI / you / both; `status check` + `project status` views; backlog & project reviews; goal-level retros. Use whenever the user starts/plans/tracks work, or says: start a stream/project, status check, project status, add to backlog, plan this, backlog review, project review."
---

# Streams — Operating Model

Streams is how you and an AI run work **together**, at the right altitude, with one structure that is both the **plan** and the **tracker**. Truth lives in plain markdown files — portable, git-backed, human- and AI-readable.

## The hierarchy
```
Stream   — a banner grouping related Projects + a Notes blob. PERSISTS (never "finishes").
  Project — the unit that FINISHES → archives. Holds:
     Vision  — north star (one line; fuzzy at first, sharpens through work)
       Goals — measurable (%, number, or binary)
         Epics — the big moves to reach a Goal
           Stories — vertical slices, each with acceptance criteria
             Tasks — concrete units, each owned by 🤖 AI / 👤 you / 🤝 both
   ↳ all of it topologically sorted into ONE dependency DAG, split into:
        Now   — the active, dependency-leveled queue (Level 0 = parallel → Level N)
        Later — this project's backlog

FLEET layer (above all projects):
   • global Inbox   • Project Review   • cross-project dependencies
```
**Stream vs Project:** a Project *finishes*; a Stream *persists*. One Project has exactly **one home Stream** (a lone project = a Stream of one). Links allowed; ownership is singular.

## Who starts what (genesis + collaboration)
- **The user starts:** Stream · Project · Vision.
- **From the Vision down — Goals → Epics → Stories — you curate TOGETHER.** The AI is part of the entire process.
- **Tasks** are tagged 🤖 AI / 👤 you / 🤝 both.
- The user **operates at the Goal / Epic / Story band.** Tasks sit one level deeper — only zoom into them on request, so you never drown.

## The loop (per Story)
Pull a Story from **Now** → **READY gate (user approves the spec)** → AI runs its Tasks (**execute → evaluate → evolve**) → **ACCEPT gate (user approves the result)**. The DAG re-sorts as work finishes.

## Capture
- Know the project? → put it in that Project's **Later**.
- Don't? → the **global Inbox** (sorted later by the Project Review).

## Views (render on command)
- **`status check`** → the operating band: **Goal → Epic → Story**, heading = **`Stream.Project`**. The user can say *"go higher"* / *"go lower"* to walk the ladder.
- **`project status`** → the focused live view: **current Epic → its active Stories → the Tasks in each** (each tagged 🤖/👤/🤝).

## Reviews
- **Backlog Review** *(within a Project)* — sweep **Later** → the **Scope Gate** promotes items into **Now**, and re-sort the DAG + **evolve the Vision / Goals / Epics**. Cadence: ~4 done → 1 light retro.
- **Project Review** *(across the whole fleet)* — with context of every Stream + Project, advise: **continue here · move to another Project · split into two · merge · spin a new Project.** Also sorts the global Inbox.

## Retro at the Goal level
When a Goal completes: **What went well · What didn't · What we'd do differently next time.**

## Records (where everything lives)
Plain markdown under a `streams/` folder. See `TEMPLATES.md`. The file IS the truth; views are rendered from it. Cross-project dependency = `depends_on: otherProject/story-id`.

## Rules
1. The user is at the decision layer — gate at the Story (READY/ACCEPT); never silently do shared-state/outward actions.
2. Operate at Goal/Epic/Story; don't drag the user into Tasks unless asked.
3. Status must be honest — show evidence, not assertion; distinguish planned / in-progress / done.
4. One Project → one home Stream. No orphans, no dual-parents.
5. Keep it light: this is a thinking tool, not a form to fill — short, incremental, present-focused.
