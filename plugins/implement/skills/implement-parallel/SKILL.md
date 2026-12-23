---
name: implement-parallel
description: Implement several Jira tickets, Linear issues or markdown plan files at once - a sparring-partner subagent vets the plans, then builder subagents each build one on its own worktree branch, followed by simplify, review rounds and ship-pr. Use when the user gives two or more tickets or plan files to implement in parallel.
argument-hint: "[--jira|--linear] <two or more issue keys, URLs or plan .md paths>"
disable-model-invocation: true
---

# Implement tickets or plans in parallel

The main session is the **orchestrator**: it owns every conversation with the user, every worktree, every tracker change and every push. Subagents are **builders**: each works in one worktree and returns a report. **Item** below means one issue or one plan file.

Invoking this skill authorises moving each batch 1 Jira ticket or Linear issue to In Progress, creating worktrees, and starting the builds once the plans and their sparring partner agree (step 3). That agreement stands in for any plan-approval rule in `CLAUDE.md` or `AGENTS.md`. Pushing, opening PRs, and any check or change against production wait for the user's go-ahead.

This workflow supports Claude Code and Codex. Select the execution paths below from the current host and its available tools; never infer the host from which plugins happen to be installed.

Where the repo has `docs/agents/issue-tracker.md`, its tracker, team, project, and state names win over the defaults here.

**Without parallel subagents** (the host cannot run them), keep the same worktrees, footprints and checks, and have the orchestrator build one item at a time. Where the host caps concurrency, dispatch in waves.

## 1. Load the sources

Done when every item is loaded, or reported back to the user.

Take the sources from the arguments or the message; with none, ask for them. A single fresh item: ask the user to run `implement:implement` instead. A single deferred item being resumed stays here. Each is one of:

- **Tracker issue**: a `--jira` or `--linear` flag, a Jira URL (`*.atlassian.net`), a Linear URL (`linear.app`), or a bare key (`ABC-1234`). A bare key with no flag takes its tracker from `docs/agents/issue-tracker.md`, else from whichever single tracker MCP server is connected; both connected, ask. Trackers are decided per issue, so one run may mix them.
- **Plan file**: a path ending `.md` that exists. Read it whole, plus any file it links to that the plan depends on.

Inline plans are not accepted: ask for them as files.

Tool prefixes and schemas vary by host: discover the available tracker tools and inspect their parameters before calling them. Tracker MCP unavailable or unauthenticated: say so, ask the user to paste the issue, and report the status moves as not done.

An issue already In Progress, In Review or Done: report it and ask before including it. Do not change any status yet.

### Jira

Through the Atlassian MCP server:

- `getAccessibleAtlassianResources` once, then take each issue's `cloudId` from the site in its URL. A bare key with more than one site accessible: ask which. Keep the site with the item through to `ship-pr`.
- `getJiraIssue` with `view: "evidence"` (includes issue links), then `listJiraIssueComments`. Read a linked issue only where the description leans on it. Operations not exposed as direct tools go through `discover`.

### Linear

- `get_issue` with `includeRelations: true`, then `list_comments`. Read a related issue only where the description leans on it.

## 2. Plan and partition

Done when every item has a draft plan and a footprint, and sits in batch 1 or the deferred list.

- Fetch, resolve the base from `origin/HEAD`, then `main`, `master`, or `trunk` (ask only if detection fails), and record its commit. Plan, spar and create worktrees against that commit, reading code from `origin/<base>` rather than the current checkout.
- Read all applicable `AGENTS.md` and `CLAUDE.md` instructions, including referenced global guidance, plus `CONTEXT.md` and `docs/adr/` where present.
- **Acceptance criteria** missing from a source: derive them.
- **Decisions in the invoking message** override the source text. Fold the scope they imply (dead code to delete, docs to realign) into the plan.
- **Plan per item**: each acceptance criterion paired with the change that meets it, what stays untouched, the open decisions with the option you favour and why, and the blast radius (migrations, production data, auth, payments, deploy config).
- **Footprint** per item: source files, test files, schema or migrations, lockfile, shared config. Tests that mock a module do not share a footprint with that module's internals; tests that exercise it directly do.
- **Batch 1** holds items whose footprints are disjoint and whose prerequisites are already on the base branch, with at most one that adds a migration. The rest are **deferred**, to run after batch 1 merges.

