# Vision

vibepress is pre-alpha. This document describes the product we intend to
build. Nothing here is implemented yet.

## The problem with WordPress today

WordPress still publishes a large share of the web. Its content model is
familiar: posts, pages, media, authors, and taxonomies. The trouble is how
sites are changed and extended.

A theme or page builder often stores layout in a form that is awkward to
read, diff, or repair by hand. The layout you edit and the page a visitor
sees can drift apart. Plugins are arbitrary code with broad access to the
site and the server, so the extension model is also a standing security risk.
AI assistants, where a site has them, are layered onto that same model. The
site is still difficult for a person and an assistant to edit, review, and
undo as ordinary files.

Moving an archive off WordPress is harder than copying the words. Posts,
pages, media, and structure stay tied to that runtime.

## Who it is for

vibepress is for people who can describe the site they want and who should
still be able to open the result and change it.

That includes owners who are not professional developers, and developers who
want an AI assistant and also want readable source, review, and rollback. It
includes anyone moving off WordPress who needs posts, pages, media, authors,
and taxonomies to come with them.

It is a poor fit when the requirement is to run existing WordPress plugins or
themes. vibepress imports that content. It does not run WordPress PHP.

## What "describe your site" means

The intended loop, from a sentence to a site the owner still controls:

1. You describe the site in plain language. Who it is for, which pages it
   needs, the tone, and the content you already have.
2. The AI writes the site as readable source and content. A person can open
   those files and understand them without a private project format.
3. You change the site by editing the files, or by describing the change and
   letting the AI edit the same files.
4. Each AI change is stored as a version. When the result is wrong, you roll
   that version back.
5. A capability beyond the core (a form, a search index, comments) is a bot
   template. The template lists what it is allowed to do, and the runtime
   enforces that list.
6. You publish the site on Cloudflare Workers. See
   [ADR 0006](decisions/0006-full-stack.md) and the
   [roadmap](roadmap.md).

The conversation is the interface. The artifact is files the owner can keep.

## Plugins as bot templates

A WordPress plugin is code that runs inside the site with wide capabilities.
A vibepress plugin is a bot template:

- A prompt that describes the job.
- The tools the bot may call.
- An explicit permission list, written for least privilege.

The template is text. The owner can read it before enabling it. It has no
general escape hatch to arbitrary code with full access to content, secrets,
or the host. A task that needs a permission declares that permission.

Permission names, the tool catalog, and the sandbox implementation are not
chosen yet. The rule is chosen: declared permissions, least privilege, and no
full-access arbitrary code. Details are in
[ADR 0004](decisions/0004-least-privilege-bot-templates.md).

## Non-goals

- Running WordPress themes or plugins, or staying compatible with WordPress
  PHP, hooks, or the block editor.
- A closed, AI-only format that the owner cannot hand-edit.
- Choosing an AI vendor in this document. The rendering framework, the
  database, and the host are [ADR 0006](decisions/0006-full-stack.md). The
  AI provider remains an [open decision](roadmap.md#open-decisions).
- Covering every WordPress feature, or replacing the WordPress plugin
  directory, in the early milestones.
- Training a foundation model. vibepress will call AI providers. It is not a
  model project.
- Making a hosted service the only way to use the software. The project is
  open source under the MIT license. A hosting offer is out of scope until
  the roadmap says otherwise.
