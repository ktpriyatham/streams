# Streams — Record Templates

Everything is plain markdown under a `streams/` folder. The file is the truth; views render from it.

```
streams/
  inbox.md                      # global Inbox — unsorted captures
  <stream-name>/
    notes.md                    # the Stream's living Notes blob
    <project-name>/
      project.md                # the Project: vision → goals → epics → stories → tasks
```

---

## `project.md` — the Project (the engine)

```markdown
---
stream: <stream-name>
project: <project-name>
status: active | paused | archived
---

# Vision
<one aspirational line — the north star>

# Goals
- [ ] G1 — <measurable: %, number, or binary>
- [ ] G2 — <measurable>

# Epics
- E1 (→ G1) — <the big move>
- E2 (→ G1) — <the big move>

# Stories
## S1 (→ E1)  status: now | later | in-review | done   risk: low | high
acceptance: <binary, machine-checkable criteria>
depends_on: [ ]            # e.g. [S0] or [otherProject/S3] for cross-project
### Tasks
- [ ] T1  @ai     — <concrete unit>
- [ ] T2  @you    — <concrete unit>
- [ ] T3  @both   — <concrete unit>

## S2 (→ E1)  status: later  risk: low
...

# Goal Retros
## G1 — <when completed>
- Went well:
- Didn't:
- Do differently:
```

- **Now / Later** = a Story's `status`. **Now** = active (dependency-leveled by `depends_on`); **Later** = backlog.
- **Cross-project dependency** = `depends_on: [otherProject/S3]`.
- **Assignee** on every task: `@ai` 🤖 · `@you` 👤 · `@both` 🤝.

---

## `notes.md` — the Stream Notes blob

```markdown
# <stream-name> — Notes
> Living context for this stream: what it knows, decisions made, current state.

## Projects
- <project-a>
- <project-b>

## Decisions / context
- ...
```

---

## `inbox.md` — the global Inbox

```markdown
# Inbox
> Unsorted captures. The Project Review places these into a Project's Later (or a new Project).

- [ ] <thing that came up — no project known yet>
```
