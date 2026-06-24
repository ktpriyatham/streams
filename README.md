# Streams

A lightweight, **file-based project-management operating system** you run *inside any Claude Code session*. You and an AI plan and execute work **together**, at the right altitude, with one structure that is at once the **plan** and the **tracker**.

> Stream → Project → **Vision → Goals → Epics → Stories → Tasks** — topologically sorted into one DAG.

## The shape
- **Stream** — a banner grouping related Projects + a Notes blob. *Persists.*
- **Project** — the unit that *finishes*. Carries `Vision → Goals → Epics → Stories → Tasks`, sorted into one **DAG** (the plan **and** the tracker), split into **Now** / **Later**.
- **Fleet** — the cross-project layer: a global **Inbox**, the **Project Review**, cross-project dependencies.

## How you operate
- **You** start Streams, Projects, and the Vision.
- From the Vision down — **Goals → Epics → Stories** — you and the AI **curate together**.
- **Tasks** are tagged **🤖 AI / 👤 you / 🤝 both**.
- You work at the **Goal · Epic · Story** band; Tasks sit one level deeper (zoom in on demand).
- You gate each Story: **READY** (start) → **ACCEPT** (done).

## Views
- **`status check`** → the Goal → Epic → Story band; heading `Stream.Project`; *go higher / go lower* to walk the ladder.
- **`project status`** → current Epic → active Stories → their Tasks (with assignees).

## Reviews & retros
- **Backlog Review** *(per project)* — Later → Scope Gate → Now, + evolve Vision/Goals/Epics.
- **Project Review** *(across the fleet)* — continue · move · split · merge · new project.
- **Goal retro** — What went well · What didn't · What we'd do differently.

## Records
Everything is plain markdown under a `streams/` folder — see **`TEMPLATES.md`**. Truth lives in files: portable, git-backed, human- and AI-readable.

## Adopt it on any machine
```bash
git clone https://github.com/ktpriyatham/streams ~/.claude/skills/streams
```
Then any Claude Code session loads the **`streams`** skill (`SKILL.md`) and operates this way — the same on every laptop.

---
*Generic + standalone. No external dependencies, no private data.*
