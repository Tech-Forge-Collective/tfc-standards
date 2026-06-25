# Commit Convention

Tech Forge Collective uses Conventional Commits for clear history, automation, and release notes.

## Format

```text
<type>: <short summary>
```

Optional scope may be used when helpful:

```text
<type>(scope): <short summary>
```

## Types

- `feat:` new user-facing or project capability
- `fix:` bug fix
- `docs:` documentation-only change
- `refactor:` behavior-preserving code restructuring
- `test:` test additions or changes
- `perf:` performance improvement
- `build:` build system or dependency change
- `ci:` CI/CD workflow change
- `style:` formatting or style-only change
- `chore:` maintenance task

## Guidance

- Keep summaries concise and imperative.
- Make one logical change per commit where practical.
- Use the body for rationale, tradeoffs, and validation notes.
- Avoid vague messages such as `update`, `changes`, or `fix stuff`.
