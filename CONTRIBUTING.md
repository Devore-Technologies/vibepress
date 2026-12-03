# Contributing

vibepress is pre-alpha. The useful work right now is the documents: the
vision, the roadmap, and the architecture decision records.

## Pull requests

- Open a small pull request against `main`.
- Write in plain language. Leave unresolved choices in the roadmap's open
  decisions until an accepted ADR records them.
- Do not add secrets, credentials, tokens, or personal information.

## Architecture decision records

Copy [docs/decisions/0000-template.md](docs/decisions/0000-template.md) to the
next free number, `docs/decisions/NNNN-short-title.md`. Start the new record
at status `proposed`. Link it from the roadmap when it closes an open
decision.

## Docs check

Markdown is linted with `markdownlint-cli2`. The same check runs in GitHub
Actions on pull requests (see
[.github/workflows/docs.yml](.github/workflows/docs.yml)). From the repository
root, with Node.js available:

```bash
npx --yes markdownlint-cli2@0.24.2
```

Configuration is in `.markdownlint-cli2.jsonc`.

## License

Contributions are licensed under the MIT license in [LICENSE](LICENSE).
