# compile / recompile

All entry points share the same per-file processing (section "Process a source file") and the preservation rules from SKILL.md ("Manual content is preserved"). They differ in what they select and how far they restructure.

## compile (incremental, also first-time setup)

1. **Set up if needed** — If the wiki root does not exist, create it with an empty `_master-index.md`, `_sources.md` and `_processed.md`. This replaces a separate init step.
2. **Update the register** — If the user named sources or instructions in the request, add/update rows in `_sources.md` (ask first for code sources, see SKILL.md).
3. **Load state** — Read `_sources.md`, `_processed.md` (or the legacy `raw/_processed.md`), `_master-index.md` and the topic `_index.md` files.
4. **Select files** — Expand every register entry to its files (recursive for folders; skip manifest/register files and binary files). Select:
   - **new**: not in the manifest
   - **changed**: modification time newer than the manifest timestamp (get it via `stat`/`Get-Item`, not by guessing)
   The legacy manifest has no timestamps, so only new files are detected there.
   If nothing is selected, report that and stop.
5. **Process** each selected file (below).
6. **Update the manifest** — Add rows for new files, update timestamp and article list for changed ones. Never drop rows of files that still exist.
7. **Report** — Files processed (new / changed), articles created/updated, topics newly created, statements replaced because a newer source contradicted them, files skipped with the reason.

## recompile <file>

Re-integrate one source, e.g. after it was edited or the register instruction for it changed.

1. **Resolve** the argument to a source file (full path, relative path or partial name). Ambiguous → ask which one. No match → report and stop.
2. **Find its articles** via the manifest's article column and the articles' `sources:` frontmatter; for the legacy manifest, also search the wiki for articles that cite the file.
3. **Process** the file (below), updating those articles in place.
4. **Manifest** — Update the row (timestamp, articles); add it if missing, never duplicate.
5. **Report** — as for compile.

## recompile all

Re-integrate all sources and consolidate the whole wiki — the occasion is usually that a lot of new material came in, through sources or written directly into the wiki, and the structure needs tightening.

1. **Confirm** with the user before starting — this touches every article. Skip the question only if the user already confirmed in the same message.
2. **Read the whole wiki first** — all indexes and articles, manual ones included. Manual content is input for this pass just like the sources.
3. **Re-process every source file** from all register entries (below), updating articles in place.
4. **Consolidate**:
   - Tighten generated articles: remove duplication, sharpen bullets, keep every fact.
   - Integrate manual content: link manual articles from related articles and indexes, and link back from them where it adds value.
   - Restructure where it helps (merge overlapping articles, split oversized ones, adjust topics) — but collect every delete/rename/merge that affects a manual or possibly hand-edited article and ask the user before applying those. Changes limited to purely generated articles can be applied directly.
   - Rebuild `_index.md` files and `_master-index.md` from the resulting articles.
5. **Manifest** — Rewrite rows for all source files (timestamp, articles); keep the file and its header.
6. **Report** — Files processed, articles created/updated/merged/deleted, topics created/changed, statements replaced by newer sources, restructuring proposals still awaiting confirmation.

## Process a source file

1. Read the file. Apply the register instruction of the entry it came from (e.g. "architecture decisions only").
2. Choose topic(s): reuse an existing topic from `_master-index.md` when it fits; create a new topic folder only when none does.
3. If an article on the concept already exists (generated or manual), extend that one rather than creating a parallel article. For a manual article, write the new information into a new generated article and link the two, unless the user has said otherwise.
4. Write or update `<topic>/<article>.md` following the article conventions in SKILL.md (`sources:` frontmatter, bullets, `## Key Takeaways`, `[[topic/article]]` links, source evidence). Updates integrate into the existing text; they do not replace it.
5. When one source spans several topics, write an article per topic and cross-link them.
6. Link related existing articles both ways — cross-links are what makes the wiki more useful than the raw files.
7. Update `<topic>/_index.md` (article list) and `_master-index.md` (new topics, descriptions).
8. Update the README section about the wiki if one exists.
