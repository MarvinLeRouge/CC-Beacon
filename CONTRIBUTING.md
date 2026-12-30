[🇫🇷 Version française](docs/i18n/fr/CONTRIBUTING.fr.md) | 🇬🇧 English version

---

# Contributing to CC-Beacon

This is a personal project. External contributions (bug reports, fixes, small improvements) are welcome but limited in scope.

## Prerequisites

- Python 3.14 and [uv](https://docs.astral.sh/uv/)
- Docker (optional, for building the production image)
- [gitleaks](https://github.com/gitleaks/gitleaks): the pre-commit hook scans staged changes for secrets and refuses to commit without it

## Local setup

```bash
git clone https://github.com/MarvinLeRouge/CC-Beacon.git
cd CC-Beacon
(cd api && uv sync)   # creates api/.venv from api/uv.lock
uv run --project api pre-commit install   # once, to enable the local quality gate
mkdir -p ~/.CC-Beacon && cp -n config.example.json ~/.CC-Beacon/config.json   # fill in token, base_url, sl1_label
TOKEN=dev-token CC_BEACON_DATA_DIR=/tmp/cc-beacon uv run --project api uvicorn api.main:app --reload --port 8000
```

## Running tests

```bash
uv run --project api pytest api/tests --cov=api --cov-config=api/pyproject.toml --cov-report=term-missing -v
```

## Workflow

1. Fork the repository and create a branch off `main`.
2. Make your change, with tests covering it.
3. Commit following the convention below.
4. Push and open a pull request against `main`.
5. CI must pass before review.

## Branch naming

| Type | Prefix |
|---|---|
| Feature | `feat/short-description` |
| Bug fix | `fix/short-description` |
| Chore | `chore/short-description` |
| Documentation | `docs/short-description` |
| Refactor | `refactor/short-description` |
| Tests | `test/short-description` |

Use lowercase kebab-case. No special characters.

## Commit convention

Follow [Conventional Commits](https://www.conventionalcommits.org/), imperative mood, lowercase summary, no trailing period, with a mandatory `Modified files:` section:

```
<type>(<optional scope>): <short summary>

Modified files:
- path/to/file-a.ext - what was changed
- path/to/file-b.ext - what was changed
```

Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `style`, `perf`, `ci`.

## Pull requests

- Title: `type(scope): summary (TYPE-NNN)`, the Conventional Commits summary plus the roadmap task ID, 72 characters at most.
- Description: the sections of `.github/pull_request_template.md`, in order: `Summary`, `After merge` (only when there are manual steps), `Test plan`.
- One task per pull request.

## Code style

```bash
ruff check api/
ruff format --check api/
cd api && mypy .
```

Also enforced automatically by the local `pre-commit` hook and by CI (`.github/workflows/ci.yml`). CI will reject any pull request that fails these checks.

## Code of Conduct

This project follows a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold it.

## License

By contributing, you agree that your contributions will be licensed under the project's [MIT License](LICENSE).
