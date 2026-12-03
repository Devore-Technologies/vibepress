# Versioned AI changes

- Status: accepted
- Date: 2026-12-03
- Deciders: Devore Technologies

## Context and Problem Statement

An AI edit can be large and wrong. A chat transcript is a weak history. It is
easy to lose, and the site itself can disagree with it. The question is
whether every AI change is durable and reversible. This record requires
versioning and rollback. It leaves the history store open. Git history,
snapshots, and other mechanisms are all still possible.
[ADR 0006](0006-full-stack.md) later selects snapshots in D1 and R2.

## Decision Drivers

- A bad generation is recoverable.
- Reviewers can see what a specific AI change did.
- The version that gets restored is the site content.

## Considered Options

- Version every AI change, and support rollback to an earlier version.
- Keep only the latest files, and leave backups to the operator.
- Treat the conversation as the history of the site.

## Decision Outcome

Chosen option: "Version every AI change, and support rollback to an earlier
version", because the AI path is the one most likely to apply a broad edit
before a person has reviewed it. A version identifies the site before and
after the change. Rollback restores a previous version.

Human edits should enter the same history once the product has them, so the
log does not stay AI-only. The requirement this record imposes is the AI
path.

### Consequences

- Good, because a failed generation can be undone.
- Good, because review can point at one change.
- Bad, because the project has to store history along with the latest files.
  The store is snapshots in D1 and R2
  ([ADR 0006](0006-full-stack.md)). What each snapshot contains is still an
  [open decision](../roadmap.md#open-decisions).
- Bad, because rollback has to define what happens to media and other blobs
  that changed in that version. M2 has to specify that with the mechanism.

## More Information

- [Vision](../vision.md)
- [Roadmap, M2](../roadmap.md#m2-ai-build-and-edit-loop)
- [ADR 0002: Human-editable sites](0002-human-editable-sites.md)
- [ADR 0006: Full stack](0006-full-stack.md)