## 3. Spar

Done when the sparring partner signs off on batch 1 with every escalation answered by the user.

The **sparring partner** is one read-only subagent for the whole batch, so it can catch overlap between plans. Brief it with every source (issue and comments, or plan text), every plan and footprint, the repo path, and the conventions files. Ask it to check each plan against the actual code, and the plans against each other, and return per item one of:

- `AGREE`: the plan holds.
- Objections, each tagged `blocking` or `suggestion`, with the evidence (file, line, source quote).
- `UNSURE`: a point neither the source, the code, nor the conventions settles.

Answer every objection: amend the plan, or rebut with evidence. Send the answers and the amended plans back to the same subagent so it keeps its context. One review plus one answer is a round; cap it at three.

- **Claude Code**: the `Agent` tool with `subagent_type: "Plan"`; later rounds go through `SendMessage` to that agent.
- **Codex**: a native subagent, continued in the same thread.
- Host cannot dispatch a subagent: report sparring as not run, present the plan, and wait for the user's approval.

### Escalate

Ask the user only for these, in targeted questions grouped together. Each gives both positions and the recommendation where the pair has one:

- A `blocking` objection still open after round three.
- An `UNSURE` the pair cannot settle by reading further.
- An open decision the source leaves to a person (options without a recommendation), or domain logic such as tiers, billing, or permissions.
- Blast radius in a plan: confirm before building that part.
- **Blast-radius unknowns** (row counts, deploy hooks, whether a migration auto-applies): check read-only once the user allows it; when access fails, hand the user the exact place to look.

An item with an unanswered escalation moves to deferred rather than holding the batch. Everything else the pair settled stands without user review; record each such decision, per item, for step 8.

### Finalise the batch

Sparring can widen a plan: **re-check every batch 1 rule** (footprints, dependencies, one migration) and defer any item that now breaks one. Show the user a table of item, footprint and batch.

## 4. Prepare worktrees

Done when every batch 1 item has its own worktree that passes the repo's setup steps.

- Resolve the main checkout from `git worktree list --porcelain`; the run may have started inside a worktree.
- Create worktrees one at a time from the commit recorded in step 2, following the repo's branch, worktree and setup conventions. Plan files have no issue key, so derive a unique branch name from each.
- Reuse an existing worktree only when it already belongs to that item. It must be clean (else stop that item and ask), and must contain the commit recorded in step 2. Inspect what it already changes first: scope outside the agreed plan is escalated as in step 3 (including blast radius) before anything else happens to it, and only approved scope joins the footprint; re-check every batch 1 rule. If the branch already has an open PR whose `baseRefName` is not `<base>`, stop that item and ask. If the commit is missing, merge that commit in with a merge subject that passes the repo's commit conventions, asking before resolving any conflict that touches the blast radius, then pin its fixed point. The orchestrator builds in none of them (the sequential fallback aside).
- Pin `git merge-base origin/<base> HEAD` per worktree as its **fixed point** for footprint checks, simplification and every review round.
- Worktrees unavailable: report it and stop. Never put two items in one checkout.

Once the worktrees are ready and the batch is final, move each batch 1 tracker issue not already In Progress to In Progress (deferred issues keep their status):

- **Jira**: `getTransitionsForJiraIssue`, then `transitionJiraIssue` with the transition whose target status is In Progress. No such transition: report the workflow's available transitions and continue.
- **Linear**: `save_issue` with `state: "In Progress"`.

## 5. Build

Done when every builder has reported done and passed verification, or its item is deferred or stopped. A resumed builder is still pending.

