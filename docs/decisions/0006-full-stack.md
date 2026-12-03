# Full stack

- Status: accepted
- Date: 2026-12-03
- Deciders: Devore Technologies

## Context and Problem Statement

[ADR 0001](0001-typescript-react-and-mit.md) chooses TypeScript, React, and
the MIT license. It leaves the rendering framework, the storage backend, and
the host open. This record chooses that application stack, including where
AI-change versions are stored. It does not choose an AI provider, the
human-editable file format, bot-template permission names, or the WordPress
import format.

## Decision Drivers

- One language, TypeScript, for the site, the API, and data access.
- Public pages and the interactive admin stay in one React codebase.
- A small site should fit a free tier, or cost about $5 a month.
- AI changes from [ADR 0003](0003-versioned-ai-changes.md) need a durable
  snapshot store.

## Considered Options

- React Router v7 in framework mode, Hono on Cloudflare Workers, Cloudflare
  D1 (SQLite) through Drizzle ORM, R2 for media, and KV for caching.
- Astro for the public site, because a default Astro page ships less
  JavaScript, with the admin and the API chosen separately.

## Decision Outcome

Chosen option: "React Router v7 in framework mode, Hono on Cloudflare
Workers, Cloudflare D1 (SQLite) through Drizzle ORM, R2 for media, and KV
for caching", because the product stays TypeScript and React, on a host
whose free tier can carry a small site.

The frontend uses React Router v7 framework mode. Pages are server-rendered.
Routes that do not need a request can be prerendered. Client JavaScript
stays as small as those pages allow. The HTTP API is Hono, deployed on
Cloudflare Workers. Relational data is Cloudflare D1, accessed with Drizzle
ORM. Media objects live in R2. KV holds cache entries. An AI change is
stored as a snapshot: rows in D1, and the media for that snapshot in R2 when
the change includes media.

Astro was the alternative for rendering. It ships less JavaScript by
default, which is a real advantage for a content site. It is rejected so
the public site, the admin, and the AI-edited CMS stay one React codebase.
Interactive dashboard surfaces fit that single codebase better than a split
where the public site is Astro and the admin is a second UI.

### Consequences

- Good, because contributors work in TypeScript from the page to the query.
- Good, because a small site is aimed at the free tier or about $5 a month.
- Good, because version snapshots have a store, which
  [ADR 0003](0003-versioned-ai-changes.md) requires.
- Bad, because React Router will ship more client JavaScript than Astro
  unless pages are written to avoid it. Budgets for that are in
  [ADR 0007](0007-seo-aeo-geo-in-core.md).
- Bad, because the runtime depends on Cloudflare products. D1, R2, KV, and
  Workers are the target. A second host is out of scope for this record.
- Bad, because a database does not replace the human-editable text form in
  [ADR 0002](0002-human-editable-sites.md). The file format is still open.

## More Information

- [Vision](../vision.md)
- [Roadmap](../roadmap.md)
- [ADR 0001: TypeScript, React, and the MIT license](0001-typescript-react-and-mit.md)
- [ADR 0002: Human-editable sites](0002-human-editable-sites.md)
- [ADR 0003: Versioned AI changes](0003-versioned-ai-changes.md)
- [ADR 0007: SEO, AEO, and GEO in core](0007-seo-aeo-geo-in-core.md)
