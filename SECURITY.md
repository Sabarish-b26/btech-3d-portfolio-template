# Security Policy

## Supported Versions

Only the latest commit on `main` receives security updates.

## Reporting a Vulnerability

Please report security issues privately through **GitHub Security Advisories** under the repository's **Security** tab instead of opening a public issue.

## Template Security Notes

- Never commit `.env*` files, API keys, or private credentials.
- When connecting the contact form to a live backend or form endpoint, validate and rate-limit submissions server-side.
- Keep npm packages and GitHub Actions updated via Dependabot and CI checks.
