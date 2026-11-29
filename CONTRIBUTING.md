# Contributing

Mingle is proprietary software; see [`LICENSE`](LICENSE). Contributions are accepted only from people who have the owner's written permission. Pull requests from others are closed without review. Bug reports are welcome.

## Before you start

- Read [`README.md`](README.md), [`docs/API.md`](docs/API.md) and [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).
- Open work is listed in [`TODO.md`](TODO.md).

## Workflow

1. Branch from `main`: `feature/<service>-<short-name>`, `fix/<service>-<short-name>` or `docs/<short-name>`. `main` is protected: no direct pushes and no force pushes.
2. Make one logical change per pull request and keep it small enough to review in one sitting.
3. Commit with [Conventional Commits](https://www.conventionalcommits.org/), for example `feat(auth): add refresh-token rotation` or `fix(api): validate page size`.
4. Run the checks below. Add or update tests for new behaviour.
5. Open a pull request against `main`. Describe what changed, why, how it was tested, the risk and how to roll it back.
6. CI must pass and the code owner must approve. Pull requests are squash-merged and the branch is deleted.

## Checks

```bash
# Each service (Java 17, Maven); tests use Testcontainers, so Docker must be running
cd <service> && ./mvnw -B -ntp verify

# Compose files
docker compose config --quiet
```

API changes update the OpenAPI files in [`docs/openapi`](docs/openapi) in the same pull request.

## Reporting bugs and vulnerabilities

- Bugs: open an issue with steps to reproduce, expected and actual behaviour, and the version or commit.
- Security problems: never in a public issue. Follow [`SECURITY.md`](SECURITY.md).
