---
name: pr-digest
description: >-
  Summarize your open PRs for one project as a single decision-first briefing. Use when asked to
  summarize open PRs, review a PR stack, check PR/CI status across a project, or on "summarize my
  PRs", "PR summary", "what's the state of my PRs", "review my open PRs for {project}". Resolves the
  project's tickets, finds matching open PRs, orders them by dependency, and surfaces only the review
  comments worth a commit, non-green CI, and stale descriptions.
license: MIT
---

# pr-digest

One screen that answers one question: what do I do next across my open PRs?

Read-only. This skill never pushes, comments, approves, or merges. It surfaces, then stops.

## What it produces

A one-line verdict, one table row per PR, and at most one line per review comment worth acting on.
Nothing else. A clean PR earns a single green row and a "get a reviewer" next step — no commentary.

## Step 0 — Resolve the context, never hardcode it

Everything project-specific is discovered at run time. Nothing in this skill names a repo, a
tracker workspace, a ticket prefix, or a CI job.

1. **Repo** — `gh repo view --json nameWithOwner -q .nameWithOwner`. Use the result in every
   `gh api` path.
2. **Project** — from the invocation args. If the user named none, read a default from
   `.claude/pr-digest.json` at the repo root. If there's still none, ask. Don't guess.
3. **Ticket prefixes** — from the tracker in Step 1, not from a pattern you assume. The generic
   shape is `[A-Z][A-Z0-9]+-[0-9]+`.

Optional per-repo config at `.claude/pr-digest.json`. Every key is optional:

```json
{
  "project": "Checkout Revamp",
  "paths": ["services/checkout/", "packages/pricing/"],
  "requiredChecks": ["unit-tests", "lint", "coverage"]
}
```

`paths` is a fallback signal for matching a PR to the project when the PR carries no ticket id.
`requiredChecks` names the checks that must be green; with no config, trust whatever the API
itself marks required.

## Step 1 — Find the project's tickets

With a Linear MCP server connected, load the tools you need
(`select:mcp__*Linear__list_teams,mcp__*Linear__list_projects,mcp__*Linear__list_issues`), then:

1. `list_teams` → the team keys in this workspace. These give you the real ticket prefixes.
2. `list_projects` → the project whose name matches the arg, case-insensitive, substring is fine.
3. `list_issues` for that project → build an `id → title → state → url` map. You need it to label
   PRs, to link tickets, and to spot project work that has no PR yet.

**Keep the `url` each API hands you.** Never build tracker or GitHub links by string template —
workspace slugs and hosts differ per user, and a constructed link is a broken link.

No tracker available? Fall back to matching on branch name and changed paths only (Step 2), and say
in the report that ticket state was unavailable.

## Step 2 — Find your matching open PRs

```bash
gh pr list --author @me --state open \
  --json number,title,headRefName,baseRefName,isDraft,url,updatedAt
```

A PR belongs to the project if **either** holds:

- Its branch or title carries one of the project's ticket ids.
- Its changed files fall under a configured `paths` entry — `gh pr diff <n> --name-only`.

Then, for each match:

```bash
gh pr view <n> --json number,title,body,headRefName,baseRefName,isDraft,mergeable,reviewDecision,statusCheckRollup,url
gh pr diff <n> --name-only
```

Run these in parallel across PRs. It's the slowest part of the skill.

## Step 3 — Order them

1. **Stacked branches** — when one PR's `baseRefName` equals another's `headRefName`, that's a hard
   dependency. Chain them base → tip.
2. **Shared files** — PRs touching the same files need a merge order. Name the shared file and the
   conflict risk.
3. **Logical build-up** — scaffolding and interface PRs land before the feature PRs that consume
   them.

State the ordering explicitly. When the PRs are genuinely independent, say so in one line instead of
inventing a sequence.

## Step 4 — Surface only the comments worth a commit or a decision

Fetch both streams for each PR, using the repo from Step 0:

