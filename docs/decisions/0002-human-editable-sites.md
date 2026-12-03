# Human-editable sites

- Status: accepted
- Date: 2026-12-03
- Deciders: Devore Technologies

## Context and Problem Statement

AI site builders can emit a project only the builder can safely change. If
the assistant is unavailable, wrong, or replaced, the owner still has to be
able to edit the site. The question is what representation the AI is allowed
to write. This record does not choose the file format. That is an open
decision for milestone M1.

## Decision Drivers

- The owner can keep the site without the AI.
- A person can review an AI edit as a change to readable source.
- Hand edits and AI edits share one representation, so they do not diverge.

## Considered Options

- Human-editable source and content as the only representation the AI writes.
- An opaque project format, with a readable export on the side.
- The chat transcript as the source of truth, and the site as a derived view.

## Decision Outcome

Chosen option: "Human-editable source and content as the only representation
the AI writes", because the owner has to be able to read and change the site
by hand. The AI reads and writes that same material. There is no private
canonical format behind it. A hand edit and an AI edit are the same kind of
change.

### Consequences

- Good, because the owner can leave the AI path and keep a working site.
- Good, because review can be a diff of files a person can read.
- Bad, because generation is limited to forms people can stand to edit.
  Opaque builder blobs are out.
- Bad, because the concrete syntax is not chosen here. M1 has to pick a first
  format and record it in a new ADR. See the
  [roadmap](../roadmap.md#open-decisions).

## More Information

- [Vision](../vision.md)
- [ADR 0001: TypeScript, React, and the MIT license](0001-typescript-react-and-mit.md)
- [ADR 0003: Versioned AI changes](0003-versioned-ai-changes.md)
