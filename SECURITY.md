# Security Policy

## Reporting a Vulnerability
Please do not open a public issue for security problems. Report privately through GitHub's **Security > Report a vulnerability** option or contact the repository owner directly. Include steps to reproduce and the impact. You can expect an initial response within 7 days.

## Supported Versions
Only the latest commit on the default branch is supported.

## Good Practices for Contributors
- Never commit passwords, connection strings or API keys
- Use parameterised queries and encode all output
- Keep dependencies updated
- Enable two-factor authentication on your GitHub account (required before January 1, 2027)

See [docs/SECURITY_PATCH.md](docs/SECURITY_PATCH.md) for the hardening checklist.
