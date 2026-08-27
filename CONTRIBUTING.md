# Contributing to gqlhunter

Thanks for your interest! `gqlhunter` is **detection-only, scope-aware** — every PR must keep that invariant.

## Getting Started

1. Fork the repository.
2. Install: `pip install -e ".[dev]"`
3. Hooks: `pre-commit install`
4. Branch: `git checkout -b feat/my-feature`

## Development Guidelines

### Code style
- Python 3.11+ with type annotations.
- `ruff check .` and `ruff format .` must be clean.
- Pre-commit runs `ruff` automatically.

### Tests
- All changes need tests — no network, use `respx` mocks.
- Run: `pytest -q` (202 tests, must all pass)
- Coverage: `pytest --cov=gqlhunter --cov-report=term --cov-fail-under=80`
- Keep fast — no real HTTP, mock `httpx`.

### Commit messages
Conventional Commits:
```
feat: add batching amplification tester
fix: scope.example.yaml allow -> targets (was deny-all)
docs: update 30s quickstart
test: add scope allowlist fallback case
```

### PR process
1. `ruff check + ruff format --check` clean
2. `pytest -q` green
3. Clear description + testing notes + linked issue

## Scope of contributions

Does **not** accept:
- Automated exploitation / payload execution
- Removing or weakening `scope.yaml` guard (`Scope.can_scan` must stay)
- Adding web framework deps to core CLI (dashboard is built-in stdlib HTTP)

## Questions?

Open an issue or email `bess1iework@gmail.com`.