Snapshot the main checkout's `git status`, then dispatch all builders in a single message (Claude Code: `Agent` with `subagent_type: "general-purpose"`; Codex: native subagents). Record each agent against its item. Each prompt is self-contained:

```
You are building <item> in the worktree at <absolute path>, branch <branch>.

Source:
<full issue text and comments, or plan file text>

Approved plan:
<plan, acceptance criteria and footprint>

Rules:
- Work only inside <absolute path>. Use absolute paths; run commands with that directory as cwd. Files the source links to may be read by absolute path; edit only those in the footprint, inside your worktree, and never a plan file.
- Edit only files in the footprint. If the work needs a file outside it, commit the in-scope work, then stop and report which file and why.
- If you hit a decision the plan does not cover, commit what is done and stop. Report the question with the options you see and your recommendation.
- Other builders run alongside you: use port <assigned port, unique per builder> for any server, and never use git stash (it is shared across worktrees).
- <skip every database-backed check, and any check sharing a container stack, browser or emulator; the orchestrator runs them>
- Follow the repo's AGENTS.md/CLAUDE.md for commit style and definition of done.
- Never run a check or change against production: skip it and report it, so the orchestrator can ask the user.
- Commit on the branch. Do not push, open PRs, or change tracker state.

Report back with:
- STATUS: done | blocked
- Commits (git log --oneline <fixed point>..HEAD)
- Each acceptance criterion and the change that meets it, or why it needs none
- Last lines of each check's output
- Blocked: the question, options, recommendation
```

As each report arrives:

- **Blocked**: ask the user, then send the answer to that builder (Claude Code: `SendMessage`). It continues from its commits. If the answer widens the plan, first re-check every batch 1 rule and confirm any new blast radius with the user; where a rule breaks, defer this blocked item (keep its branch, finish it after batch 1 merges), leaving running builders alone.
- **Done**: verify before trusting it.
  - `git -C <worktree> status` is clean and `git -C <worktree> diff --name-only --no-renames <fixed point>...HEAD` stays inside the footprint.
  - The main checkout's `git status` matches the snapshot.
  - Every "needs none" criterion has evidence in the code at the step 2 commit; without it, send it back to the builder.
  - Check output is present and passing; if missing, run the checks in the worktree. A failing check goes back to that item's builder with the output, three times at most; after that, stop the branch, report it, and carry the others on. Checks that share a resource run one worktree at a time. For database checks, give each worktree its own disposable database. Reset an existing one only after the user confirms the target and what will be lost.

## 6. Simplify

Done when every batch 1 branch has had its pass applied or rejected and the definition-of-done checks pass again.

- **Claude Code**: one `code-simplifier:code-simplifier` agent per worktree, all dispatched in a single message.
- **Codex**: one native subagent per worktree.
- Host cannot dispatch the pass (on Claude Code, the plugin installs with `/plugin install code-simplifier@claude-plugins-official`): report simplification as not run, naming the fix for the user, and continue to step 7.

Give each simplifier the worktree path, the `git diff <fixed point>...HEAD` range, that item's acceptance criteria, the footprint as the file boundary, and the repo conventions it must hold to (`CLAUDE.md`, `AGENTS.md`, `CONTEXT.md`). Tell it to preserve behaviour, to leave tests alone unless a test is itself the duplication, and to skip checks that use a shared resource.

- **Behaviour changes are out of scope.** Review each diff. Reject anything that alters what the code does, or that a documented convention contradicts, keeping the reason for step 8.
- Per worktree: verify the diff stays inside the footprint, re-run the definition-of-done checks, then commit any applied simplification separately so the review covers it too.

## 7. Review loop

Done when every batch 1 branch has a completed review listing no findings, or has had three completed rounds.

Each round needs all branch changes committed and the working tree clean, and reviews `git diff <fixed point>...HEAD`. An empty diff is not a completed review: report it in step 8. Run the branches' reviews in parallel; a clean branch does not wait on a noisy one.

### Claude Code

Needs the `codex` plugin (`/plugin install codex@openai-codex`). Missing: report review as not run, naming the install command, and continue to step 8.

