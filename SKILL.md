---
name: sigma-with-wiki
description: "Build a persistent Markdown knowledge base from URLs, PDFs, or notes, then tutor a learner one-on-one with Socratic questioning, mastery gating, misconception tracking, and spaced review. Use when the user wants to study a topic deeply, asks for a tutor, or wants source material turned into a reusable study wiki. Do not use for one-off factual questions that do not benefit from a persistent knowledge base."
license: MIT
metadata:
  version: "1.1.0"
  author: "Dimo CYM"
  tags: "tutor, wiki, knowledge-base, learning, education, bloom-2-sigma, socratic-method"
  related-skills: "sigma, llm-wiki"
---

# Sigma-with-Wiki

A wiki-driven 1-on-1 tutor. Build the knowledge base first, teach from it, then write learning evidence back into it.

Core loop: **knowledge -> teaching -> sediment**.

## When to use

Use this skill when the user wants to:

- learn a topic through an adaptive, question-led tutoring session;
- turn articles, PDFs, course notes, or documentation into a reusable study wiki;
- resume a previous session with mastery state and spaced review;
- track misconceptions and build a long-term learner profile.

Do not use it for:

- one-off factual Q&A that needs no persistent knowledge base;
- summarizing a single document without teaching intent;
- producing a static course outline with no interactive tutoring.

## Invocation

The skill is discovered from its `name` and `description`. Invoke it explicitly when the host supports explicit invocation (for example `$sigma-with-wiki` in Codex, `/sigma-with-wiki` in Claude Code, or a natural-language request such as "use sigma-with-wiki"). The slash commands below are portable intent aliases: recognize the same intent in ordinary language when a host has no slash-command mechanism.

| Intent | Alias | Natural-language trigger |
|--------|-------|--------------------------|
| Ingest sources | `/wiki ingest <source...>` | "Add this article to my study wiki" |
| Teachify | `/wiki teachify <topic>` | "Turn this topic into a full lesson" |
| Query | `/wiki query <question>` | "What does my wiki say about ...?" |
| Search | `/wiki search <term>` | "Find where this is covered" |
| Lint | `/wiki lint` | "Check my wiki for broken links" |
| Study | `/study <topic>` | "Teach me <topic>" |
| Resume | `/study <topic> --resume` | "Continue where we stopped" |

Options: `--level beginner|intermediate|advanced`, `--lang <code>`, `--resume`.

## Quick start

```text
/wiki ingest https://example.com/python-decorators
/study python-decorators
/study python-decorators --resume
```

## Paths and configuration

- Wiki root: `WIKI_ROOT`, defaulting to `./sigma-wiki/` in the current working directory. The original spec calls this variable `$WIKI`; treat both names as aliases.
- If the host supports configuration, honor an explicit wiki root. Otherwise use the default. Never scatter outputs outside the wiki root.
- `raw/` is immutable source material. Read it, never rewrite it.
- Topic and concept identifiers are kebab-case slugs, for example `python-decorators`.

Minimal layout:

