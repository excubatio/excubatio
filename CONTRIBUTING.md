# Contributing

Participants are expected to follow the
[Code of Conduct](./CODE_OF_CONDUCT.md).

## Issues

Security vulnerabilities are **not** tracked in public issues until
addressed; see **[SECURITY.md](./SECURITY.md)**.

Use [GitHub Issues](https://github.com/excubatio/excubatio/issues)
with the **Bug report** or **Feature request** form (redact private paths
and secrets).

## Pull requests

- Branch from **`master`**, focused scope per PR.
- **All commits must be signed.** See
  [signed-commits](https://github.com/excubatio/github-standards/blob/master/signed-commits.md).
- One approving review, including a
  [codeowner](./.github/CODEOWNERS), is required to merge.
- AI-generated contributions (Opencode, Grok, Grok Bots) are acceptable
  provided they meet every other standard: signed commits, passing
  checks, no secrets, correct documentation.

### Checks

This repository is content-only (profile README and metadata). Lint and
format checks on Markdown and workflow files in CI come from the
[`quality-checks`](https://github.com/excubatio/github-standards/blob/master/ci-and-quality.md)
reusable workflow — run `npx prettier --check .` and
`npx markdownlint --ignore node_modules '**/*.md'` on touched files before
pushing.
