# First-class WordPress content import

- Status: accepted
- Date: 2026-12-03
- Deciders: Devore Technologies

## Context and Problem Statement

Many of the people vibepress is for already have a WordPress site. If import
is designed after the content model, posts, pages, media, authors, and
taxonomies turn into special cases. The question is whether WordPress content
import is in scope for the core product. This record says yes, and it names
the objects in scope. It does not choose the export format. A WXR file, the
REST API, a database dump, or another interchange format is still open.

## Decision Drivers

- Moving off WordPress should keep the archive without retyping it.
- The content model has to be checked against real WordPress content.
- Import is content only. WordPress code stays out of the runtime.

## Considered Options

- First-class import of posts, pages, media, users and authors, and
  taxonomies.
- Best-effort import later, after a greenfield content model is finished.
- No importer. Owners copy content across by hand.

## Decision Outcome

Chosen option: "First-class import of posts, pages, media, users and authors,
and taxonomies", because the content model should be shaped with those
objects in mind from the start. Import copies content into the human-editable
model from [ADR 0002](0002-human-editable-sites.md). It does not execute
WordPress plugins, themes, or PHP.

### Consequences

- Good, because the content model has to hold an existing WordPress corpus,
  alongside any demo written for vibepress.
- Good, because an owner can leave WordPress and keep posts, pages, media,
  authors, and taxonomies.
- Bad, because M1 cannot adopt a model that has no way to represent those
  objects, even if the first editor is smaller than WordPress.
- Bad, because WordPress content is uneven: HTML in posts, shortcodes,
  missing files. The importer has to report what it skipped or changed.
  Shortcodes stay content to report. They are not a promise to run the
  plugins that defined them. The interchange format remains an
  [open decision](../roadmap.md#open-decisions).

## More Information

- [Vision](../vision.md)
- [Roadmap, M4](../roadmap.md#m4-wordpress-import)
- [ADR 0004: Least-privilege bot templates](0004-least-privilege-bot-templates.md)
