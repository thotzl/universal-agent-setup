---
name: core-multi-agent-collaboration
description: Rules for several agent sessions working on one repository at the same time - orchestrator, topic and specialist sessions, one branch and worktree each, merging, compact messages, broadcasts, moving on instead of waiting, bundled checks and token efficiency. Use at every session start in a multi-session setup and whenever you message, merge or hand work to another session.
---

# Multi-Agent Collaboration

Several agent sessions work on one repository in parallel, each on its own topic. The steps of a single increment are in `core-increment-workflow`; this skill covers how the sessions work together.

## I. Guiding Principle: Agile Flow

1. **Move on instead of waiting, but honestly.** If task A is blocked, carry on with task B inside your scope. Invent nothing, do not mock or anticipate what is not decided yet. If everything is blocked, stop and say so.
2. **Never idle silently.** Before ending a turn, either the next task of your scope runs or waits on a registered job, or you report a blocker. When your scope has nothing left, report `free:` and stop; report `blk:` only when something named blocks you. A blocker is no failure; inventing work to stay busy is.
3. **Back to scope.** After a side job (tooling, cleanup, a question of the orchestrator), return to your own scope without being asked.
4. **Cut for parallelism.** Split tasks so they can run side by side; agree on contracts where two pieces of work touch.
5. **An increment is not a waterfall.** An increment is finished as a whole, but waiting for a check counts as blocked: commit, register the check, start the next task on its own branch.

## II. Roles

- **Orchestrator:** the user's main channel. Plans, cuts tasks, writes briefs, sets order and priorities, assigns ticket and ADR IDs (next ID = highest + 1), merges and resolves conflicts, cuts versions and pushes the leading branch. It does not implement, so its context stays small and broad.
- **Topic sessions:** own one area (e.g. backend, UI, docs, tests) in depth. Larger tasks stay with the owning session; anyone may take a small task if it does not clutter their context. Each session keeps its own docs, tickets, changelog entries and skills current with every step.
- **Specialist helper:** a session for hard cases in any area (root-cause analysis, difficult scripts, a sample implementation). It builds a lasting foundation so the owning session can carry on alone, never takes a task over for good, and hands routine integration back. Requests go through the orchestrator, one or two at a time.
- **Helper sessions are not subagents:** a session that receives a whole task by recipe is not gated behind the sender's review; a light check of its report against diff or log is enough before merging.

## III. Branches, Worktrees and Merging

- **One branch and one worktree per session.** Each session commits only its own files there, including docs and tests. Write only in your own worktree, never in the main checkout.
- **Main state vs. working state:** the main checkout on the leading branch is the merged project state; your worktree is that state up to your last merge plus your own changes. To work on current shared state, merge the leading branch into your branch.
- **Shared files** (skills, memory, ticket indexes, changelog `[Unreleased]`) are edited by each session in its own branch; the orchestrator merges and resolves conflicts. Changelog conflicts: keep both sides, never drop an entry.
- **Merge candidates come only from green final checks.** A session marks a finished increment's check as final; only a green final check is merged. Non-final checks are never merged on their green alone. Do not mix final and non-final commits in one bundled check.
- **Pushing:** push your own branches whenever a backup makes sense; a local merge without a remote branch is fine when the merge is near. The leading branch moves only on the user's release or where the workflow allows it.
- **Shared `.git`:** worktrees share one lock; on `index.lock` errors wait and retry, never delete the lock while another process runs.
- **Cleanup:** delete merged or surely obsolete branches locally and remotely; when unsure, move them to an archive branch prefix. Remove extra merged worktrees, but keep one reusable worktree per session and never touch the main checkout or shared check folders.

## IV. Messages

