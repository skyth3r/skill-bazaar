---
name: implement
description: Implement a Jira ticket, a Linear issue, a markdown plan file, or a plan written in the prompt end to end, with a sparring-partner subagent vetting the plan so the build starts without user sign-off - move the ticket to In Progress, scope it, build it on a worktree branch, simplify, run review rounds, ship through ship-pr. Use when the user gives a Jira key or URL, a Linear issue ID or URL, a path to a plan `.md`, or an inline plan to implement or start.
argument-hint: "[--jira|--linear] <issue key or URL, plan .md path, or inline plan>"
disable-model-invocation: true
---

# Implement a ticket or plan

Invoking this skill authorises moving a Jira ticket or Linear issue to In Progress, and starting the build once the plan and its sparring partner agree (step 2). That agreement stands in for any plan-approval rule in `CLAUDE.md` or `AGENTS.md`. Pushing, opening a PR, and any check or change against production wait for the user's go-ahead.

This workflow supports Claude Code and Codex. Select the execution paths below from the current host and its available tools; never infer the host from which plugins happen to be installed.

Where the repo has `docs/agents/issue-tracker.md`, its tracker, team, project, and state names win over the defaults here.

## 1. Load the source

Take the source from the arguments or the message; with none, ask for it. Pick the first that fits:

- **Tracker issue**: a `--jira` or `--linear` flag, a Jira URL (`*.atlassian.net`), a Linear URL (`linear.app`), or a bare key (`ABC-1234`). A bare key with no flag takes its tracker from `docs/agents/issue-tracker.md`, else from whichever single tracker MCP server is connected; both connected, ask.
- **Plan file**: a path ending `.md` that exists. Read it whole, plus any file it links to that the plan depends on.
- **Inline plan**: otherwise, the plan is the prompt text itself.

Tool prefixes and schemas vary by host: discover the available tracker tools and inspect their parameters before calling them. Tracker MCP unavailable or unauthenticated: say so, ask the user to paste the issue, and report the status moves as not done.

### Jira

Through the Atlassian MCP server:

- `getAccessibleAtlassianResources` once for the `cloudId`.
- `getJiraIssue` with `view: "evidence"` (includes issue links), then `listJiraIssueComments`. Read a linked issue only where the description leans on it. Operations not exposed as direct tools go through `discover`.

### Linear

- `get_issue` with `includeRelations: true`, then `list_comments`. Read a related issue only where the description leans on it.

### Status

- State already In Review or Done: report it and ask before continuing.
- Move the issue to In Progress unless it is there already:
  - **Jira**: `getTransitionsForJiraIssue`, then `transitionJiraIssue` with the transition whose target status is In Progress. No such transition: report the workflow's available transitions and continue.
  - **Linear**: `save_issue` with `state: "In Progress"`.

## 2. Scope

Done when the sparring partner signs off on the plan with every escalation answered by the user.

### Draft

- Read all applicable `AGENTS.md` and `CLAUDE.md` instructions, including referenced global guidance, plus `CONTEXT.md` and `docs/adr/` where present.
- **Acceptance criteria** missing from the source: derive them.
- **Decisions in the invoking message** override the source text. Fold the scope they imply (dead code to delete, docs to realign) into the plan.
- **Plan**: each acceptance criterion paired with the change that meets it, what stays untouched, the open decisions with the option you favour and why, and the blast radius (migrations, production data, auth, payments, deploy config).

### Spar

The **sparring partner** is a read-only subagent that pressure-tests the plan against the source, the code, and the repo's conventions. Brief it with the source (issue and comments, or plan text), the plan, the repo path, and the conventions files. Ask it to check the plan against the actual code and return one of:

- `AGREE`: the plan holds.
- Objections, each tagged `blocking` or `suggestion`, with the evidence (file, line, source quote).
- `UNSURE`: a point neither the source, the code, nor the conventions settles.

Answer every objection: amend the plan, or rebut with evidence. Send the answers and the amended plan back to the same subagent so it keeps its context. One review plus one answer is a round; cap it at three.

- **Claude Code**: the `Agent` tool with `subagent_type: "Plan"`; later rounds go through `SendMessage` to that agent.
- **Codex**: a native subagent, continued in the same thread.
- Host cannot dispatch a subagent: report sparring as not run, present the plan, and wait for the user's approval.

### Escalate

Ask the user only for these, in 1-3 targeted questions. Each gives both positions and the recommendation where the pair has one:

- A `blocking` objection still open after round three.
- An `UNSURE` the pair cannot settle by reading further.
- An open decision the source leaves to a person (options without a recommendation), or domain logic such as tiers, billing, or permissions.
- Blast radius in the plan: confirm before building that part.
- **Blast-radius unknowns** (row counts, deploy hooks, whether a migration auto-applies): check read-only once the user allows it; when access fails, hand the user the exact place to look.

Fold the answers into the plan and start building. Everything else the pair settled stands without user review; record each such decision for step 6.

## 3. Build

Done when every acceptance criterion maps to a change or a stated reason it needs none, and the repo's definition-of-done checks pass.

- Follow the current host's instruction precedence and the repo's branch, worktree, and setup conventions.
- Inspect the current checkout before creating a worktree. Reuse it when it is already the isolated worktree for this work. In a managed checkout where branch or worktree creation is unavailable, report the limitation and use the host's supported handoff rather than bypassing it.
- Resolve the review base from `origin/HEAD`, then `main`, `master`, or `trunk`; ask only if detection fails. Pin `git merge-base <base> HEAD` as the **fixed point** for simplification and every review round.
- Commit on the branch.

## 4. Simplify

Done when the agent's pass is applied or rejected and the definition-of-done checks pass again.

- **Claude Code**: the `code-simplifier:code-simplifier` agent.
- **Codex**: dispatch a native subagent to simplify the branch's changes.
- Host cannot dispatch the pass (on Claude Code, the plugin installs with `/plugin install code-simplifier@claude-plugins-official`): report simplification as not run, naming the fix for the user, and continue to step 5.

Give the simplifier the worktree path, the `git diff <fixed point>...HEAD` range, the acceptance criteria, and the repo conventions it must hold to (`CLAUDE.md`, `AGENTS.md`, `CONTEXT.md`). Tell it to preserve behaviour and to leave tests alone unless a test is itself the duplication.

- **Behaviour changes are out of scope.** Review the agent's diff. Reject anything that alters what the code does, or that a documented convention contradicts, keeping the reason for step 6.
- Re-run the repo's definition-of-done checks, then commit any applied simplification separately so the review covers it too.

## 5. Review loop

Done when the `review-loop` skill (in this plugin) returns.

Invoke it with the worktree path, the fixed point, and as the spec the loaded issue or plan, the agreed scope and the acceptance criteria. Skill unavailable: report review as not run, never as clean, and continue to step 6.

## 6. Record and hand back

- Report to the user: the decisions the pair settled and the ones the user made, sparring rounds and any objection overruled with its reason, what changed, checks run, the simplification pass, the review method and completed rounds, each finding rejected with its reason, anything left unverified. Leave a plan file untouched.
- On approval: invoke the `ship-pr` skill (in this marketplace), passing the tracker and issue key where there is one. It runs the local checks, pushes, opens the PR, watches CI to green, and sets the issue to In Review with the PR attached. `post-merge` picks up after the merge.
