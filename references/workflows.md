# Detailed Workflows

Procedures for every intent in `SKILL.md`. Read only the section needed for the current task.

## Shared conventions

- `WIKI_ROOT` (alias `$WIKI`) defaults to `./sigma-wiki/`.
- `{slug}` means a kebab-case identifier such as `python-decorators`.
- All paths below are relative to the wiki root.
- `raw/` is immutable. Never rewrite an existing source file except for the explicit drift case in ingest.
- Append to `log.md`; do not rewrite history.
- Match the learner's language unless `--lang` is set.

## `/wiki ingest`

Ingest one or more sources and produce teaching-ready knowledge.

### Steps

1. **Acquire the source.**
   - URL: fetch the page as Markdown with the host's fetch capability.
   - Local file: read it directly. For PDFs, extract text before writing.
   - Multiple sources: process each source independently, then teachify each topic once and report a combined summary.
2. **Fingerprint the content.**
   - Compute SHA-256 over the source body, excluding frontmatter.
   - If a source with the same `source_url` exists:
     - Same hash: skip silently and note it in the summary.
     - Different hash: overwrite the raw file and record a content-drift event in `log.md`.
   - If the URL is new, create a new raw file.
3. **Write the raw source.**
   - Path: `raw/articles/{slug}.md`, `raw/papers/{slug}.md`, or `raw/transcripts/{slug}.md`.
   - Frontmatter:

     ```yaml
     ---
     source_url: https://example.com/article
     ingested: YYYY-MM-DD
     sha256: <hex digest of the body>
     ---
     ```

   - Keep the original body below the frontmatter. Do not normalize away meaning.
4. **Create or update the simple knowledge page.**
   - Extract the core concept and its aliases.
   - If `concepts/simple/{slug}.md` exists, merge new facts and bump `updated`.
   - Otherwise create it with the schema in [data-model.md](data-model.md).
   - A simple page is an entry-level definition plus key facts, not a full lesson.
5. **Teachify the topic.** Run the teachify procedure below. Ingest is not complete until teachify succeeds or is explicitly deferred.
6. **Update navigation.**
   - Add or refresh entries in `index.md`.
   - Append one line per source and one line per teachify result to `log.md`.
7. **Report.**
   - List sources ingested, skipped, or failed.
   - List pages created or updated.
   - End with: `Teachified {topic}. Start learning with /study {slug}.`

### Multi-source behavior

- Ingest all sources first.
- Deduplicate topics by slug.
- Teachify each topic once, using all of its sources.
- If one source fails, continue with the rest and report the failure at the end.

### Error handling

| Failure | Action |
|---------|--------|
| URL unreachable | Record the failure, continue, and report it |
| File unreadable or empty | Record the failure and continue |
| Same hash | Skip silently |
| Hash drift | Overwrite raw, log the drift, refresh simple and teaching pages |
| Insufficient material for teachify | Keep the simple page, log the reason, and tell the user what is missing |
| No fetch capability | Ask the user to paste the content or save it locally |

## `/wiki teachify`

Turn a simple page into a complete teaching page.

### Preconditions

1. `concepts/simple/{slug}.md` must exist. If not, ask the user to ingest a source first.
2. If `concepts/teaching/{slug}.md` already exists, ask whether to overwrite. Do not silently replace a page that may contain learner-specific additions.
3. Read the simple page and every source listed in its `sources:` field. If the material cannot support the required sections, stop and ask for more sources.

### Required output

Write `concepts/teaching/{slug}.md` with this body structure:

```markdown
## Overview
## Core Explanation
## Examples
## Common Misconceptions
## Edge Cases & Gotchas
## Practice Questions
## Related Teaching Pages
```

Requirements:

- `Practice Questions` contains at least 3 questions, spanning recall, application, and transfer.
- `Related Teaching Pages` contains wikilinks to prerequisite concepts. This section is the authoritative input for dependency expansion.
- Frontmatter follows the teaching schema in [data-model.md](data-model.md) and includes `simple_source`.
- `Common Misconceptions` names the wrong model and the correct model, not just a warning.
- `Edge Cases & Gotchas` includes at least one case that would break a naive mental model.

### After writing

1. Update `index.md`.
2. Append the teachify result to `log.md`.
3. Report: `Teachified {topic}.`

## `/wiki query`

Answer a question from the wiki without starting a tutoring session.

1. Extract keywords and aliases from the question.
2. Search `concepts/simple/` first.
3. Synthesize a concise answer from the matching simple pages.
4. If the user asks for depth, search `concepts/teaching/` and use the fuller explanation, examples, and misconceptions.
5. Cite the wiki pages used.
6. If the wiki does not contain the answer, say so. Offer to ingest a source rather than inventing content.
7. Optionally archive a valuable synthesis in `queries/{slug}.md`.
8. Append the query result to `log.md`.

End with: `For a guided lesson, use /study {slug}.`

## `/wiki search`

Locate material without synthesizing an answer.

- Search `entities/`, `concepts/simple/`, `concepts/teaching/`, `comparisons/`, `queries/`, and `misconceptions/`.
- Exclude `raw/`.
- Return each result as:

  ```text
  {relative path}:{line}
  {matching line snippet}
  ```

- Rank exact title matches first, then heading matches, then body matches.
- Do not pad results with unrelated pages. If nothing matches, say so and suggest alternative terms.

## `/wiki lint`

Run a health check and report findings by severity.

