---
name: core-wiki-builder
description: Rules for the structure and articles of a linked Markdown wiki (Obsidian-style wikilinks, topic indexes) plus the functions compile, recompile and audit for a wiki built from local source material such as notes, transcripts, emails, docs folders or other repos. Use it to know the wiki structure and article rules whenever you add or edit wiki pages, and to run compile, recompile or audit on explicit request ("compile the wiki", "recompile all", "audit the wiki"). Not for answering questions from a wiki.
---

# Wiki Builder

Compile source material into a wiki of concise, cross-linked Markdown articles, keep it current as sources change, and audit its quality.

The compiled wiki is a primer, not a build artifact: once it exists, people also write content into it directly. That content is as valuable as the sources and must survive every compile and recompile.

## I. Who Uses What

- **Everyone writing wiki pages** (any agent or session) follows the structure and article rules below (sections III–V) and adds its own pages in place.
- **The functions compile, recompile and audit** (section II) touch the whole wiki. Run them only on explicit request, or when the project names a dedicated maintainer role for them (e.g. a docs agent) in its `AGENTS.md`.

## II. Modes

Pick the mode from the user's request or argument:

| Request | Mode | Details |
|---|---|---|
| `compile`, "build/update the wiki", "add these sources", no wiki exists yet | compile | `references/compile.md` |
| `recompile <file>` | re-integrate one source | `references/compile.md` |
| `recompile all` | re-integrate all sources and consolidate the whole wiki, incl. manual content (confirm first) | `references/compile.md` |
| `audit`, "check the wiki" | audit (read-only) | `references/audit.md` |

If the request is ambiguous between modes, ask. Read the matching reference file (relative to this skill's directory) before acting.

## III. Locations & Wiki Files

- **Wiki root**: `wiki/` in the project, unless the user names another target or the project's `AGENTS.md` defines one. All paths below are relative to the wiki root.
- **Vault root**: the folder containing `.obsidian/` if present, otherwise the project root. Wikilinks are written relative to the vault root, because that is how Obsidian resolves them.

```
<wiki-root>/
  _master-index.md     # entry point: every topic with a one-line description
  _sources.md          # source register: what to compile, with per-source instructions
  _processed.md        # manifest: which source files were compiled, when, into which articles
  <topic>/_index.md    # lists every article in the topic
  <topic>/<article>.md
```

### Source register (`_sources.md`)

The user decides which sources feed the wiki. The register persists that decision so a later `compile` without arguments knows what to scan.

```markdown
# Sources

| Source | Instructions |
|---|---|
| raw/ | all files |
| ../other-repo/docs/**/*.md | architecture decisions only |
| notes/meeting-2026-01-15.md | |
```

- A source is a file, a folder (recursive) or a glob; paths are relative to the project root.
- When the user names sources or instructions in a request ("also include X, but only Y"), add or update the rows, then compile. Removing a source from the register does not delete its articles; mention orphaned articles and suggest `audit`.
- **Code sources**: before adding source code (anything that is not prose, Markdown or text, e.g. `src/`, `*.ts`, a whole repo), ask the user to confirm and what to extract (e.g. public API, architecture, configuration). Record that answer as the row's instruction. Code produces noisy articles without a clear extraction goal.
- If `_sources.md` does not exist, the default source is `raw/`. Create the register on the first compile.
- Only local files and folders are supported as sources.

### Manifest (`_processed.md`)

```markdown
# Processed sources

| Source file | Modified | Articles |
|---|---|---|
| raw/01_email_initial-request.md | 2026-01-15 18:38 | project/stakeholders, requirements/scope |
```

- One row per source file, with its modification time at compile time and the articles it fed. The timestamp lets compile detect changed files, not only new ones; the article list lets recompile find what to update.
- **Legacy manifest**: if `raw/_processed.md` exists and `<wiki-root>/_processed.md` does not, the project uses an older format (plain list of paths, no timestamps). Keep using it as-is (append-only) so existing setups keep working, and offer a one-time migration to the new format.

## IV. Preservation Rules

### Source files are read-only

Never modify, move or delete source files. Sources are the ground truth (emails, transcripts, other teams' docs). All writes go to the wiki root (and the README, see section VI).

### Manual content is preserved

The wiki cannot be regenerated from sources alone, because people add content directly. Therefore:

- **Generated vs. manual articles**: every article the skill writes carries frontmatter listing its sources:
  ```yaml
  ---
  sources: [raw/03_workshop-transcript.md, raw/05_email-reply.md]
  ---
  ```
  An article without `sources:` is manual. Manual articles are never overwritten or deleted by the skill; it only adds links, index entries and (in `recompile all`) proposes restructuring.
- **Legacy wikis**: in a wiki built before this convention, no article has `sources:`. There, an article that cites source files or is evidently derived from one counts as generated-but-possibly-hand-edited: update it in place and add the `sources:` frontmatter, but ask before deleting or merging it. Articles with no source relation count as manual.
- **Manual additions inside generated articles**: generated articles may have been edited by hand, and there is no reliable way to tell which lines. When updating an article, edit it in place: integrate new information and keep everything already there. Do not rewrite an article from its sources alone.
- **Removing information**: remove a statement only when a newer source contradicts it; replace it with the new fact and list the change in the report.
- **Deleting or merging files**: deleting, renaming or merging an article that is manual or may contain manual edits requires the user's confirmation. Fix all links pointing to a moved article.
- **Archive policy (optional)**: if the project's `AGENTS.md` mandates archiving over deletion, outdated articles move to an archive folder (e.g. `_archive/wiki/` with its own `_index.md`) or stay in place marked as superseded with a dated addendum. This then also applies where the rules above allow removing a statement: keep the old text archived or marked next to the new fact.

## V. Article Conventions

- Generated articles start with the `sources:` frontmatter (see above); add new sources to the list when updating.
- Filenames: lowercase-with-hyphens, `.md`.
- Concise: bullet points over paragraphs.
- Every article ends with a `## Key Takeaways` section.
- Link related articles as `[[topic/article-name]]`. Never use wikilink syntax for a phrase that has no target file, as Obsidian creates ghost files for those.
- **Source evidence**: cite where a fact comes from.
  - Source inside the vault: Obsidian link to the file without `.md`, e.g. `[[raw/03_workshop-transcript]]`.
  - Source outside the vault: relative path in backticks, e.g. `` `../other-repo/docs/adr-007.md` ``, since a wikilink would not resolve there.
  - Location markers after the link (timestamps like `[12:27]`, email points like `P2`, section names) are project-specific: add them only when the user asks for it or the project's `AGENTS.md` defines such a format.
- Project conventions in `AGENTS.md` (or an equivalent agent rule file) override these defaults.

## VI. README

If the project README describes the wiki or its topics, update that part after the wiki changed so it reflects the current topics. Do not create a README that does not exist.
