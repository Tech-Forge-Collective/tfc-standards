# Security

Security is a default engineering requirement, not an afterthought.

## Baseline

- Do not commit secrets.
- Use environment variables or secret managers for credentials.
- Keep dependencies updated.
- Review permissions for tokens, deploy keys, and automation.
- Validate all inputs at trust boundaries.
- Log enough for diagnosis without leaking private data.

## Reporting

Security issues should be handled privately first. Public issues should not include exploitable details, credentials, or private infrastructure information.

## Reviews

Pull requests should consider:

- Authentication and authorization
- Input validation
- Data exposure
- Dependency risk
- Secrets handling
- Operational failure modes
