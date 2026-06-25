# Branching

Tech Forge Collective repositories use a simple branching model.

## Branches

- `main` - stable production-ready branch
- `develop` - integration branch for upcoming work
- `feature/*` - new capabilities
- `hotfix/*` - urgent fixes from production or stable releases
- `release/*` - release preparation and stabilization

## Rules

- Protect `main` where possible.
- Merge through pull requests.
- Keep feature branches focused and short-lived.
- Rebase or merge from `develop` regularly on long-running work.
- Delete merged branches unless they are release or maintenance branches.

## Naming Examples

```text
feature/project-workspace
hotfix/auth-token-expiry
release/1.2.0
```
