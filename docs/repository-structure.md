# Repository Structure

Repositories should be predictable and easy to inspect.

## Required Public Files

Every public project should contain:

- `README.md`
- `CHANGELOG.md`
- `ROADMAP.md`
- `LICENSE`
- `CONTRIBUTING.md`

## Recommended Structure

```text
repo-name/
  .github/
  docs/
  src/ or app/
  tests/
  scripts/
  README.md
  CHANGELOG.md
  ROADMAP.md
  CONTRIBUTING.md
  LICENSE
```

## Guidance

- Keep generated files out of source control unless required.
- Put reusable documentation in `docs/`.
- Keep scripts small, named clearly, and documented.
- Keep project-specific architecture notes close to the project, not in this standards repo.
