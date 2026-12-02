---
name: core-ops-and-ticketing
description: Local Markdown ticketing in .tickets/ with changelog and commit conventions. Use only in projects that track work in a .tickets/ folder instead of an external tracker such as Jira.
---

# Operations & Markdown Ticketing

## I. Strict Inquiry-First Discipline

To prevent aggressive overstepping and blind edits:

1. **No Casual Writes:** Never create, rename, or delete files or directories in response to casual user queries (e.g., "Do we have a ticket for X?", "What do you think of Y?"). Treat these strictly as inquiries.
2. **First Propose, Then Execute:** Always present proposed tickets, directories, or architectural designs as text in the chat first.
3. **Wait for explicit GO:** Do not execute changes until the user issues an explicit Directive (e.g. "Create ticket", "Execute").

If the project uses an external tracker (e.g., Jira, Linear, GitHub Issues), do not create a `.tickets/` folder; reference the tracker key in commits instead (e.g., `feat(scope): brief description (FDP-123)`).

## II. Markdown-Based Ticketing Space

In projects without an external tracker, all tasks, planning, and roadmaps are version-controlled in the `.tickets/` folder at the project root. If the project's `AGENTS.md` names another folder (e.g. `tickets/` without the dot), use that one. The status of a ticket is the folder it lives in:

```text
.tickets/
├── _template.md         # Optional ticket template
├── pool/                # Optional: ideas, not yet planned (status: pool)
├── open/                # Backlog tasks (status: open)
├── ongoing/             # Active development (status: ongoing)
├── closed/              # Completed and verified tasks (status: closed)
└── epics/               # Optional: umbrella tickets grouping several tickets
```

`pool/` and `epics/` are optional; create them only when the project needs them. A ticket that belongs to an epic names it in its frontmatter (`epic: TCK-NNN`).

### 1. File Naming Rules

- Filenames and internal ticket IDs must be **strictly status-neutral** (e.g., `TCK-101-database-fix.md`, NOT `TCK-OPEN-101.md`).
- This ensures that when moving a ticket (e.g., from `open/` to `ongoing/`), the file can be moved using `git mv` without changing the filename, preserving Git commit history and relative markdown links.

### 2. Creating a Ticket

1. **Search for duplicates first:** search all status folders (`pool/`, `open/`, `ongoing/`, `closed/`, `epics/`) for the topic. If an existing ticket covers it, extend that ticket instead of creating a new one.
2. **Next ID:** the highest existing ticket number across all folders + 1. Never reuse a number, also not from closed tickets.
3. **Single ID owner:** when several agents or sessions work in parallel, one coordinating agent (or the user) assigns the IDs to avoid collisions.
4. **Minimal content:** frontmatter (`id`, `title`, `status`, `created_at`, `updated_at`, optional `epic`, `depends_on`, `priority`), a one-to-two-sentence goal, a task checklist, and measurable done criteria. Use `_template.md` if the project has one.

### 3. Transitioning & Closing

- **Start Task:** Move file from `.tickets/open/` to `.tickets/ongoing/` with `git mv` and update status frontmatter.
- **Progress:** Tick completed tasks and add short, dated progress notes while working.
- **Complete Task:** Move file to `.tickets/closed/`, update status to `"closed"`, and add a `## Verification` section that records the exact verification commands, test counts, files (with line numbers where useful), and the date.
- Results of a closed ticket also go into the changelog and, if the project has one, the documentation or wiki; open work lives only in tickets.

## III. Atomic Changelogs & Commit Style

- **Atomic Release Steps:** Closing a ticket, updating the changelog (`CHANGELOG.md`), and committing changes must be executed as a single, atomic, semantic step.
- **Changelog:** Follow Keep a Changelog; new entries go under `[Unreleased]` until a version is cut. When merging branches, keep the entries of both sides.
- **Commit Format:** Conventional Commits in English. Every commit message must refer explicitly to its ticket:
  `feat(scope): brief description (ref TCK-101)`
- **Commits are publishing:** no absolute paths, user names, drive letters or secrets in committed files. Use repository-relative paths. Review the staged diff before committing.