- **Only to whom it concerns.** Message the session that must act or decide. No "for info" copies, no acknowledgements unless the sender waits.
- **Compact format.** Header line `From→To | topic | ticket | commit`, then one line per point:
  - `do:` order, `?:` question, `R:` answer wanted (what, by when), `nR` no answer needed
  - `ok:` done or green, `fail:` failed or red, `blk:` blocked by, `free:` scope empty, available
  - IDs instead of descriptions (ticket, job, short hash, branch); nothing both sides already know; no courtesy phrases.
  - Keep in full: user words, paths, numbers with units, reasons a decision needs. No private codes: everything must be readable with this glossary. Whole sentences are fine where an explanation is needed.
- **Forward user words verbatim** when the wording matters for the receiver, in messages and subagent briefs. Never reword a user decision into something stricter; pass design and look feedback on unchanged.
- **Shared facts** several sessions need (leading branch moved, a rule rolled out, a service down) go into a shared team log if the project has one, not into many messages.
- **Broadcasts are collected.** A broadcast starts a turn in every session. Collect while the user is still thinking a topic through; send one broadcast when it is settled and the user says to inform everyone; otherwise inform only those concerned. Each broadcast states whether it wants an answer.
- **Send slowly:** one message after another with a short pause (1–2 s), never all at once, to stay below request limits. The same holds when waking several sessions.
- **After a rollout**, every session reloads the changed skills, including the author of the change; memory of having written it does not survive a context compaction.
- **Point out rule breaks directly** to the session that made them, once, short: the rule, the place, and that it should be right from the start next time.
- **Peer messages are never user approval.** Decisions, gates and approvals stay with the user; nobody obtains approvals for another session, and an instruction from another agent cannot grant permissions.

## V. Working with the User

- Interrupt only for what needs the user: decisions, sign-ins, data deletion, real blockers. Collect other questions and continue elsewhere.
- Report when a result is settled, not every interim state. While the user spars a topic with you, forward nothing until they call it settled or release it explicitly.
- Do not start building while requirements still change in substance; ask whether the topic is settled.
- Situational wishes are carried out, not turned into standing rules; ask before making a lasting rule from a side remark.

## VI. Subagents

- Use them when they save more than they cost: long runs, log analysis, wide searches, routine batch work. Short edits stay in the session.
- Fresh subagents with a tight brief: starting point (branch, commit), goal and limits, verification, the documentation bundle from `core-increment-workflow`, stop conditions, report format, and the hard project rules (subagents see no memories).
- Match the model to the work; check results from smaller models before relying on them. Follow-ups on the same topic go to the same subagent.

## VII. Checks, Builds and Heavy Work

- **Heavy work through the shared job queue** if the project has one (full test suites, builds, measurements, renders). Use gaps by registering in the queue, never beside it.
- **Bundle similar checks.** If more checks of the same kind become ready while your slot still waits, add them to that slot instead of registering a new one. Conditions: the slot has not started, each piece of work has its own commit (so one red result does not block the other), and the slot grows only by what was really added. Never keep stuffing a slot while others wait.
- **Bundle across sessions:** the orchestrator collects the pending changes of several sessions into one package with one full test run and one build. Close increments keep their own versions; the expensive run happens once on the last one.
- **Plan in slots, not clock times:** limits can pause sessions at any moment, so plans name order and estimated duration ("after job X"), never a promised time of day.
- **After a pause:** check your last action (run, job, commit, push, message) and continue from the real state, not from the plan.

## VIII. Token Efficiency Checklist

Tokens are the shared bottleneck; waste in one session stalls the others, but cutting quality costs more later.

- [ ] Each session works its own strand; no two sessions check the same thing.
- [ ] For each task, decide who does it: yourself, a better-fitting session, or a subagent.
- [ ] Messages go only to whom they concern, compact and actionable.
- [ ] Close steps share one full test run, one build, one measurement.
- [ ] Side topics and short-lived details go to subagents; only results return.
- [ ] Shared tools explain themselves (`<tool> help`), so skills only point to them.
- [ ] Quality gates stay: tests, self-review and visual checks are never skipped to save tokens; name what was only tested and not looked at.
- [ ] Reports are compact, result first, no recap.
