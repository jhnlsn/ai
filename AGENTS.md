# Working in this repository

- Keep specs at the root and reusable prompts in `prompts/`. Update the
  [prompt index](prompts/README.md) when adding, renaming, or removing a prompt.
- Treat prompts as documentation. Do not run their commands as part of repository checks.
- Use placeholders for credentials and local paths. Leave the ignored `openclaw/`
  reference checkout out of commits.
- Follow [CONTRIBUTING.md](CONTRIBUTING.md) for validation. Pin actions to full
  commit SHAs with version comments and keep the auto-merge job checkout-free.
