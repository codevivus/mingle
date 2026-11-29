# Security Policy

## Supported versions

Only the latest version on `main` is supported.

## Reporting a vulnerability

- **Do not open a public issue, pull request or discussion** for a security problem.
- Email **<eerenyilmazz1@gmail.com>** with the subject `[Security] Mingle`.
- Include what is affected (component, version or commit), the impact you expect, and steps to reproduce or a proof of concept. Suggested fixes are welcome.

## What to expect

- Acknowledgement within 7 days. This is a small project; later steps are best effort.
- An assessment of the report and, if it is confirmed, a fix plan. You are kept informed until it is resolved.
- Please do not disclose the issue publicly until a fix is released, or for 90 days after your report, whichever comes first.
- Credit in the release notes, unless you prefer otherwise.

## Scope

In scope:

- The services (`api-gateway`, `a2srv-service`, `event-service`, `ticket-service`, `match-service`, `eureka-server`): authentication with JWT, the internal API key, authorisation and data exposure between users.
- Deployment configuration: `docker-compose*.yml`, `Caddyfile` and the scripts in `scripts/`.
- Secrets or personal data committed to this repository.

Out of scope:

- Vulnerabilities in third-party dependencies or services; report them to their maintainers.
- Findings that need an already compromised device or operating-system account.
- Denial of service by volume, social engineering and physical attacks.

## Security design

Deployment and its security settings are described in [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).
