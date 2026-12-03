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

M1 will have to pick a first file format, renderer, and storage approach in
order to exit. Those picks are open today. When one is made, record it in a
new ADR and remove it from the open list below.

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

Demonstrating the loop needs one AI provider and one history mechanism.
Neither is chosen yet. Record the choice in an ADR when it is made.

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

The deploy target is an open decision.

## Open decisions

These are unresolved. An example only marks the shape of the question.

- **Rendering framework.** TypeScript and React are accepted in
  [ADR 0001](decisions/0001-typescript-react-and-mit.md). The framework that
  renders a site is not. A meta-framework, a smaller custom renderer, or
  another approach would all still fit that ADR.
- **Storage backend.** Where pages, posts, media metadata, and settings live
  is not decided. Files in a repository, a database, object storage, or a
  mix are all still open.
- **AI providers.** Which providers and models may build and edit a site, and
  whether the project vendors any of them, is not decided.
- **Version history.** [ADR 0003](decisions/0003-versioned-ai-changes.md)
  requires every AI change to be versioned and reversible. Git history,
  content snapshots, and other stores are not decided among.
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
- **Deploy target.** Where a published site runs, and how it is shipped, is
  not decided. See M5.
