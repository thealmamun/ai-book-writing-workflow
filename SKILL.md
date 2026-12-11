---
name: ai-book-writing-workflow
description: "A practical AI book writer workflow for planning, drafting, revising, and exporting long-form ebooks."
---

Made by the team behind [eBookable.ai](https://ebookable.ai)

# AI Book Writing Skill

A repeatable workflow for turning a rough idea into a structured, readable ebook with an AI writing assistant. Use the steps in order, save each output, and review every chapter before moving forward.

## 1. Define the book contract

Before asking for prose, write a short contract for the book. This keeps later prompts consistent.

```text
Title or working title:
Audience:
Reader problem or desired outcome:
Book type: nonfiction, fiction, guide, memoir, or workbook
Target length:
Tone and reading level:
Point of view:
Topics to include:
Topics to avoid:
Evidence or source requirements:
Final format: EPUB, PDF, print, or other
```

A useful contract is specific enough to guide decisions but short enough to paste into every major prompt. For nonfiction, describe the change the reader should experience by the final page. For fiction, describe the central conflict, genre expectations, setting, and character motivations.

## 2. Build the outline before drafting

Ask for a hierarchical outline with parts, chapters, and sections. Each chapter should have one job. Request the following fields:

- Chapter promise
- Main questions answered
- Key examples or scenes
- Terms that need explanation
- Evidence or citations needed
- Transition from the previous chapter
- Takeaway or ending beat

Then inspect the sequence yourself. Remove chapters that repeat the same promise. Move background material before advanced material. Check that every chapter serves the audience and the book contract.

Prompt template:

```text
Using the book contract below, create a chapter outline.
Give every chapter a specific reader outcome, three to five sections,
one practical example, and one transition sentence. Mark claims that
need a source. Do not draft full prose yet.

BOOK CONTRACT:
[paste contract]
```

## 3. Create a chapter brief

Do not generate the entire book from one request. Create a brief for each chapter using the approved outline. Include the chapter goal, audience knowledge, required facts, examples, tone, target word count, and a list of continuity details.

For fiction, add character goals, emotional change, location, timeline, objects, unresolved questions, and constraints. Keep a story bible in a separate file so names, relationships, and rules remain consistent.

## 4. Draft in controlled passes

Use separate passes for structure, substance, and style.

**Pass one: structure**

Ask for a plain draft that follows the brief. Require headings and placeholders such as `[SOURCE NEEDED]` rather than invented facts. For fiction, ask the model to flag contradictions with the story bible.

**Pass two: substance**

Review missing explanations, weak examples, unsupported claims, and repeated ideas. Ask targeted questions instead of requesting a completely new chapter.

**Pass three: style**

Set rules for sentence length, terminology, paragraph size, dialogue, formatting, and prohibited habits. Request a line edit that preserves facts, meaning, and chapter structure.

A focused revision prompt:

```text
Revise the chapter using the rules below. Preserve all verified facts,
headings, examples, and intended meaning. Do not add statistics,
quotes, citations, or events that are not in the source material.
Return the revised text followed by a short change log.

STYLE RULES:
[paste rules]
CHAPTER:
[paste chapter]
```

## 5. Check citations and claims

Treat generated references as leads, not proof. For every factual claim, record the claim, source, page or section, access date, and whether the wording accurately reflects the source. Remove citations that cannot be verified. Keep a source table alongside the manuscript.

```text
Claim | Source | Location | Verified | Notes
```

Never ask an AI system to fill a citation gap by guessing. Use a clear placeholder and resolve it during research.

## 6. Run a continuity review

After several chapters, perform a whole-book review. Check terminology, dates, names, chapter promises, repeated explanations, internal references, and unresolved threads. Ask for a report grouped into critical, important, and optional issues. Fix critical issues first, then update the story bible or book contract.

## 7. Prepare the publishing package

Before export, complete these checks:

- Title, subtitle, author name, and copyright page are consistent
- Table of contents uses the correct heading levels
- Front matter and back matter are in the intended order
- Links work and have descriptive labels
- Images have suitable resolution and alternative text where relevant
- Quotes, permissions, and citations are documented
- Chapter openings and page breaks look correct
- EPUB validation reports no structural errors
- A human has read the final exported file on more than one screen size

Keep the source manuscript, cover files, research notes, and exported versions in separate folders. Use version numbers or dates so an older file cannot be mistaken for the final edition.

## 8. A simple project structure

```text
book-project/
├── 00-contract.md
├── 01-outline.md
├── 02-story-bible-or-source-table.md
├── chapters/
├── reviews/
├── front-and-back-matter/
├── cover/
└── exports/
```

The goal is not to automate every decision. The goal is to give each decision a clear place, preserve context between sessions, and make review easier before publication.
