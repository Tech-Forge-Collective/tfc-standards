# Release Process

Releases should be boring, traceable, and reversible where possible.

## Process

1. Confirm scope and acceptance criteria.
2. Merge completed work into `develop`.
3. Create a `release/*` branch when stabilization is needed.
4. Update `CHANGELOG.md`.
5. Run tests and manual verification.
6. Review security, configuration, and deployment notes.
7. Merge to `main`.
8. Tag the release when versioning applies.
9. Monitor after release.

## Release Notes

Release notes should include:

- Summary
- Added
- Changed
- Fixed
- Security notes
- Migration or operator notes
- Known limitations
