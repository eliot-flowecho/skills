---
name: uxdd
description: Turn an agreed spec into a plan ordered by the user's journey, then build it screen by screen with non-blocking UI review.
license: MIT
metadata:
  author: Eliot
  org: FlowEcho
disable-model-invocation: true
---

Build the product with UXDD (User eXperience Driven Development). By invoking
this skill the user has chosen both the method and this next step. Your job is
to fit the method to this product and start building.

## The method

1. Start from the first screen the user sees. Each slice builds that screen
   together with the logic behind it: frontend and backend are one slice, not
   two phases.
2. Follow the user's journey, in the order they use the product.
3. When the user-facing journey is done, build the admin side.
4. Build only the features some screen shows.
5. Keep one baseline schema per owner and change it in place; migrations start
   at the cutoff below.
6. Planning still happens up front: the spec is the planning. The plan only
   decides the order.

The method held up in real projects only with these readings. Apply all of
them, adapted to the product:

- **A screen is any surface a user meets**: a web page, a terminal session, a
  chat command, an SDK or plugin API. If the product's value shows up in a
  terminal (a first API call from Claude Code) or a chat reply, that moment is
  a screen, and the backend behind it comes early.
- **"Only what a screen shows" binds features, not invariants.** Money records,
  idempotency, trust boundaries (one-time setup tokens, sessions), access
  control and credential encryption are built in full, per spec, in the first
  slice that touches them.
- **Foundations every screen runs through are built for real in the first
  slice**: a plugin system, a sync engine, a public API that built-in features
  must use. Build the smallest production-grade version the first slice needs,
  with that slice as its first real consumer; later slices add capabilities.
  Public formats (SDK, CLI, wire formats) are fixed before their first
  consumer ships.
- **Risks that could overturn the architecture get a spike first**: memory
  ceilings, toolchain builds on target platforms, runtime choices. Each spike
  has a pass/fail bar and runs before the slices that depend on it. Budgets
  that grow with features (memory, cold start) are re-measured at each
  milestone.
- **A slice is a complete user action across surfaces**, not a page. Its
  acceptance is a runnable path through what the user does and sees, plus named
  checks for every invariant the slice touches.
- **Until the admin slice, seeds and dev commands stand in for the operator.**
  Seed data is re-runnable. Effects only an operator can trigger are domain
  functions behind dev-only commands, going through the same validation and
  write path the admin screens will use. The admin slice gives them screens,
  and its acceptance creates its own state through those screens.
- **The cutoff for schema resets is the first data that must survive**,
  including staging data handed out externally. Until then, coordinate resets
  with anyone sharing the database. A published format keeps compatibility
  regardless. Migrations that are product features (importers, plugin storage
  versions) are built as features.
- **Converge the model every few slices**: read only the schema and the
  glossary, unify names, merge duplicate concepts, drop unused fields, reset,
  reseed, and rerun the earlier slices' acceptance.

## Project layout

The code repo holds the product's code and nothing written for agents. The
project directory around it holds the rest, outside the code repo's git
(untracked, or in a git of its own): spec, plan, decision records, acceptance
suites, review records, handoffs, notes, and the agent instructions with the
user's standing permissions.

- **Comments explain the code in its own terms**: what it does and why,
  complete without the spec. Spec sections, plan letters, decision dates and
  who decided stay in the outside docs.
- **The agent instructions are one file in the project directory.** Every
  checkout of the code repo, main and each worktree, gets untracked
  `AGENTS.md` and `CLAUDE.md` links to it, listed in the repo's shared
  `info/exclude`, so every agent loads them wherever it starts.
- **One integration branch, `main`.** A deployment names the commit it
  deployed.
- **Each agent creates, uses and removes its own worktrees without asking**,
  with plain `git worktree add` (a harness-managed isolated worktree confines
  the session's git to itself, so it cannot merge without asking): one per
  task, in `<project>/worktrees/`, each
  directory named after its branch, its instruction links added at creation.
  Whoever merges a branch removes its worktree and deletes the branch in the
  same step.

## 1. Read what exists

Read the spec, glossary, decision records, any plan or handoff, and any code.
Read specs where they live, including online docs outside the repo, and note
any source you cannot reach.

Done when you can name every user role and walk each one's journey from first
contact to steady use, screen by screen.

If there is no agreed spec, the plan has nothing to order. Say so, recommend
grilling the requirements into a spec first, and stop.

## 2. Write the plan

Write the plan as an ordered table: slice, what the user does in it, the
backend it brings out. Spikes go before the slices they unblock. The first
slice with UI also settles the visual direction and builds the preview from
[REVIEW.md](REVIEW.md). Put the method and its readings, adapted to this
product, at the top of the plan.

Questions the spec left open go into the slice that needs the answer. Only
those that would change the order are asked now.

Done when every feature in the spec sits in exactly one slice or is explicitly
out of scope, and every invariant, foundation and open question lands in the
first slice that needs it.

## 3. Settle the start

Send one message the user can answer in one reply: the plan as a short table,
then the facts and permissions only the user has, each with your recommended
default:

- where the project directory and the code repo inside it live;
- which external services that need credentials are mocked at their service
  boundaries, behind the production adapters, until real ones arrive (default:
  all of them), and which checks stay owed to a live run, including any paid
  calls;
- standing permissions: who may merge into local main and after which checks
  (default: each agent, after its own checks pass), pushing and deploying
  (default: ask each time);
- the split of work with any partner agent, and each agent's own test database.

End with exactly one decision: approve the plan, with your recommendation.

When the user approves, record in the agent instructions in the project
directory what every later session needs without this skill: where the plan
is, the project layout above, the review rules from [REVIEW.md](REVIEW.md)
adapted to the project, the rhythm in step 4, and the user's answers as
standing instructions, so agents whose prompts the user cannot answer directly
can rely on them. Record only what the
user actually agreed to; approving the plan grants nothing else. Then start the
first slice.

## 4. Build

Work through the slices in order. In each slice:

- build the screens and their backend together, through the real foundations;
- put each screen into review as soon as it renders, and keep building while it
  waits;
- when review feedback arrives, fix it, then resume where you were;
- at the end of the slice, send the report described in
  [REVIEW.md](REVIEW.md), with what now works and how to try it, and start the
  next slice.

Reports are progress notes: send them and keep working in the same turn.

Ask the user only for decisions that are theirs: product trade-offs, a choice
of taste between options, facts only they know. Ask exactly one question, with
a recommended answer, and keep building whatever does not depend on it.

Done when every slice's acceptance passes and every screen is approved: the
gate for the first release.
