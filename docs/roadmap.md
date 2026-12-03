# Roadmap

vibepress is pre-alpha. The phases below are the intended order of work.
There are no dates. A phase is done when its exit criteria are met. Later
phases can be designed early. Until those criteria are met, treat them as
design notes.

Open questions are collected at the end. An example in that list shows a
choice that is still open.

## M0: Foundations and repo tooling

### Goal

A public repository a contributor can read and check: license, founding
documents, and a docs check on pull requests.

### Exit criteria

- `LICENSE`, the vision, this roadmap, the contributing guide, and ADRs
  0001 through 0005 are in the repository.
- A markdown check runs on pull requests and passes for those documents.
- The README links the four design bets, the docs, and the license.

## M1: Content model and human-editable output

### Goal

Represent a small site as content a person can read and edit without the AI.
This is the bet in
[ADR 0002](decisions/0002-human-editable-sites.md).

### Exit criteria

- The content model can express pages and posts for a small site.
- The stored form is documented, and a person can change it in a text editor.
- A sample site is edited by hand, and that edit is what the project renders
  for the sample.
- Creating or repairing the sample does not require an AI call.

The sample is the public pages of the personal hub, the first dogfood site.
See [sites/personal-hub.md](sites/personal-hub.md).

M1 still has to pick a first file format before it can exit. The renderer
and the storage backend are decided in
[ADR 0006](decisions/0006-full-stack.md). The file format stays on the open
list below. Runtime storage does not replace the human-editable text form
from [ADR 0002](decisions/0002-human-editable-sites.md).

## M2: AI build and edit loop

### Goal

A person describes a site or a change, the AI edits the human-editable
source, and that change can be rolled back. This is the bet in
[ADR 0003](decisions/0003-versioned-ai-changes.md).

### Exit criteria

- A plain-language description of a small site produces source in the M1
  model.
- A plain-language change updates that same source.
- Restoring the previous version returns the sample to that version.
- The history of an AI change is visible enough to review what changed.

Demonstrating the loop needs one AI provider. That provider is not chosen
yet. Record it in an ADR when it is made. AI-change versions are snapshots
in D1 and R2, per [ADR 0006](decisions/0006-full-stack.md). What a snapshot
contains, and how rollback treats media, is still open.

## M3: Bot-template plugin runtime

### Goal

Run a plugin as a bot template: a prompt, scoped tools, and declared
least-privilege permissions, inside a sandbox. This is the bet in
[ADR 0004](decisions/0004-least-privilege-bot-templates.md).

### Exit criteria

- A sample template declares the permissions it needs, as readable text.
- An action covered by those permissions is allowed.
- An action the template did not declare is denied.
- The sample has no path that grants arbitrary code full access to the site.

The permission names and the sandbox are open. M3 should record the first
vocabulary in an ADR.

## M4: WordPress import

### Goal

Import WordPress content into the M1 model: posts, pages, media, users and
authors, and taxonomies. This is the bet in
[ADR 0005](decisions/0005-wordpress-content-import.md).

### Exit criteria

- A documented importer reads a WordPress content export that contains those
  objects.
- Imported posts, pages, media, authors, and taxonomies show up in the
  human-editable model.
- The import writes a report of what it skipped or altered for that fixture.
- The importer does not execute WordPress plugins, themes, or PHP.

The export format is an open decision.

## M5: Hosting and deploy

### Goal

An owner can publish a vibepress site from the editable source.

### Exit criteria

- One documented path takes the sample site from source to a reachable
  deployment.
- The steps are repeatable from the repository instructions.
- A rollback from M2 is what gets deployed, or the document states the gap.

The deploy target is Cloudflare Workers, per
[ADR 0006](decisions/0006-full-stack.md).

## First dogfood site

The first site this roadmap is aimed at is the site owner's personal hub:
public pages, plus a private dashboard for their social accounts and online
footprint, including GitHub. The spec is
[sites/personal-hub.md](sites/personal-hub.md). M1's sample is the public
pages. The dashboard can follow those pages. Publishing from the dashboard
to any platform needs an explicit approval from the site owner. Integrations
are least-privilege bot templates.

## Discoverability (SEO, AEO, and GEO)

Discoverability is core, not a plugin.
[ADR 0007](decisions/0007-seo-aeo-geo-in-core.md) records that. It applies
while M1 and M5 are built. It is not its own phase.

- M1's renderer emits semantic HTML and schema.org JSON-LD for each content
  type in the sample.
- M5's published sample includes `sitemap.xml`, `robots.txt`, `llms.txt`,
  canonical URLs, and Open Graph and other meta tags.
- Core Web Vitals budgets (LCP, INP, and CLS) and a JavaScript budget are
  enforced in CI after there is a site to measure. That check is later. It
  is not an exit criterion for M0 or M1.

## Open decisions

These are unresolved. The rendering framework, the storage backend, and the
deploy target are decided in [ADR 0006](decisions/0006-full-stack.md).
Discoverability is decided in
[ADR 0007](decisions/0007-seo-aeo-geo-in-core.md). Neither is listed here.

- **Content file format.** [ADR 0002](decisions/0002-human-editable-sites.md)
  requires source and content a person can edit as text.
  [ADR 0006](decisions/0006-full-stack.md) puts runtime data in D1, media in
  R2, and cache entries in KV. The text format, and how it maps onto those
  stores, is not decided.
- **AI providers.** Which providers and models may build and edit a site, and
  whether the project vendors any of them, is not decided.
- **Version history.** [ADR 0003](decisions/0003-versioned-ai-changes.md)
  requires every AI change to be versioned and reversible. The store is
  snapshots in D1 and R2
  ([ADR 0006](decisions/0006-full-stack.md)). What a snapshot contains, how
  a person inspects the change, and how rollback treats media are not
  decided.
- **Bot-template permissions.**
  [ADR 0004](decisions/0004-least-privilege-bot-templates.md) requires
  declared least-privilege permissions. The permission names, how tools are
  registered, and how the sandbox is built are not decided.
- **WordPress import format.**
  [ADR 0005](decisions/0005-wordpress-content-import.md) requires a
  first-class import of posts, pages, media, users and authors, and
  taxonomies. A WXR export, the WordPress REST API, a database dump, or
  another interchange format is not decided.
- **Editor identity.** How a human editor signs in, and which content they
  may change, is not decided.
