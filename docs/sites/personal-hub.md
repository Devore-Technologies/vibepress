# Personal hub

The first dogfood site for vibepress. It is the site owner's personal hub,
plus a private dashboard for their social accounts and the rest of their
online footprint, including GitHub.

This file is a product spec. It does not include the owner's name, handles,
email addresses, or other personal data. The person is "the site owner"
throughout.

The site is built on the stack in
[ADR 0006](../decisions/0006-full-stack.md). Public pages follow the
discoverability baseline in
[ADR 0007](../decisions/0007-seo-aeo-geo-in-core.md). Content stays
human-editable, as in
[ADR 0002](../decisions/0002-human-editable-sites.md).

## Public pages

These pages are the public site. They do not require a signed-in visitor.

- **Home and about.** Who the site owner is and what the site is for. This
  can be one page or two.
- **Links hub.** A page of links to the owner's public profiles and other
  sites they want to point at.
- **Posts.** A list of posts and a single post.
- **Projects.** A list of projects and a single project.

## Private dashboard

The dashboard is private to the site owner. It is not a public page and it
is not linked from the public navigation as something a visitor can use.
How the owner signs in is the open editor-identity decision on the
[roadmap](../roadmap.md#open-decisions).

The dashboard has three jobs:

- **Account inventory.** A list of profiles and accounts the owner keeps
  across platforms. The owner maintains the list. The first version does not
  crawl the web to discover accounts.
- **GitHub activity.** A read-only view of activity on the GitHub account the
  owner connects.
- **Drafts.** A place to write posts and save them in vibepress. Saving a
  draft is not publishing.

Publishing to any platform requires an explicit approval from the site owner
for that action. A saved draft is not approval. A template whose API scope
could post is still not approval. The product must not send a post, a reply,
or any other outbound publish without that confirmation.

## Integrations

Integrations are bot templates, as in
[ADR 0004](../decisions/0004-least-privilege-bot-templates.md): a prompt,
scoped tools, and a declared least-privilege permission list. Two shapes are
the starting examples. They are templates, not full-access bots.

- **GitHub, read-only.** The template may read the activity the owner
  connects. It may not open issues, push code, or change repository
  settings.
- **X, draft-only.** The template may prepare a draft. It may not publish.
  This is the pattern for a write-shaped integration. It is not a promise
  that X is the first platform to ship.

A later template that needs a broader scope has to declare that scope, and
the owner still approves each publish.

## First version

- The public pages above, rendered as a small site.
- The discoverability baseline from ADR 0007 on those pages, as the core
  renderer gains each piece.
- The private dashboard with the account inventory, GitHub activity through
  the read-only template, and in-CMS drafts.
- No outbound publish. The approval rule is already in force, because there
  is no control that posts to a platform.

## Later

- A first outbound integration, using the draft-only pattern. Which platform
  ships first is open. X is the example, not the decision.
- Further platforms, each as its own least-privilege template.
- Publishing a specific draft only after the owner approves that publish.
- A fuller footprint view, such as link checks, if it can be done with a
  declared least-privilege template.
- Anyone other than the site owner using the dashboard. That waits on
  editor identity.

## Open questions

- Which platforms appear in the account inventory first, besides GitHub and
  the X example.
- Which fields an inventory row stores.
- Which platform is the first outbound integration.
- How the site owner signs in, and how a private route stays private. This
  is the product-wide editor-identity decision, not a hub-only choice.
- Whether a later GitHub template may do more than read. Any broader scope
  still has to be declared, least privilege, and covered by the approval
  rule when the action publishes or mutates something outside the CMS.

## Related

- [Roadmap](../roadmap.md#first-dogfood-site)
- [ADR 0004: Least-privilege bot templates](../decisions/0004-least-privilege-bot-templates.md)
- [ADR 0006: Full stack](../decisions/0006-full-stack.md)
- [ADR 0007: SEO, AEO, and GEO in core](../decisions/0007-seo-aeo-geo-in-core.md)
