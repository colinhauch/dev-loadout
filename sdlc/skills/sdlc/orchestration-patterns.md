# Orchestration patterns

Ways to put more than one agent on a piece of work. They are guidance, not rules: combine them, adapt them, or skip them. Extra agents can bring fresh perspectives or let work proceed in parallel, but coordination also takes time and attention. A pattern is worthwhile when the benefits outweigh that cost. Reach for a pattern when a signal below says it will. Picking a reasonable pattern matters more than picking the perfect one.

Each pattern ends with an **In our SDLC** line describing how this repo already uses it. Those lines are the part to rewrite when adapting this document elsewhere.

## Choosing

| Signal | Consider |
|---|---|
| The task is small, or one agent can hold all of it | Single thread |
| A plausible-but-wrong result is likely, and a fresh reader could catch it | Builder and verifier |
| The work splits into parts that share little, or can once interfaces are fixed | Lanes |
| Several attempts could pay off, and a check or a person can compare them | Best of N |
| An important, hard-to-reverse decision has no clear winner or has several distinct approaches to the same goal | Council of agents |
| The change is large or risky | Team of reviewers, after any of the above |

Patterns chain. In a generic workflow, for example, a council might settle a design, lanes with builder and verifier or Best of N might build it, and a team of reviewers might check the result.

## Evidence

Evidence helps the main thread assess a worker's claim without redoing the work: a test result, a test that failed before and passes after, command output, a screenshot, or a pointer to the exact line. Weigh claims against the evidence available and the cost of being wrong: a check the worker already ran may be enough, while a surprising or consequential claim deserves closer verification. A summary and a pointer to the rest usually convey more than a full log.

## Kinds of agents

Subagents usually run within a parent session and suit bounded work such as search or review. A separate session suits longer-lived work such as a ticket and can often be messaged or resumed. Capabilities and costs vary by host, model, and context size; a cheaper model can be a good fit for a narrow task. Hosts expose sessions differently; Claude Code Desktop has `mcp__ccd_session__start_session` and VS Code has `mcp__host__create_session`.

Giving a worker the relevant source directly (the ticket, spec section, or report) preserves detail that a relay might lose. Quoting the user's or another agent's words verbatim can help preserve their meaning. **In our SDLC:** tickets are self-sufficient, and the brief is "run `/implement #<ticket>`".

## Builder and verifier

**What it is.** One agent makes the change and a separate agent, with a fresh context, checks it against what was asked. The fresh context can expose assumptions the builder missed.

**Use when** correctness depends on something tests do not cover, such as matching the spec, or when the builder has worked long enough to anchor on its own approach.

**Skip when** an automated check already decides correctness, or the change is small enough to check at a glance. The cost is one more context and a round trip whenever the verifier finds something.

**Doing it well.** The requirement and the result give the verifier a fresh view without the builder's narrative. When read-only access matters, the host's permission controls can enforce it. Relevant evidence helps the main thread weigh consequential verdicts.

**In our SDLC:** `/implement` ends with `/code-review`, whose Standards and Spec subagents are the verifiers.

## Lanes

**What it is.** The work is split into parts that run in parallel, one agent each, and the main thread integrates them.

**Use when** the parts share little, or can be made to by committing their shared interfaces first.

**Skip when** the parts depend on each other's in-progress decisions. Every lane costs a full context, and integration is work the main thread owns; tightly coupled lanes can cost more in merging than they save.

**Doing it well.** Vertical slices, narrow paths through the layers, are usually the stronger choice because each can be verified and landed on its own. Layer-based lanes can still make sense; slices may touch more shared files and create more merge work. A shared contract can reduce coordination, and separate worktrees keep concurrent edits from colliding, though they still need merging.

**In our SDLC:** `/to-tickets` cuts a spec into tracer-bullet slices sized to one session, and `/orchestrate` runs unblocked tickets in separate worktrees and merges their branches into the feature branch. Wide refactors are the exception and use expand–contract instead (see `/to-tickets`).

## Best of N

**What it is.** Several agents independently attempt the same problem, and a person or agent chooses the best result. Attempts can run in parallel or independently in sequence.

**Use when** several attempts may be worthwhile and a check or a person can compare their results. A council adds agent judgment when a consequential choice needs broader perspectives.

**Skip when** one attempt will probably succeed. The cost is roughly N attempts.

**Doing it well.** A shared check written beforehand helps compare candidates, though passing it may not prove the requirement is met. Different approaches, hints, or models can reduce convergence. Concurrent code attempts benefit from separate worktrees and the intended starting state. Claude Code worktrees default to the default branch unless configured otherwise; uncommitted changes may also be absent.

**In our SDLC:** suits a ticket that came back red and has a deterministic check (bug fixes are test-first), as an alternative to retrying with a stronger model. Competing `/prototype`s are Best of N when the human chooses among them.

## Council of agents

**What it is.** Several agents propose independently, then judge the proposals, and the main thread picks or synthesizes. Different agents can bring different perspectives to the decision.

**Use when** an important, hard-to-reverse decision has no clear winner or has several distinct approaches to the same goal: a design, an architecture, an API shape, a UX, or a contested research question.

**Skip when** the decision is cheap to reverse, or a single attempt and check are enough. The cost is every proposal plus the judging.

**Doing it well.** Different models or briefs can bring different perspectives, though they can still share blind spots. Proposals may reveal their authors, so weigh judges' reasons rather than votes alone. A synthesis can combine incompatible ideas; choosing one proposal and borrowing specific strengths may be safer.

**In our SDLC:** belongs at design time, while grilling an intent or drafting a spec. During `/orchestrate`, a council can inform a recommendation to the user when a design question affects the spec's intent or a shared interface.

## Team of reviewers

**What it is.** Several read-only reviewers examine the same change, each through a different lens, and the main thread weighs their reports.

**Use when** the change is large or risky enough that one reviewer's attention would spread thin.

**Skip when** the change is small. Each reviewer costs a context and produces findings someone has to weigh, and on a small change much of that is noise.

**Doing it well.** Lenses chosen for the change's risks, such as security or data integrity, are more useful than a fixed list. Reviewers can share blind spots, so agreement is a signal, not proof, and a finding from one reviewer may still matter. Reproducing or testing consequential findings when practical builds confidence; some valid findings are hard to demonstrate with an automated test. Narrow lenses can suit cheaper models, while an adversarial pass can challenge findings when the stakes justify its cost. A shared report shape makes findings easier to weigh.

**In our SDLC:** `/code-review` runs a two-reviewer team (Standards and Spec) after each ticket and over the whole branch before landing.
