---
name: core-increment-workflow
description: One fixed sequence for every task or increment, from plan and go to report, where tests, docs, ADR, ticket, changelog, commit and version always ship together as one bundle. Use for every piece of work that changes the repository.
---

# Increment Workflow

Every task, step or increment goes through the same steps in the same order. Steps 6 to 12 form one bundle: an increment is not done while any of them is missing.

**The steps are the order inside one increment, not a waterfall across increments.** While an increment waits (for a test slot, a review, an answer), start the next task on its own branch and prepare it. Finish the waiting increment as soon as its result arrives: green means complete and report, red means fix it next.

When several agents or subagents work in parallel, also follow `core-multi-agent-collaboration`, and put this workflow (steps 6 to 12 as one bundle) into every delegation brief. Parallel branches scale this workflow; they never replace the per-increment bundle.

## I. The Sequence

1. **Plan, then go.** Present the plan and wait for an explicit go. Implement nothing before it. Mode and gate rules: `core-project-workflows` section II.
2. **Read** the relevant docs or wiki pages, architecture decisions (ADRs), the ticket and the current code. The code plus the changelog is the truth; docs may lag behind.
3. **Ticket:** search for duplicates, then create or extend the ticket and move it to `ongoing` (`core-ops-and-ticketing`).
4. **Check sources.** Work only on the current versions of code, assets and data. Archive stale copies instead of deleting them, and note which version is current.
5. **Implement, with tests.** Unit tests for logic, integration or end-to-end tests where behaviour matters. Working mode and principles: `core-code-craft`.
6. **Test.**
   - Deterministic: build or compile, linters, the test suites. Never claim it works without a zero-exit-code run (`core-agentic-engineering` section II).
   - Visual, where the change is visible: run the application, look at it, take screenshots.
   - Targeted per commit, full on the collected state: a commit may run only the tests of its own area, unless it touches shared ground (core modules, schemas, build inputs) or its reach is unclear; then run everything. No test is ever dropped: the full suite runs on the merged state before any release or build.
   - Cheap before expensive: run a fast local check (compile, the affected test classes) before a long or queued full run, and again after a red result.
   - **No check run for docs-only changes.** A commit that changes only documentation (wiki, tickets, changelog, skills, memory, other `.md` files) on top of a state that was checked green needs no build and no test run. A tree that was already checked green with the same or more steps needs no second run. Docs that belong to code or tools (their own README, help texts) count as code.
7. **Docs / wiki:** update the page for the topic and its index, in place, keeping manual content. Follow the project's wiki rules (`core-wiki-builder` if installed).
8. **ADR:** write a new ADR for every architecture- or process-relevant decision, with the next free number, and add it to the ADR index. Only fundamental, direction-setting decisions get an ADR; details go into docs, ticket or changelog. If an existing ADR no longer matches reality, add a dated addendum or mark it superseded.
9. **Ticket and changelog:** tick the ticket's tasks and add a progress note; add the result under `[Unreleased]` in the changelog. When the ticket is done, move it to `closed` with `## Verification` (`core-ops-and-ticketing`).
10. **Skills and memory:** update skills and tool docs whenever there are new findings, scripts or flows. Write durable project rules into the project memory (one fact per file, with an index), never user-, machine- or session-specific details. Update the state or handoff files (`core-project-workflows`). Promote recurring helper scripts from scratch folders into the project's tool folders with a help text; delete one-offs.
11. **Commit** your own files by path, together with the docs, ADR, ticket, changelog, skill, memory and state files of this increment. Conventional Commits with the ticket reference; committing counts as publishing, so no absolute paths, user names or secrets. Review the staged diff first.
12. **Version per increment:** bump the changelog version (and any version field the project keeps in sync) and tag, in one commit. Every completed increment, and every feature taken over from another branch, gets its own version; never collect several features into one version at the end. Push according to the project's rules.
13. **Report** what is done, what was verified (test numbers, screenshots, the tested commit) and what is open. Collect questions that can wait for the end; interrupt only for real problems.

## II. Rules of Thumb

- **One bundle, always:** tests, docs, ADR, ticket, changelog, commit and version belong to the increment, not to a later cleanup.
- **Honest verification:** name what was only tested and not looked at, and which commit or version a run covered.
- **Bundled runs:** close increments keep their own version, changelog entry and tag; an expensive full run, build or measurement may run once on the last of them. If it fails, find the increment that caused it and fix it in the next version.
- **Project mapping:** the project's `AGENTS.md` names its concrete commands (build, test, lint), folders (wiki, ADRs, tickets, memory, state) and version fields. This skill stays generic; the project file fills in the specifics.
