# Coding Standards

These standards apply across Tech Forge Collective repositories that contain application or tooling code.

## General

- Use descriptive names for files, functions, classes, variables, and modules.
- Prefer modular architecture with clear boundaries.
- Keep hardware, infrastructure, domain logic, UI, and API layers separate where applicable.
- Avoid magic numbers; define named constants or configuration.
- Prefer configuration over hardcoding.
- Write comments only where they clarify non-obvious intent, tradeoffs, or constraints.
- Optimize for readability before cleverness.

## Security First

- Never commit secrets, credentials, private keys, tokens, or production environment files.
- Validate inputs at boundaries.
- Treat external data as untrusted.
- Prefer least privilege for services, keys, and deploy targets.
- Document security-sensitive assumptions.

## Documentation First

- Update docs with behavior changes.
- Include setup, development, and operational notes.
- Document decisions that affect future maintainers.
- Keep README instructions tested and current.

## Review Expectations

Pull requests should explain why the change exists, what changed, how it was validated, and what risks remain.
