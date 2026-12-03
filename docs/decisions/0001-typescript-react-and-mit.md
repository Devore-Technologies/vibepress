# TypeScript, React, and the MIT license

- Status: accepted
- Date: 2026-12-03
- Deciders: Devore Technologies

## Context and Problem Statement

vibepress needs a language, a UI library, and a license before any
application code. The product is an open-source CMS that a person and an AI
both edit. This record decides that stack and the license. It does not choose
a React framework, a storage backend, an AI provider, or a host. The
framework, storage, and host are decided in
[ADR 0006](0006-full-stack.md). The AI provider stays on the
[roadmap](../roadmap.md#open-decisions).

## Decision Drivers

- Source that people and current AI coding tools can edit in the open.
- A permissive license for use, modification, and redistribution.
- No requirement to execute WordPress PHP plugins or themes.

## Considered Options

- TypeScript and React, under the MIT license.
- TypeScript and React, under the Apache-2.0 license.
- PHP with a GPL-compatible license, staying close to WordPress.

## Decision Outcome

Chosen option: "TypeScript and React, under the MIT license", because
TypeScript is a practical default for the AI-assisted editing this project
depends on, React is a widely understood UI model for the editor and for
sites, and the MIT license is a short permissive grant.

Copyright 2026 Devore Technologies. The license text is in
[LICENSE](../../LICENSE) at the repository root.

Apache-2.0 is also permissive. It adds an explicit patent grant and a longer
notice requirement. That extra machinery is not a goal of this project, so
MIT is the better fit. PHP with a GPL-compatible license would favor running
WordPress code. Running that code is a [non-goal](../vision.md#non-goals).

### Consequences

- Good, because contributors share one typed language for the CMS and for
  generated UI.
- Good, because the license allows the project to be used and shipped,
  including in commercial products, with the copyright and permission notice
  preserved.
- Bad, because WordPress plugins and themes will not run on this stack.
  Content import is a separate decision
  ([ADR 0005](0005-wordpress-content-import.md)).
- Bad, because choosing React does not, by itself, choose how a site is
  rendered. That choice is [ADR 0006](0006-full-stack.md).

## More Information

- [Vision](../vision.md)
- [Roadmap](../roadmap.md)
- [ADR 0002: Human-editable sites](0002-human-editable-sites.md)
- [ADR 0006: Full stack](0006-full-stack.md)
