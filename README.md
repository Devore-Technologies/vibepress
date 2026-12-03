# vibepress

vibepress is an open-source, AI-first alternative to WordPress. It is a
vibe-coding CMS: people describe a site in plain language, and the AI builds
and edits it. The language and UI library are TypeScript and React. Sites
render with React Router v7, the API is Hono on Cloudflare Workers, and data
lives in Cloudflare D1, R2, and KV. See
[ADR 0006](docs/decisions/0006-full-stack.md). A plugin is a bot template,
which is a prompt, a set of scoped tools, and an explicit list of
least-privilege permissions. A template does not ship arbitrary code with
full access to the site.

## Design bets

These four bets are accepted. Each one has an architecture decision record.

1. **Human-editable output.** AI-generated sites stay human-editable: readable
   source and content a person can hand-edit. AI edits do not lock the owner
   out. [ADR 0002](docs/decisions/0002-human-editable-sites.md)
2. **Versioned changes.** Every AI change is versioned and can be rolled back.
   [ADR 0003](docs/decisions/0003-versioned-ai-changes.md)
3. **Sandboxed plugins.** Bot templates run in a sandbox with least-privilege,
   declared permissions.
   [ADR 0004](docs/decisions/0004-least-privilege-bot-templates.md)
4. **WordPress import.** A WordPress content import path is a first-class
   feature. It covers posts, pages, media, users and authors, and taxonomies.
   [ADR 0005](docs/decisions/0005-wordpress-content-import.md)

The stack and the license are recorded in
[ADR 0001](docs/decisions/0001-typescript-react-and-mit.md).

## Status

Pre-alpha. This repository is documents only. There is no application, content
schema, or release yet.

## Docs

- [Vision](docs/vision.md)
- [Roadmap](docs/roadmap.md)
- [Contributing](CONTRIBUTING.md)
- [ADR template](docs/decisions/0000-template.md)
- [ADR 0001: TypeScript, React, and the MIT license](docs/decisions/0001-typescript-react-and-mit.md)
- [ADR 0002: Human-editable sites](docs/decisions/0002-human-editable-sites.md)
- [ADR 0003: Versioned AI changes](docs/decisions/0003-versioned-ai-changes.md)
- [ADR 0004: Least-privilege bot templates](docs/decisions/0004-least-privilege-bot-templates.md)
- [ADR 0005: First-class WordPress content import](docs/decisions/0005-wordpress-content-import.md)
- [ADR 0006: Full stack](docs/decisions/0006-full-stack.md)
- [ADR 0007: SEO, AEO, and GEO in core](docs/decisions/0007-seo-aeo-geo-in-core.md)
- [Personal hub (first dogfood site)](docs/sites/personal-hub.md)

## License

vibepress is released under the [MIT license](LICENSE). Copyright 2026
Devore Technologies.
