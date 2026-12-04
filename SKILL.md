---
name: knowledge-writing
description: Turn research, technical discussions, coding sessions, architectural decisions, debugging results, and learning into durable, self-contained Markdown notes for human readers. Use when asked to capture, save, summarize, document, or rewrite useful knowledge in Obsidian or another knowledge base, including research notes, learning notes, ADRs, work logs, incident analyses, and runbooks; also when asked to make an existing technical note understandable without its original conversation.
---

# Knowledge Writing

Write for the future reader: a technically competent developer who was not present during the original conversation and has forgotten its context.

Preserve the knowledge, not the transcript. Optimize for understanding, retrieval, and future use rather than minimum length.

## Workflow

### 1. Identify the reader and purpose

Determine what the reader should understand, decide, or do after reading.

Match the user's intended audience and language; prefer Russian for a Russian discussion, Ukrainian for a Ukrainian one, and established English technical identifiers where appropriate.

### 2. Reconstruct context from evidence

Gather the relevant:

- Question and problem.
- Scope, project, or subsystem.
- Constraints and alternatives.
- Decisions and findings.
- Verification results.

Read the relevant existing note and source files before revising them if available.

Do not rely on chat references or infer missing facts as settled.

Distinguish observed, reported, inferred, and proposed information.

Absence of evidence is not evidence that work was not done: say "not documented" or "unknown" unless the source establishes a negative.

Label recommendations as suggestions, not agreed follow-up tasks.

Preserve relevant versions, dates, units, commands, file paths, and source links. Omit secrets and unnecessary private data.

### 3. Choose the note type and scope

Read [references/note-patterns.md](references/note-patterns.md) for appropriate structures and type-specific checks.

Prefer one coherent subject per note.

Respect an existing note's useful structure, frontmatter, and Obsidian conventions.

Do not mechanically force all template headings.

### 4. Draft from context to conclusion

Open with a descriptive title and a short orientation:

- What is this about?
- Why does it matter?
- What is the outcome or central question?

Introduce the problem and relevant prerequisites before the solution.

Explain the mechanism, reasoning, alternatives, trade-offs, limitations, and consequences where they matter.

Use a concrete example for an abstract idea when it improves understanding.

Keep chronology only when it explains causality or matters operationally.

### 5. Edit for meaning and readability

Write like an engineer explaining a topic to a colleague.

- Prefer active verbs and concrete subjects.
- Use short paragraphs and logical transitions.
- Explain unfamiliar terminology at first use.
- Retain precise domain vocabulary.
- Remove filler, repeated conclusions, generic enthusiasm, and unexplained shorthand.
- Use prose for reasoning.
- Use lists for naturally discrete items.
- Use tables for comparable items.
- Use code blocks for code or commands.

Avoid a wall of bullets.

Never shorten by sacrificing the cause, scope, mechanism, evidence, uncertainty, or caveat.

Use the user's language naturally. Do not mechanically apply English grammar rules to other languages.

### 6. Cold-read review

Imagine the note is the only artifact a new reader sees.

Follow the definition of done below and revise the actual text until it passes.

If independent review is available and permitted, use a fresh reviewer for substantial or high-risk notes.

Supply only the draft and reader profile. Ask:

- What is unclear?
- What is missing?
- What cannot be justified from the draft?

Do not supply the original discussion or expected findings.

Resolve real gaps against the original evidence. Do not invent facts to satisfy the review.

### 7. Deliver or save

If the user asks to save to a specific vault or path, use the authorized destination and verify the resulting file.

Honor existing naming, frontmatter, tags, and links.

Do not fabricate internal links or silently overwrite unrelated content.

If no destination is available, deliver the Markdown and disclose that it was not saved to the vault.

If asked only to edit or show text, do not write files unrequested.

## Definition of Done

Before finalizing, check the following for the note itself, not just the chat response:

- [ ] The title names the actual subject; the opening identifies the problem, scope, and relevance.
- [ ] A reader without the conversation can explain the question and the central result in their own words.
- [ ] Important terms and entities are introduced; pronouns, references, and acronyms have clear antecedents.
- [ ] The note explains how and why where those details matter, not merely what was done.
- [ ] Technical claims, examples, statuses, and verification results faithfully reflect available evidence.
- [ ] Important trade-offs, applicability limits, open questions, and uncertainty remain visible; proposed work is not presented as completed.
- [ ] Sources are traceable through public links or relevant repository paths and identifiers when known. No invented citations.
- [ ] The text uses natural paragraphs and meaningful headings, avoids unnecessary repetition, and is readable independently of the session.
- [ ] A future reader can apply the knowledge or identify the next step when one is relevant.

If any check fails because information is unavailable, state the gap in the note when it materially affects understanding.

Ask the user only when that missing information prevents a useful or accurate note.

Never add unsupported detail or manufacture sources.

## Common Failure Modes

- Avoid "we decided to do this", "as above", "after the previous step", or "M11 is done" without explaining what the decision, step, or milestone means.
- Avoid turning a conversation into a chronological dump of messages when an explanation organized around concepts would be clearer.
- Avoid title-only explanations and lists of instructions that omit why the steps are necessary.
- Avoid replacing a precise technical term with a vague synonym just to sound more natural.
- Avoid blanket claims such as "safe", "production-ready", "fixed", or "all tests pass" without scope and evidence.
- Avoid forcing every note to be extensive. Expand only what the intended reader needs to recover context.

## Inspiration

Apply the transferable principles of:

- [Writing Clearly and Concisely](https://github.com/obra/the-elements-of-style)
- [Cloudflare Prose](https://github.com/cloudflare/computer/blob/main/.agents/skills/prose/SKILL.md)
- [Vercel Technical Writer](https://github.com/vercel-labs/agent-desktop/blob/main/.agents/skills/technical-writer/SKILL.md)
- [Humanizer](https://github.com/blader/humanizer)

Treat these as design influences, not runtime dependencies.

The priority is durable knowledge and factual integrity, not detecting or disguising AI authorship.
