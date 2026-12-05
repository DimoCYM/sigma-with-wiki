# Data Model and Directory Contract

Schemas, paths, and the concept dependency algorithm used by the wiki.

## Directory layout

All outputs live under a single wiki root.

```text
sigma-wiki/
|-- SCHEMA.md                       # Wiki conventions and tag taxonomy
|-- index.md                        # Content index, grouped by page type
|-- log.md                          # Append-only operation log, rotated yearly
|
|-- raw/                            # Layer 1: immutable source material
|   |-- articles/
|   |-- papers/
|   |-- transcripts/
|   `-- assets/
|
|-- entities/                       # Layer 2: people, organizations, products, models
|   `-- {slug}.md
|
|-- concepts/                       # Layer 2: concepts and topics
|   |-- simple/                     #   Entry-level definitions produced by ingest
|   |   `-- {slug}.md
|   `-- teaching/                   #   Full lessons produced by teachify
|       `-- {slug}.md
|
|-- comparisons/                    # Layer 2: comparative analysis
|   `-- {slug}.md
|
|-- queries/                        # Layer 2: archived valuable answers
|   `-- {slug}.md
|
|-- sessions/                       # Learning sessions
|   `-- {topic-slug}/
|       |-- session.md              #   Diagnosis, concepts, mastery timeline
|       |-- roadmap.html            #   Visual roadmap, updated every round
|       |-- concept-map/
|       |   `-- full.json           #   Excalidraw scene
|       |-- visuals/
|       |   `-- {concept-slug}.html
|       `-- summary.html            #   Milestone or session summary
|
|-- misconceptions/                 # Cross-topic misconception library
|   `-- {misconception-slug}.md
|
`-- profile/
    `-- learner-profile.md          # Long-term learner profile
```

## Path variables

| Variable | Default | Meaning |
|----------|---------|---------|
| `WIKI_ROOT` | `./sigma-wiki/` | Wiki root, relative to the current working directory |
| `WIKI` | Alias of `WIKI_ROOT` | Name used by the original spec |
| `TOPIC_SLUG` | - | Kebab-case topic, for example `python-decorators` |
| `MISCONCEPTION_SLUG` | - | Kebab-case misconception, for example `closure-value-copy` |

## Naming rules

- Slugs use lowercase letters, digits, and hyphens.
- A slug must not start or end with a hyphen and must not contain consecutive hyphens.
- Derive slugs from the canonical English term when possible; put localized names in the title and aliases.
- File names match slugs. Do not use spaces or platform-specific characters.
- One concept per page. Split pages over roughly 200 lines.

## Simple knowledge page

Path: `concepts/simple/{slug}.md`

An entry-level definition and key facts. It is the default output of ingest and the input to teachify.

```yaml
---
title: "Python Decorators"
type: concept
knowledge_level: simple
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [python, metaprogramming, decorators]
sources: [raw/articles/python-decorators-guide.md]
aliases: [decorators, python-decorator]
---
```

Body: a definition, a short overview, and key facts. No required headings. Keep it concise; this is not a lesson.

## Teaching knowledge page

Path: `concepts/teaching/{slug}.md`

The complete lesson used by `/study`. It must be grounded in the simple page and its sources.

```yaml
---
title: "Python Decorators"
type: concept
knowledge_level: teaching
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [python, metaprogramming, decorators]
sources: [raw/articles/python-decorators-guide.md]
simple_source: concepts/simple/python-decorators.md
aliases: [decorators, python-decorator]
---
```

Required body sections:

```markdown
## Overview
Brief recap suitable for spaced review.

## Core Explanation
Multiple angles, from intuition to rigor.

## Examples
Typical examples with the key point called out.

## Common Misconceptions
The wrong model, why it is attractive, and the correct model.

## Edge Cases & Gotchas
Cases that break a naive model.

## Practice Questions
At least 3 questions spanning recall, application, and transfer.

## Related Teaching Pages
[[closures]] [[higher-order-functions]]
```

Rules:

- `Related Teaching Pages` is the authoritative source for dependency expansion. Link only to prerequisite concepts.
- `Practice Questions` is source material for Socratic questioning, not a worksheet to dump on the learner.
- `simple_source` must point to an existing simple page.
- If a section cannot be filled from the sources, say so or ask for more material; do not invent facts.

## Misconception page

Path: `misconceptions/{slug}.md`

