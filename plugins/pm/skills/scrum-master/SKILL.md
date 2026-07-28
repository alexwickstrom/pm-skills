---
name: scrum-master
description: >-
  Audit a project board like a scrum master — find stale and self-contradictory ticket statuses,
  propose owners for unassigned active work, flag overlap between owners, and flag milestone risk.
  Writes a report, has a second agent fact-check it, then presents ranked action items for a joint
  decision. Read-only until you approve specific changes.
license: MIT
---

# scrum-master

Act as scrum master for one project board: surface status hygiene problems, propose ownership for
unowned work, flag cross-owner collisions and deadline risk.

Analysis-only by default. Nothing on the board changes until the user picks action items.

## Inputs

- **Project** — name or id from the args. If none given, ask. Don't guess which board they meant.
- **People to route among** — from the args, e.g. "between me and Dana". If none given, infer the
  active assignees from the board itself and confirm that list before routing anything.

## Step 1 — Pull the board

With a Linear MCP server connected:

1. `list_projects query:"<name>"` → project id and team id.
2. `list_issues project:<id> limit:100 includeArchived:false`.

That second response is large and will spill to a file. **Don't read it whole** — extract fields with
`jq` from the saved path. Each issue exposes `.id .title .status .statusType .assignee .priority.name
.updatedAt .createdAt .dueDate .parentId .projectMilestone.name`.

```bash
jq -r '.issues[] | [.id,.status,(.assignee//"UNASSIGNED"),.priority.name,
  (.updatedAt|split("T")[0]),(.createdAt|split("T")[0]),(.dueDate//"-"),
  (.parentId//"-"),(.projectMilestone.name//"-"),.title] | @tsv' "$FILE" \
  | sort -t$'\t' -k2,2 -k5,5
```

Then count: by status, by assignee, and unassigned total.

## Step 2 — Detect the smells

Compute today's date from the environment, not from memory. Flag each of these with the specific
ticket ids:

- **In Progress and unassigned** — a contradiction. Nobody owns active work. Assign it or demote it.
- **Stale In Progress** — no update in ≥5 business days. Restart it with an owner or demote it;
  leaving it "In Progress" hides a stalled lane.
- **Assigned but still in Triage** — a status lie. Triage means not yet accepted. Move it to
  Todo/Backlog, or unassign.
- **Stale unowned Triage** — more than a few days old. Groom into Backlog/Todo, or close.
- **High priority, unassigned, in Todo** — important work with no owner.
- **Due-date risk** — a ticket whose due date is near or past while its status isn't advancing, or
  whose prerequisites are unowned.
- **Milestone gaps** — a milestone whose members are all backlog or unassigned while a dated ticket
  inside it is In Progress. The deadline has no staffed critical path.
- **Overlap and toe-stepping** — two tickets describing the same artifact or a shared seam, usually
  across two owners. This is the highest-value flag in the whole audit. Name the interface that needs
  alignment.

A large unassigned backlog is **not** a problem by itself. Unowned backlog is normal. The problem is
unowned work that is *active*, *high-priority*, or *dated*.

## Step 3 — Build the assignment plan

Infer each person's lane from what they already own — which components, milestones, or domains their
assigned tickets cluster in. Route unowned work by domain match to that lane.

State the routing rule out loud so the user can veto it.

Anything that spans two lanes goes in a **needs a joint decision** bucket. Never auto-route contested
work.

## Step 4 — Write the report

One markdown file in the scratchpad. Sections:

1. Header — counts table and a one-line health read.
2. **A. Status hygiene** — fixes that apply regardless of who owns what.
3. **B. Assignment plan** — one table per person, plus the joint-decision bucket.
4. **C. Overlap and toe-stepping risk.**
5. **D. Milestone and deadline risk.**
6. A final ranked action-item list.

Every claim cites ticket ids. Lead with the real risk — usually a dated deliverable with an unstaffed
critical path — not the raw ticket count.

## Step 5 — Have it fact-checked (mandatory)

Before showing the user anything, spawn exactly one reviewer agent. Give it both the report path
**and** the raw issue dump path, and ask it to:

- `jq`-verify every staleness claim and every count.
- Sanity-check the assignment routing against who actually owns what today.
- Name smells the report missed.
- Name places the report over-reached.

Ask for its answer as CONFIRMED / CORRECTIONS / JUDGMENT NOTES / MISSED / verdict. Fold the
corrections in before presenting.

## Step 6 — Present, then act only on approval

Show the corrected report plus the reviewer's verdict. Ask which action items to take.

**Only after the user picks** do you touch the board — reassign, change status, link parents. Batch
the approved changes, then report exactly what changed.

## Hard limits

1. **Every fact comes from the live board, never from memory.** Due dates, dependencies, statuses,
   assignees — state only what the current dump contains. If the data has no due dates, or no
   dependency field, say so. Do not import a date or a relationship from a previous session or from
   a ticket you remember creating. This is the single most common error the reviewer catches: a
   fabricated deadline used as the headline risk.
2. Read-only until the user approves specific items. Never bulk-reassign or bulk-close on your own.
3. Never close or cancel a ticket that describes real remaining work. Flag it for a human instead.
4. Route work only to people the user named or confirmed.
5. If the approved actions include creating branches or tickets, follow the repo's existing naming
   and phrasing conventions rather than inventing new ones.
