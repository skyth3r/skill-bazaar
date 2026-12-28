---
name: review-loop
description: Review the committed changes on a branch, fix the findings, and re-review for up to five rounds. Use only when the user asks for review-loop by name or for a review-and-fix loop, or when the implement or implement-parallel skill calls it. Never pushes.
argument-hint: "[--jira|--linear] [issue key or URL, plan .md path] [base ref]"
---

# Review loop

Done when every branch under review has a completed review listing no findings, or has had five completed rounds.

A **caller** is a skill that invokes this one, such as `implement`. A caller's rules replace the ones here where they differ. With several branches, load this skill once and count rounds and findings per branch.

## 1. Inputs

**From a caller**: per branch, the worktree path, the fixed point (use it as given, never recompute it), and the spec (loaded source, agreed scope, acceptance criteria). Go to step 2.

**Standalone**: work them out. Everything here is optional for the user to supply.

- **Worktree**: the current checkout. On the default branch or a detached HEAD, stop and ask the user for a branch. With uncommitted changes, stop and ask the user to commit them. Where the repo or user conventions require an isolated worktree and this checkout is not one, stop and say so before changing anything.
- **Fixed point**: `git merge-base <base> HEAD`, where `<base>` is the given ref, else `origin/HEAD`, then `main`, `master`, or `trunk`; ask only if detection fails.
- **Spec**: a plan file (read it and what it depends on; leave it untouched), or a Jira or Linear issue (read the issue and its comments; never change its status or anything else on it). A `--jira` or `--linear` flag or a URL names the tracker; a bare key takes it from `docs/agents/issue-tracker.md`, else from the single connected tracker MCP server, and with both connected, ask. A spec that was given but cannot be loaded (tracker unavailable or unauthenticated, missing file) is never treated as none: say so and ask the user to paste it. With no spec given, there are no acceptance criteria.

## 2. Rounds

Each round runs in the worktree with all branch changes committed and the working tree clean, and reviews `git diff <fixed point>...HEAD`. An empty diff is not a completed review: return it as such.

### Claude Code

Needs the `codex` plugin (`/plugin install codex@openai-codex`). Missing: report review as not run, naming the install command, and return.

```bash
CODEX=$(ls -d ~/.claude/plugins/cache/openai-codex/codex/*/ | sort -V | tail -1)
node "$CODEX/scripts/codex-companion.mjs" review --wait \
  --cwd "<worktree>" --scope branch --base "<fixed point>"
```

- **Standalone with a spec**: the companion never sees it, so check each acceptance criterion against the diff yourself in every round. An unmet one is a finding.
- `--scope branch` reviews the committed branch; omitting it reviews the working tree whenever the tree is dirty. `--base` keeps the pinned comparison across rounds.
- `/codex:review` sets `disable-model-invocation`, so the companion script is the only way in from here. Skip `--json`: it buries the review under a `codex` key and flattens a real error into `"Reviewer failed to output a response."`
- **Two output shapes, so read the text rather than matching a string.** The app-server runtime prints `# Codex Review`, a summary, then `Full review comments:` with a `- [P1] <title> - <path>:<lines>` block per finding. The direct-CLI fallback prints `Verdict: approve|needs-attention` and `No material findings.` Either way the question is the same: does it list findings?
- On failure, `node "$CODEX/scripts/codex-companion.mjs" status` gives the job's phase and log, `setup` (both with `--cwd "<worktree>"`) names what is wrong. Report any setup or authentication action needed; configuration changes require separate authorization.

### Codex

Invoke the `code-review` skill. Supply the fixed point, the spec, and the worktree path. Its Standards and Spec reviews run in independent native subagents.

- Both axes must complete for a round to count. Preserve their separate reports. With no spec, tell `code-review` there is none; the Standards axis alone completes the round.
- Missing skill or subagent capability: report review as not run and return.

### Failed or incomplete rounds

A failed round counts as nothing and never establishes a clean review. Triage any findings it did return, as below. Report the cause and return with the review marked not run or incomplete, retaining completed rounds and any findings already returned. `Reviewer failed to output a response.` covers quota exhaustion, an expired login and a dead runtime alike; diagnose before claiming a cause.

### Acting on findings

- **Triage every finding** against the acceptance criteria, where there are any, and the repo's conventions (`CLAUDE.md`, `AGENTS.md`, `CONTEXT.md`, `docs/adr/`). Apply the ones that hold. A finding that contradicts a documented convention loses to the convention; keep the reason for every one you reject.
- Fix, re-run the repo's definition-of-done checks, commit, then run the next round.
- Findings still open after completed round five: stop and give the user each one with your read on it.

## 3. Return

Per branch: the review method, completed rounds, each rejected finding with its reason, open findings, anything left unverified, and whether the review was clean, capped (five completed rounds without a clean one; name any fixes no round has reviewed), incomplete, not run, or had an empty diff. A caller takes this into its own report. Standalone, report it to the user.
