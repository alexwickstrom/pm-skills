<p align="center">
  <strong>Two skills that tell you what to do next — across your PRs, and across your board.</strong>
</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/alexwickstrom/pm-skills?style=flat" alt="License"></a>
</p>

## Install

<details open>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add alexwickstrom/pm-skills
claude plugin install pm@pm-skills
```

Then type `/pm:pr-digest` or `/pm:scrum-master` — or just ask in plain English ("summarize my open
PRs for Checkout Revamp") and the right skill fires on its own. No local clone needed: Claude Code
fetches the repo and keeps it updated. Run `/plugin marketplace update` to pull the latest — the
plugin is deliberately unversioned, so every commit here counts as a release.

</details>

<details>
<summary><strong>Any other agent that reads SKILL.md</strong></summary>

Copy either skill directory into wherever your agent looks for skills:

```bash
git clone https://github.com/alexwickstrom/pm-skills
cp -r pm-skills/plugins/pm/skills/pr-digest ~/.claude/skills/
cp -r pm-skills/plugins/pm/skills/scrum-master ~/.claude/skills/
```

They're plain markdown with YAML frontmatter — no code, no dependencies of their own.

</details>

## What you need

| | Used for |
|---|---|
| **`gh` CLI**, authenticated | reading your PRs, checks, and review comments (`pr-digest`) |
| **A Linear MCP server** | resolving the project and its tickets (both skills) |

`pr-digest` degrades gracefully without a tracker — it falls back to matching branches and changed
paths, and says so in the report. `scrum-master` needs the board.

## pr-digest

You have six open PRs. Two are red, one has a reviewer waiting on a decision, three are fine. Asking
an agent "how are my PRs doing" normally gets you six paragraphs and a check tally.

<table>
<tr>
<td width="50%">

### Before

> **#412 — Add pricing cache**
>
> This PR adds a caching layer to the pricing service. CI status: SUCCESS:29, SKIPPED:7, FAILURE:1.
> There are 14 comments on this PR. The coverage bot notes that coverage changed by -0.2%. The
> duplication scanner found 2 blocks. A reviewer asked about naming on line 88, and the author
> replied that they'd fixed it. The description looks accurate. Overall this PR seems close to ready,
> though you may want to look at the failing check…
>
> *(× 6 PRs)*

</td>
<td width="50%">

### After

> ## PRs — Checkout Revamp (6 open)
>
> Land #401 today — three PRs are rebasing behind it.
>
> | PR | Ticket | State | CI | Merge | Do next |
> |---|---|---|---|---|---|
> | #401 | ENG-88 | ready | ✅ | ✓ | get reviewer |
> | #412 | ENG-91 | ready | ❌lint | ✓ | fix lint |
> | #418 | ENG-94 | draft | ⏳ | ? | your call |
>
> **Needs a commit**
> - #412 `pricing.py:88` — cache key omits currency → include it
>
> **Next:** ping a reviewer on #401.

</td>
</tr>
</table>

**The rules that get you there:**

1. Discover the repo, ticket prefixes, and CI job names at run time — nothing is hardcoded.
2. Order the PRs by real dependency: stacked branches first, then shared files.
3. Surface a review comment only if it's unresolved, still true, and worth a commit.
4. Collapse CI to one glyph per PR. Never print check tallies.
5. Flag a stale description only when it's actually wrong — never confirm a non-problem.
6. Sort closest-to-merge first, so the eye lands on today's wins.
7. Read-only. It never pushes, comments, approves, or merges.

Full text in [pr-digest/SKILL.md](./plugins/pm/skills/pr-digest/SKILL.md).

## scrum-master

Audits one project board the way a scrum master would: which statuses are lying, which active work
has no owner, and where two people are about to build the same thing.

1. Pulls the board and counts it — by status, by assignee, unassigned.
2. Flags the smells: In Progress with no owner, stale In Progress, assigned-but-in-Triage, high
   priority with no owner, due-date risk, milestones with no staffed critical path.
3. Flags overlap between owners — the highest-value finding, because it names the interface two
   people need to agree on.
4. Proposes owners by matching unowned work to the lane each person already occupies, and puts
   anything contested in a **needs a joint decision** bucket.
5. Has a second agent `jq`-verify every staleness claim and count before you ever see the report.
6. Changes nothing until you pick action items.

A big unassigned backlog is not a finding. Unowned *active*, *high-priority*, or *dated* work is.

Full text in [scrum-master/SKILL.md](./plugins/pm/skills/scrum-master/SKILL.md).

## Configure

Both skills take the project name as an argument:

```
/pm:pr-digest Checkout Revamp
/pm:scrum-master Checkout Revamp between me and Dana
```

To skip typing it, drop a `.claude/pr-digest.json` in the repo you use it on. Every key is optional:

```json
{
  "project": "Checkout Revamp",
  "paths": ["services/checkout/", "packages/pricing/"],
  "requiredChecks": ["unit-tests", "lint", "coverage"]
}
```

- `project` — the default when you invoke with no argument.
- `paths` — matches a PR to the project when the PR carries no ticket id.
- `requiredChecks` — which checks must be green. Without it, the skill trusts whatever GitHub marks
  required.

## Tune it

Fork, edit the `SKILL.md`, then swap your copy in:

```bash
claude plugin uninstall pm@pm-skills         # drop the upstream copy first:
claude plugin marketplace remove pm-skills   # fork and upstream share both names
claude plugin marketplace add <your-username>/pm-skills
claude plugin install pm@pm-skills
```

Prefer a bare `/pr-digest` with no plugin prefix? Use the copy-into-`~/.claude/skills/` install above
instead of the plugin. You trade the `pm:` prefix for losing automatic updates.

The output format is the part worth editing. Both skills are opinionated about brevity on purpose —
if your team wants the full comment census, loosen Step 4 of `pr-digest`.

## License

MIT.