One run per worktree, all in a single message:

```bash
CODEX=$(ls -d ~/.claude/plugins/cache/openai-codex/codex/*/ | sort -V | tail -1)
node "$CODEX/scripts/codex-companion.mjs" review --wait \
  --cwd "<worktree>" --scope branch --base "<fixed point>"
```

- `--scope branch` reviews the committed branch; omitting it reviews the working tree whenever the tree is dirty. `--base` keeps the pinned comparison across rounds.
- `/codex:review` sets `disable-model-invocation`, so the companion script is the only way in from here. Skip `--json`: it buries the review under a `codex` key and flattens a real error into `"Reviewer failed to output a response."`
- **Two output shapes, so read the text rather than matching a string.** The app-server runtime prints `# Codex Review`, a summary, then `Full review comments:` with a `- [P1] <title> - <path>:<lines>` block per finding. The direct-CLI fallback prints `Verdict: approve|needs-attention` and `No material findings.` Either way the question is the same: does it list findings?
- On failure, `node "$CODEX/scripts/codex-companion.mjs" status` gives the job's phase and log, `setup` (both with `--cwd "<worktree>"`) names what is wrong. Report any setup or authentication action needed; configuration changes require separate authorization.

### Codex

Invoke the `code-review` skill per worktree. Supply the fixed point, that item's source and agreed scope as the spec, and the worktree path. Its Standards and Spec reviews run in independent native subagents.

- Both axes must complete for a round to count. Preserve their separate reports.
- Missing skill or subagent capability: report review as not run and continue to step 8.

### Failed or incomplete rounds

A failed round counts as nothing and never establishes a clean review. Triage any findings it did return, as below, before handing back. Report the cause, carry the other branches on, and continue to step 8 with the review marked not run or incomplete, retaining completed rounds and any findings already returned. `Reviewer failed to output a response.` covers quota exhaustion, an expired login and a dead runtime alike; diagnose before claiming a cause.

### Acting on findings

- **Triage every finding** against that item's acceptance criteria and the repo's conventions (`CLAUDE.md`, `AGENTS.md`, `CONTEXT.md`, `docs/adr/`). Apply the ones that hold. A finding that contradicts a documented convention loses to the convention; keep the reason for every one you reject.
- A fix that adds blast radius (even inside the footprint) or breaks a batch 1 rule needs the user's confirmation before any builder starts on it; unconfirmed, the finding stays unresolved.
- Send the fixes to that item's builder with the findings to apply, those rejected and why, and the footprint boundary. Verify its report as in step 5, then run that branch's next round.
- Findings still open after completed round three: stop on that branch and give the user each one with your read on it.

## 8. Record and hand back

- One summary table: item, branch, commits, checks, simplification pass, review method and rounds, anything unverified. Below it, the sparring rounds and, per item: the decisions the pair settled and the ones the user made, any objection overruled or finding rejected with its reason. Leave plan files untouched.
- An item whose builder reported done, passed verification and left no diff is reported as needing no change and is not shipped. Deferred items and branches with unresolved findings (from completed or incomplete rounds) or failing checks are not shipping candidates either. Ask once whether to push all the eligible branches, or which to hold back.
- On approval: invoke the `ship-pr` skill (in this marketplace) **one branch at a time**, passing the worktree path, branch, base branch, fixed point (both used in place of `origin/HEAD` for its local checks and PR target), and that issue's tracker and key where there is one. Pass the footprint and batch 1 rules as limits too: a fix that would break them, or adds blast radius (even inside the footprint), comes back to you before anything is edited or run, to re-check the batch and ask the user. A branch that stays red does not hold back the others.
- List the deferred items and what they wait on. They become the next invocation once their prerequisites are on the base: at once if batch 1 has nothing to merge, otherwise after it merges and `post-merge` has run (it assumes `main`; on any other base, ask the user to update the base and remove merged worktrees).
- List no-op worktrees and their still In Progress issues, and ask the user how to close them.