```bash
gh api /repos/{owner}/{repo}/pulls/<n>/comments     # inline review comments
gh api /repos/{owner}/{repo}/issues/<n>/comments    # PR-level and bot comments
```

This is a filter, not a census. Noise is the enemy.

**Always drop:**

- Bot output that reports rather than requests: coverage and security scan summaries, dependency
  diffs, duplication reports, deploy previews, tracker linkbacks, and "job finished" status lines.
- Any thread where the author already replied *fixed / addressed / done / resolved*. Handled.
- Nits, style preferences, praise, and questions the author already answered.

**Surface only when all three hold:** the thread is unresolved, the flagged code still exists as
described (read the line and confirm), and it's a real correctness, security, data-loss, API-misuse,
or design problem. Then split into two buckets:

- **Fix** — closable in a commit. Write it as `#PR file:line — the problem → the concrete fix`.
- **Decision** — a reviewer is blocking on direction, not on code. Write it as
  `#PR — the question → needs your call`.

One line each. A PR with no surviving comment contributes nothing to this section.

## Step 5 — Reduce CI to one glyph per PR

Collapse `statusCheckRollup` into a single state. Never print raw check tallies —
`SUCCESS:29,SKIPPED:7` is unreadable.

- ✅ every required check green
- ❌ red — name the job that's blocking, taken from the rollup, not from a list you assumed
- ⏳ still running
- ⚠️ green but a required check is missing or skipped

Name a job only for ❌ and ⚠️. Use `gh pr checks <n>` for the failing-log link, and only on red PRs.

## Step 6 — Flag description drift only when it's wrong

Compare the diff against the PR body and against the docstrings on functions the diff touched.

Report only what is actually wrong: an empty or boilerplate body, a body claiming behavior the diff
doesn't contain, a stale docstring on a touched public function. Fold each flag into that PR's
"Do next" cell.

Never print "description: accurate" or "docstrings: fine". Confirming a non-problem is filler.

## Step 7 — Report

**Budget:** one verdict line, one table row per PR, ≤1 line per surfaced comment. No per-PR
paragraphs. If you find yourself writing a paragraph about a PR, compress it into its "Do next"
cell. The whole thing fits on one screen.

```
## PRs — {Project} ({count} open)

{One sentence: the single highest-leverage thing to do right now.}

| PR | Ticket | State | CI | Merge | Do next (≤6 words) |
|----|--------|-------|----|-------|--------------------|
| [#NNN](pr url) | [KEY-###](ticket url) | ready / draft / CR | ✅ / ❌job / ⏳ / ⚠️ | ✓ / ✗conflict / ? | get reviewer · rebase · fix coverage · your call |
```

- **Sort closest-to-merge first** — ready, green, mergeable, unblocked at the top; blocked and draft
  at the bottom. The eye should land on today's wins.
- `State` is `ready`, `draft`, or `CR` for changes-requested. `Merge` is `✓`, `✗conflict`, or `?`.
- `Do next` is the money column: one imperative phrase, no hedging.
- **Every PR and ticket reference is a clickable link, everywhere** — in the table, in bullets, in
  the merge-order lines, in the final line. Use the `url` fields from Step 1 and Step 2. Never a
  bare `#NNN`.

Then add only the sections that have content. Omit an empty section entirely; don't print a heading
with "none" under it.

```
**Needs a commit**
- [#NNN](url) file:line — the problem → the fix

**Needs your call**
- [#NNN](url) — the question

**Merge order** (only when PRs stack or share files)
- land X first; Y and Z rebase after — name the shared file
```

End with exactly one bold line: **Next:** the single most important action.

## Rules that make or break the output

1. **Read-only.** Never push, comment, approve, or merge. Surface, then let the user act.
2. **When in doubt, leave it out.** Every printed line has to change a decision.
3. **Discover, don't assume.** Repo, ticket prefix, project, CI job names, and URLs all come from
   the API on this run.
4. **No PR match?** Say it in one line, then list the project's open tickets that have no PR yet as
   candidate work — each as a clickable link with its title.
