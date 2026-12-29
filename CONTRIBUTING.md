# Contributing

This repository contains Markdown specs and reusable prompts. There is no
application build or package installation step.

Name new prompts `<area>-<purpose>-prompt.md`. Add the filename in backticks
and a short description to the [prompt index](prompts/README.md). Check that
examples use placeholders and that instructions agree with the spec.

## Local checks

Run these commands from the repository root with the tools installed.

```sh
git diff --check
git ls-files -z '*.md' | xargs -0 markdownlint-cli2
actionlint
zizmor --strict-collection .
gitleaks git --redact --log-opts=--all .
gitleaks dir --redact .
```

CI also checks that each prompt is nonempty and indexed. Dependency review
checks changes to GitHub Actions on pull requests. When updating the actionlint
or Gitleaks binary, update its release URL and SHA-256 together in the CI workflow.

## Pull requests

Use a conventional title such as `docs(prompts): clarify API inputs`. Allowed
types are `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
`ci`, `chore`, and `revert`. Scope and the breaking-change marker `!` are optional.

Keep work in draft to hold it for review. Ready PRs from the verified owner
account on a branch in this repository can squash-merge automatically after
required checks pass. Forks, bots (including Dependabot), and other authors
require a manual squash merge.
