# Least-privilege bot templates

- Status: accepted
- Date: 2026-12-03
- Deciders: Devore Technologies

## Context and Problem Statement

WordPress plugins are arbitrary code with broad access to the site. That
power is also a standing security problem. vibepress still needs extensions.
The question is what a plugin is allowed to be. This record decides the
plugin shape. It does not list permission names, the tool catalog, or the
sandbox implementation. Those are open until milestone M3.

## Decision Drivers

- An owner can see what an extension is allowed to do before enabling it.
- An extension cannot take full access by default.
- The core stays extensible without becoming a WordPress plugin runtime.

## Considered Options

- Bot templates: a prompt, scoped tools, and an explicit least-privilege
  permission list, enforced by a sandbox.
- Arbitrary-code plugins with a WordPress-style trust model.
- No plugins. Every capability ships in the core.

## Decision Outcome

Chosen option: "Bot templates: a prompt, scoped tools, and an explicit
least-privilege permission list, enforced by a sandbox", because extensions
have to be reviewable and limited. A template declares the permissions it
needs. The runtime grants that set and nothing broader. Least privilege means
the declared set is the smallest set that lets the template do its job.

A template is not arbitrary code with full access to the site, the
filesystem, or secrets. Shipping every capability in the core would avoid
that risk and would also freeze the product. Arbitrary code reintroduces the
WordPress plugin problem this project is unwilling to take on.

### Consequences

- Good, because an owner can review a template as text, including its
  permissions.
- Good, because full access is not the default and is not a hidden upgrade.
- Bad, because some jobs are harder to add than they would be as a PHP
  plugin, and existing WordPress plugins will not run.
- Bad, because the permission vocabulary and the sandbox are unspecified.
  They stay on the [roadmap](../roadmap.md#open-decisions) until an ADR
  records the first set. An incomplete sandbox is a bug against this
  decision.

## More Information

- [Vision: plugins as bot templates](../vision.md#plugins-as-bot-templates)
- [Roadmap, M3](../roadmap.md#m3-bot-template-plugin-runtime)
- [ADR 0005: First-class WordPress content import](0005-wordpress-content-import.md)
