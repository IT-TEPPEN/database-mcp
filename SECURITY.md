# Security Policy

## Reporting a Vulnerability

Please **do not** open a public issue for security vulnerabilities.

Report them privately via GitHub's
[Private vulnerability reporting](../../security/advisories/new)
("Security" tab → "Report a vulnerability").

We will acknowledge your report as soon as possible and keep you informed of the fix.

## Handling Credentials

- Never commit database credentials, connection strings, or `.env` files.
- Use `.env.example` as a template and keep real values in a local `.env`.
- If a secret is ever committed, treat it as leaked: **rotate it immediately**,
  even if the commit is removed afterwards.