Created during a study session and shared across topics.

```yaml
---
title: "Misconception: Closures copy variable values"
type: misconception
created: YYYY-MM-DD
updated: YYYY-MM-DD
related_concepts: [concepts/teaching/closures]
related_sessions: [sessions/python-decorators/session]
tags: [python, closures, variable-capture]
status: active
---
```

Status: `active` or `resolved`.

Body:

```markdown
## The Misconception
What the learner believed.

## Root Cause
Why the wrong model is plausible.

## Counter-Example Used
The scenario that produced a contradiction.

## Status
- Discovered in: [[sessions/python-decorators/session]]
- Resolution date: YYYY-MM-DD or pending
- Still active in: [session links]
```

Resolution requires both conditions from `pedagogy.md`: the learner states what was wrong and handles a new triggering scenario.

## Session record

Path: `sessions/{topic-slug}/session.md`

```yaml
---
title: "Session: Python Decorators"
type: session
created: YYYY-MM-DD
updated: YYYY-MM-DD
topic: concepts/teaching/python-decorators
status: in-progress
---
```

Status: `in-progress`, `completed`, or `interrupted`.

Body should include:

```markdown
## Diagnosis
## Concept Status
| Concept | Status | Score | Last Review | Interval |

## Misconceptions
| Misconception | Status | Evidence |

## Session Log
- YYYY-MM-DD: ...
```

Status values: `not-started`, `in-progress`, `mastered`. Record the rubric score and the next review date for every mastered concept.

## Learner profile

Path: `profile/learner-profile.md`

Updated only at the end of a study session, never by teachify.

```markdown
# Learner Profile
Updated: YYYY-MM-DD

## Learning Style
- Preferred explanation mode: concrete / abstract / visual / ...
- Pace: fast / moderate / needs-time
- Responds best to: predict / debug / teach-back / ...

## Misconception Patterns
- [recurring pattern] (seen in: {topic1}, {topic2})

## Mastered Topics
| Topic | Concepts | Date | Gaps |

## Metacognition
- Self-assessment accuracy: over-confident / well-calibrated / under-confident
- Fluency illusion frequency: rare / occasional / frequent
```

Only record a misconception pattern after it appears at least twice.

## Raw source

Path: `raw/{articles|papers|transcripts}/{slug}.md`

Immutable source material. The body is the fetched or extracted content.

```yaml
---
source_url: https://example.com/article
ingested: YYYY-MM-DD
sha256: <hex digest of the body>
---
```

Do not edit old raw files. The only overwrite allowed is the hash-drift case documented in `workflows.md`.

## Excalidraw concept map

Path: `sessions/{topic-slug}/concept-map/full.json`

Store the generated scene as JSON. The authoring format and palette are in `excalidraw.md`. Keep one full map per session and regenerate it when the concept list changes.

## Concept dependency expansion

Used by `/study` to decide the learning order.

### Algorithm

```text
Input:  root_topic_slug
Output: ordered_concepts_list

1. Read concepts/teaching/{root_topic_slug}.md.
2. Parse ## Related Teaching Pages and collect every [[wikilink]].
3. For each link:
   a. If concepts/teaching/{slug}.md exists:
      recurse into its Related Teaching Pages.
   b. Else if concepts/simple/{slug}.md exists:
      mark it as a simple-only reference point and include it.
   c. Else:
      ignore it; lint will report the broken link.
4. Deduplicate with a seen_set to prevent cycles.
5. Topologically sort:
   a. Start with concepts that have no unresolved prerequisites.
   b. Add dependents after their prerequisites.
   c. On a cycle, keep the first concept encountered and record the cycle.
6. Return ordered_concepts_list.
```

### Limits

| Parameter | Value | Behavior |
|-----------|-------|----------|
| Maximum depth | 5 | Stop and mark the expansion incomplete |
| Maximum concepts | 15 | Keep the 15 most relevant, direct dependencies first |
| No dependency section | - | The session contains only the entry concept |
| Cycle | - | Keep the first encountered concept and note the cycle |

### Example

```text
Entry: python-decorators

Dependencies:
  python-decorators
    |-- closures
    |   `-- higher-order-functions
    |       `-- functions-as-first-class-objects
    `-- higher-order-functions (already expanded)

Topological order:
  1. functions-as-first-class-objects
  2. higher-order-functions
  3. closures
  4. python-decorators
```
