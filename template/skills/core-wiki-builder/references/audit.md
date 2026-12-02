# audit (read-only)

Review the wiki and report findings. Make no changes until the user picks findings to act on — an audit the user did not ask to apply should leave the working tree untouched.

## Steps

1. **Load the index** — Read `_master-index.md` and every `<topic>/_index.md`; build a map of topics → articles.
2. **Read all articles** — Note content, wikilinks, source citations and the concepts they mention.
3. **Check sources vs. manifest** — Read `_sources.md` and the manifest; expand the register entries to files.
4. **Collect findings** per category:

   **a. Contradictions**
   - Same concept defined differently across articles
   - Conflicting facts, versions, recommendations
   - Article content contradicted by its (newer) source

   **b. Missing cross-links**
   - An article mentions a concept that has its own article but does not link it
   - Two clearly related articles with no link in either direction
   - Articles missing from their topic `_index.md`

   **c. Coverage gaps**
   - Wikilinks to non-existent articles (ghost links)
   - Topics in `_master-index.md` with empty or missing folders
   - Concepts mentioned repeatedly but without their own article
   - `_index.md` entries for articles that do not exist

   **d. Sources and manifest**
   - Register entries that match no files
   - Manifest rows for files that no longer exist (stale)
   - Duplicate manifest rows
   - Files that are new or changed since the last compile → "run compile" (a compile issue, not an audit failure)
   - Generated articles whose only sources were removed from the register (orphans)
   - Manual articles (no `sources:` frontmatter) that are missing from every index or have no links in or out

   **e. Convention violations** (low priority)
   - Filenames not lowercase-with-hyphens
   - Missing `## Key Takeaways`
   - Wikilink syntax used for a phrase without target
   - Facts without source evidence

5. **Report** — Group by category, bullets not prose. For each finding: what is wrong (file, line where possible), suggested fix, severity: 🔴 contradiction / broken link, 🟡 missing link / gap / stale, 🟢 convention nit. State explicitly when a category is clean.
6. **Ask** — End with: "Want me to fix any of these? Tell me which findings to act on."
