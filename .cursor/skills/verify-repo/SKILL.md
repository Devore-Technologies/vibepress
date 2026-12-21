---
name: verify-repo
description: Use when verifying a change in the vibepress repository before claiming the work is complete or opening a pull request.
---

# Verify vibepress

vibepress is pre-alpha and documents only. There is no application,
`package.json`, test suite, typecheck, or build. See [README.md](../../../README.md)
and [CONTRIBUTING.md](../../../CONTRIBUTING.md).

## How to run

From the repository root, with Node.js available:

```bash
npx --yes markdownlint-cli2@0.24.2
```

Configuration is in `.markdownlint-cli2.jsonc`. The same command runs in
GitHub Actions on pull requests and on pushes to `main`
([.github/workflows/docs.yml](../../../.github/workflows/docs.yml), job
`markdownlint`).

## Lint, typecheck, and test

| Check | What exists today |
| --- | --- |
| Markdown lint | `npx --yes markdownlint-cli2@0.24.2` |
| Typecheck | None. No TypeScript project yet. |
| Test | None. No test runner yet. |
| Build | None. No application yet. |
| CI | Workflow `docs`, job `markdownlint` only. |

Report the exact command and its output. A passing markdownlint run exits 0.

## Verify changes

1. Confirm the change matches the request and uses only files, scripts, and
   CI jobs that exist in the repo.
2. Run the markdown lint command above and report the exact output.
3. If `package.json`, tests, typecheck, a build, or extra CI jobs exist when
   the change is made, run those actual commands too.
4. Keep this public repo free of secrets, tokens, credentials, and personal,
   family, or career information.

Docs-only changes with no UI do not need browser screenshots. Say that
explicitly in the verification report.

## Proof standard as code and UI land

When application code and UI exist, verification must include:

- Run and report exact test, lint, and typecheck output.
- For any UI change: capture before/after screenshots at 390px, 768px, and
  1440px viewports, and inspect each screenshot to confirm it actually shows
  the fix.
- Keep this public repo free of any secrets, tokens, or personal/family/career
  info.
