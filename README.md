# portable-tech/.github

Organization defaults for every portable-tech repository.

- `pull_request_template.md` is the default PR description for any repo that doesn't have its own `.github/pull_request_template.md`.
- `.github/workflows/pr-description.yml` is a reusable workflow that checks a PR description has `## What`, `## Tested`, and a `Closes owner/repo#n`, `Part of owner/repo#n` or `No issue: <reason>` line. Each repo calls it from a short workflow of its own (see the file header).

This repository must stay **public** for GitHub to apply its defaults to the other repos.