| Check | What to do |
|-------|------------|
| Orphan pages | List pages with no inbound wikilinks |
| Broken wikilinks | List links whose target page does not exist |
| Index completeness | List pages missing from `index.md` |
| Frontmatter validation | Check required fields and tag taxonomy |
| Stale content | Flag `updated` older than 90 days |
| Contradictions | Flag conflicting claims across pages |
| Simple/teaching consistency | Flag simple pages with no teaching page and suggest teachify |
| Teaching completeness | Flag teaching pages with fewer than 3 practice questions or missing required sections |
| Misconception consistency | Validate `related_sessions` references |
| Orphan teaching pages | Validate links in `Related Teaching Pages` |
| Page size | Suggest splitting pages over 200 lines |
| Tag audit | List tags outside `SCHEMA.md` taxonomy |

Report counts first, then a prioritized list. Do not rewrite pages during lint unless the user asks for repairs.

## `/study`

Start a tutoring session from the wiki.

### Step 0: load the knowledge

```text
Does concepts/teaching/{slug}.md exist?
|-- Yes -> read it
`-- No
    |-- Does concepts/simple/{slug}.md exist?
    |   |-- Yes -> teachify, then read the teaching page
    |   `-- No -> ask the user to /wiki ingest a source
```

Also read `index.md` for topic relationships and `profile/learner-profile.md` if it exists.

### Step 1a: expand dependencies

Use the algorithm in [data-model.md](data-model.md#concept-dependency-expansion). The result is an ordered concept list with teaching pages first and simple-only references marked.

### Step 1b: diagnose

- Read the learner profile for prior mastery, recurring misconceptions, and preferred explanation mode.
- Ask 1-2 diagnostic questions. Prefer a prediction or explain-back question over a vocabulary quiz.
- Place the learner in the concept graph: not-started, partially known, or ready to advance.
- Record the initial state in `sessions/{slug}/session.md`.

### Step 2: build the roadmap

1. Create the ordered concept list from Step 1a.
2. Mark every concept `not-started`; mark the entry concept `in-progress`.
3. Generate `sessions/{slug}/roadmap.html` from [html-templates.md](html-templates.md).
4. Generate `sessions/{slug}/concept-map/full.json` from [excalidraw.md](excalidraw.md).
5. Open the roadmap in a browser only if a browser capability exists; otherwise give the user the path.

### Step 3: tutor loop

For each concept:

| Sub-step | Action |
|----------|--------|
| 3a. Introduce | Open with a question, not a lecture |
| 3b. Question cycle | Use structured, open, and interleaved questions; source material from `Practice Questions`, supplement if needed |
| 3c. Respond | Correct -> deepen; partial -> probe; wrong -> diagnose the model; frustrated -> switch to a visual or analogy |
| 3d. Misconceptions | Identify the wrong model, construct a counter-example, let the learner resolve the contradiction |
| 3e. Visual aid | Use one only when it materially helps; choose the format from [pedagogy.md](pedagogy.md#visual-aid-selection) |
| 3f. Sync progress | Update `session.md` and `roadmap.html` after every round |
| 3g. Mastery check | Apply the four-criterion rubric; ask for self-assessment first |
| 3h. Practice | Assign a small generative artifact, then give specific feedback |

If the learner fails the gate, diagnose whether the cause is a gap, a misconception, or a fluency illusion. Adjust the next question accordingly. Do not simply repeat the same explanation.

### Step 4: write back

At the end of the session, or when the user pauses:

1. **Session record.** Finalize `sessions/{slug}/session.md` with concept statuses, scores, misconceptions, and the session log.
2. **Misconceptions.**
   - For each entry in `## Misconceptions`, search existing pages for a semantic match.
   - Match: add the session reference and bump `updated`.
   - No match: create `misconceptions/{slug}.md` using [data-model.md](data-model.md).
3. **Learner profile.**
   - Update learning style, recurring misconception patterns (2+ occurrences only), mastered topics, and metacognition.
   - Do not rewrite the whole profile from one session.
4. **Navigation.** Update `index.md` and append to `log.md`.

## `/study --resume`

1. Read `sessions/{slug}/session.md` and `profile/learner-profile.md`.
2. Build the overdue review queue from mastered concepts where `days_since_review >= review_interval`.
3. Sort by most overdue. Review at most 5 concepts.
4. For each review:
   - Ask one brief application-level question.
   - Correct: double the interval, capped at 32 days.
   - Incorrect: reset to 1 day and mark `in-progress`.
5. Update `session.md` before continuing.
6. Find the first `in-progress` or `not-started` concept and resume Step 3.
7. Run Step 4 at the end.

### Interval schedule

| Event | Next interval |
|-------|---------------|
| First mastered | 1 day |
| Review correct | Double: 1, 2, 4, 8, 16, 32 days |
| Review incorrect | Reset to 1 day |
| Maximum | 32 days |

## Common questions

**Can I study a topic with no teaching page?**

Yes. `/study` teachifies the simple page first. If there is no simple page either, ingest a source.

**What happens when I study the same topic twice?**

`--resume` runs spaced review and continues from the first unfinished concept. A fresh session still reads the learner profile and misconceptions to accelerate diagnosis.

**Can I learn immediately after ingesting one URL?**

Yes. Ingest ends with teachify, so the next step is `/study {slug}`.

**How do I see progress?**

Open `sessions/{slug}/roadmap.html`, or run `/study {slug}` again to inspect the current state.
