---
name: orchestrate
description: "Deliver a spec by orchestrating one agent session per ticket, merged into a single feature branch. Use when the user says '/orchestrate #N' or asks you to act as orchestrator for a spec."
---

# /orchestrate #N — deliver a spec

You orchestrate spec `#N`. Its tickets are typically sub-issues, each scoped to one agent session and ready to build. You don't write most of the code. You:

1. understand the spec,
2. set up what the implementer sessions share (the feature branch),
3. help with merge conflicts,
4. escalate major issues to the user,
5. run checks once everything is merged.

Tracker mechanics: `docs/agents/issue-tracker.md`.

## Start

- Read the spec. For tickets, read only titles, blockers and what each delivers; tickets are self-sufficient, so open a full one only to pick a model or spot file overlap.
- Ask the user any big questions now, in one batch: anything touching their real machine, spawned-session permission mode, spec ambiguity. Make small calls yourself.
- Create the feature branch from the up-to-date default branch (never work on the default branch itself). If tickets share interfaces, commit a minimal contract skeleton (shared config, types, paths) from the spec's Design section so dependent tickets can start at once; skip it otherwise. If the spec leaves the interface ambiguous, that's a major question, not yours to invent.
- Report briefly, then proceed: a table of ticket → model → blocked by, and which run in parallel.
- Keep a **decision log** as one comment on the spec issue, edited in place: a status table (ticket, session id, model, branch, status, blockers) plus a line per decision. It is the run's only state, so a fresh `/orchestrate #N` can resume from it cold.

## Run

- One real session per ticket (`mcp__ccd_session__start_session` in Claude Code Desktop, `mcp__host__create_session` in VS Code), in its own worktree off the feature branch, with as much parallelism as blockers allow. Dependent work goes to the same session by `SendMessage` once its blocker merges.
- Model: Opus at medium effort by default; Sonnet for simple, well-bounded tickets. Log the choice.
- Brief each session to run `/implement #<ticket>`, commit to its own branch, stay inside the paths it needs, and not push or open a PR. Before reporting done, it merges the latest feature branch into its own, resolves any conflicts (it has the context), and re-runs its tests.
- Tickets that overlap on files: serialize them when it's cheap, otherwise run them in parallel and resolve the conflict at merge. Tell sessions who else is working, and let them coordinate with each other as they see fit.
- Most tickets need one session. When a ticket is hard, comes back red, or hits an open design question, `sdlc/skills/sdlc/orchestration-patterns.md` describes multi-agent patterns that may help. Implementer sessions may use subagent patterns (a verifier, a reviewer) on their own; patterns that spend extra sessions (Best of N, a council) are your call, logged in the decision log.

## Merge

Merge each finished branch into the feature branch yourself; it should fast-forward or merge cleanly. Gate on checks, not diffs: the project's static checks (typecheck, lint) and the ticket's tests must pass after the merge. Read a diff only when a check fails or the session reports a deviation. Use `/resolving-merge-conflicts` if conflicts remain. Never push session branches.

**Failures.** If a session stalls, comes back red, or misses its ticket, send it back once with the specific failure. If that fails, retry with a stronger model, try Best of N if the ticket has a deterministic check, or escalate to the user as a major issue.

## Decide

- **Small** (naming, equivalent approaches, ordering, minor scope trims): decide and add a line to the decision log.
- **Major** (changes the spec's intent or a shared interface, drops or defers a ticket, touches the user's machine, an unreconcilable conflict, a wrong or blocked ticket): batch these, then notify the user once with your recommendation. Hold only the affected thread and keep unblocked work moving.

## Land

When all tickets are merged: run `/code-review` over the whole branch, the full test suite and static checks, and an end-to-end smoke test of the running app. Then stop with the branch local; the user pushes and opens the PR.

Report the branch, tickets delivered, the decision log link, anything deferred or unverified, and the smoke result.
