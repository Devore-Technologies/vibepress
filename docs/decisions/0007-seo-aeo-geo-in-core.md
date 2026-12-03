# SEO, AEO, and GEO in core

- Status: accepted
- Date: 2026-12-03
- Deciders: Devore Technologies

## Context and Problem Statement

A published vibepress site has to be findable in search engines, in answer
engines, and in generative engines. SEO is the search case. AEO (answer
engine optimization) is the answer-box case. GEO (generative engine
optimization) is the case where a model cites or summarizes a page. The
question is whether that work is core or a plugin. This record puts it in
the core and names the baseline. It does not set the numeric performance
thresholds. Those land with the CI check.

## Decision Drivers

- Every site needs a baseline, including a site with no plugins enabled.
- The markup has to be honest HTML that a crawler and a person can read.
- Performance budgets have to be enforceable, not only written down.

## Considered Options

- Build SEO, AEO, and GEO into the core, on every site.
- Ship them as optional bot templates a site can enable.

## Decision Outcome

Chosen option: "Build SEO, AEO, and GEO into the core, on every site",
because discoverability is part of publishing, not an add-on. A template can
still add a specialty later. The baseline does not depend on one.

The core baseline is:

- Semantic HTML for pages, posts, and other content types.
- schema.org JSON-LD for each content type.
- `sitemap.xml` and `robots.txt`.
- `llms.txt`, a text file that describes the site for language models.
- Canonical URLs.
- Open Graph tags, plus the usual title and description meta tags.
- Core Web Vitals budgets and a JavaScript budget, enforced in CI once a
  site can be measured. The budgets cover LCP, INP, and CLS, plus how much
  JavaScript a page ships. The numbers are chosen with that CI check, not
  in this record.

### Consequences

- Good, because a new site gets the baseline without enabling a plugin.
- Good, because the same HTML serves a reader, a crawler, and a model.
- Bad, because the core has to emit this markup for every content type,
  including types added later.
- Bad, because the budget check does not exist yet. Until it runs in CI, the
  budgets are a requirement without a gate. See the
  [roadmap](../roadmap.md#discoverability-seo-aeo-and-geo).

## More Information

- [Roadmap](../roadmap.md)
- [ADR 0004: Least-privilege bot templates](0004-least-privilege-bot-templates.md)
- [ADR 0006: Full stack](0006-full-stack.md)
- [Personal hub](../sites/personal-hub.md)