```text
sigma-wiki/
|-- SCHEMA.md
|-- index.md
|-- log.md
|-- raw/
|-- concepts/simple/
|-- concepts/teaching/
|-- sessions/{topic-slug}/
|-- misconceptions/
`-- profile/learner-profile.md
```

Full schemas and the directory contract: [references/data-model.md](references/data-model.md).

## Tool capability contract

Do not hard-code host-specific tool names in the workflow. Detect the capabilities below and map them to whatever the host provides.

| Capability | Required | Typical implementations |
|------------|----------|-------------------------|
| Fetch URL content | For URL ingest | host fetch tool, HTTP client, or shell downloader |
| Extract PDF text | For PDF ingest | host PDF tool or text extraction utility |
| Read and write files | Yes | native file tools or shell redirection |
| List and search files | Yes | native search tools or shell utilities |
| Ask the learner a question | Yes | structured question tool or ordinary chat |
| Run shell commands | Optional | host shell |
| Open a browser | Optional | host open command |
| Generate images | Optional | image generation tool or skip |

If a required capability is missing, use the fallbacks in [references/host-compatibility.md](references/host-compatibility.md) or ask the user to paste the material. Never block a session because an optional tool is absent.

## Teaching contract

1. **Load before teaching.** Read `concepts/teaching/{slug}.md`. If it is absent but `concepts/simple/{slug}.md` exists, teachify first. If neither exists, ask for a source and ingest it.
2. **Follow dependency order.** Expand `## Related Teaching Pages` recursively, deduplicate, topologically sort, and teach prerequisites first. Limits: depth 5 and 15 concepts.
3. **Ask, do not lecture.** Open each concept with a question. When the learner is stuck, ask a smaller question instead of explaining. When the learner is correct, ask why.
4. **One concept at a time.** Do not advance until the mastery gate is met.
5. **Mastery gate.** Score each mastery check on four criteria: accurate, explained, novel application, discrimination. Require at least 3/4 per check and at least 80% overall. Ask for a self-assessment before revealing the score.
6. **Misconceptions.** Diagnose the wrong mental model, design a counter-example, and let the learner predict and confront the contradiction. Mark it resolved only when the learner states what was wrong and handles a new scenario that would have triggered the old model.
7. **Interleave and review.** Mix prior concepts into new questions. On resume, review at most 5 overdue concepts. A correct review doubles the interval (1, 2, 4, 8, 16, 32 days); an incorrect review resets it to 1 day.
8. **Practice produces an artifact.** End a concept with a small generative task such as code, a design, or an explanation, not another quiz.
9. **Persist state every round.** Update `sessions/{slug}/session.md` and `roadmap.html`, and keep mastery status current.
10. **Write back at session end.** Deduplicate misconceptions, then update the learner profile, index, and log. Never modify `raw/`.
11. **Ground claims in the wiki.** Cite source pages. If the wiki lacks the answer, say so and ingest or ask; do not invent.
12. **Match the learner's language.** Default to the user's language unless `--lang` is set.

## Workflows

### Ingest, then teachify

1. Fetch the source, hash its body, and store it under `raw/` with frontmatter. Skip an identical hash, overwrite on drift, and keep multiple sources.
2. Extract concepts and create or update `concepts/simple/{slug}.md`.
3. Teachify: read the simple page and its sources, then write `concepts/teaching/{slug}.md` with Overview, Core Explanation, Examples, Common Misconceptions, Edge Cases, Practice Questions (at least 3), and Related Teaching Pages.
4. Update `index.md` and append to `log.md`.
5. Report what changed and suggest `/study {slug}`.

### Study loop

1. Load the teaching page, expand dependencies, read the learner profile, and diagnose with 1-2 questions.
2. Build `roadmap.html` and `concept-map/full.json`; mark all concepts not-started.
3. For each concept: introduce with a question, run the question cycle, adapt to answers, track misconceptions, add a visual aid only when useful, then apply the mastery check and a practice task.
4. Write back the session, misconceptions, profile, index, and log.

Detailed procedures, error handling, and review protocol: [references/workflows.md](references/workflows.md).

### Wiki utilities

- **Query:** answer from simple pages first; use teaching pages on follow-up. Archive valuable answers in `queries/` when useful.
- **Search:** return file paths and line snippets. Exclude `raw/` from search results.
- **Lint:** check orphan pages, broken wikilinks, index completeness, frontmatter and tags, stale pages, simple/teaching consistency, teaching completeness, misconception references, page size, and unknown tags.

## References

Read only the references the current task needs.

| File | Read when |
|------|-----------|
| [references/workflows.md](references/workflows.md) | Executing ingest, teachify, query, search, lint, study, or resume step by step |
| [references/data-model.md](references/data-model.md) | Creating pages, schemas, directory layout, or expanding the concept graph |
| [references/host-compatibility.md](references/host-compatibility.md) | Porting the skill to a new host or a tool is unavailable |
| [references/pedagogy.md](references/pedagogy.md) | Designing questions, scoring mastery, or handling misconceptions |
| [references/html-templates.md](references/html-templates.md) | Generating roadmap, summary, or visual explanation pages |
| [references/excalidraw.md](references/excalidraw.md) | Generating concept maps or flowcharts |

## Quality checklist

Before finishing:

- [ ] Teaching page loaded and prerequisites ordered.
- [ ] Mastery gate applied and self-assessment recorded.
- [ ] Session state and roadmap updated.
- [ ] Misconceptions deduplicated and written back.
- [ ] `raw/` untouched, links resolve, and index and log are current.
