# Changelog — gqlhunter

All notable changes to `gqlhunter` — detection-first, scope-aware GraphQL recon.

## [1.0.0] · Local candidate

- Compare local operation exports in the bundled offline panel with synthetic demo data, evidence references, and confidence labels.
- Review comparisons in Russian or English and print them to PDF.
- Align the Python example in the scope guide with Ruff formatting.

## [0.3.0] — 2026-08-27 — Global Update (Stability)

> Идеально работает — потом новые фичи. `0.3.0` закрывает все блокеры `0.2.1`.

### Fixed — scope & runtime
- **scope.example.yaml: `allow` → `targets`** — `allow:` игнорировался `Scope.from_yaml()` → `can_scan()` возвращал `False` для всего (deny-all). Теперь `targets: ["example.com","*.example.com","api.example.org"]` + `deny: ["admin.example.com"]` + комменты про `fnmatch` (bare vs wildcard) — `docs/scope.md:7` контракт соблюден.
- **User-Agent drift** — `gqlhunter/core/http_client.py:15` хардкод `gqlhunter/0.2.1` → `f"gqlhunter/{__version__}"` (как `report/sarif.py:63`). Версия теперь single-source `gqlhunter/__init__.py:1`.
- **DB litter** — 25× `gqlhunter_*.db` в корне удалены, `.dockerignore:4` уже игнорит `*.db`, `docker-compose volumes` больше не перезатирает контейнер.

### Improved — quality gate
- **CI** `.github/workflows/ci.yml:22` — убран `deselect failing test`, добавлены `ruff check + ruff format --check` и `pytest --cov=gqlhunter --cov-fail-under=80` на `3.11/3.12/3.13`.
- **Dev deps** `pyproject.toml:23` — `pytest-cov` + `anyio` (для `@pytest.mark.anyio`), `ruff` обновлен. `.pre-commit-config.yaml:3` `v0.6.0 → v0.8.0` (актуальный).
- **Dependencies** `pyproject.toml:12` — добавлены upper bounds `~=`, зафиксированы миноры для supply-chain.
- **Docker** `Dockerfile:1` — `FROM python:3.11-slim` (совпадает с `requires-python >=3.11`), добавлены `pip --upgrade`, `USER app`, `HEALTHCHECK`, копирование `LICENSE`.

### Docs
- **CONTRIBUTING.md** — добавлен (scope guard invariant, `ruff`/`pytest --cov`, conventional commits).
- **SECURITY.md** — контакт `bess1iework@gmail.com` уже с `0.2.1`.
- **README.md** — `📦 Installation` с `pip install gqlhunter` + `pipx` + `pip install -e ".[dev]"` уже с `0.2.1` — без изменений, `PyPI badge` остается.

### Installation
```bash
pip install gqlhunter==0.3.0
# or
pipx install gqlhunter
gqlhunter --help
# smoke: gqlhunter discover https://example.com --scope scope.yaml
```

### Compatibility
- No breaking changes in CLI `discover/scan/batch/auth/variants/report/export/diff/notify/dashboard`.
- `scope.yaml` с `targets`/`allowlist`/`deny` — как в `docs/scope.md:24` — старый `allow:` больше не поддерживается (был багом).

## [0.2.1] — 2026-08-26 — Hardening + Docs
- README refresh hero/quickstart/feature table, `__version__ 0.2.1`, `score 202 tests`, `social-preview.png`, `plastic badges`.

## [0.2.0] — 2026-06-30 — Auth Sessions, Variants, Dashboard
## [0.1.0] — 2026-06-30 — Initial Release

[0.3.0]: https://github.com/bess1lie/gqlhunter/releases/tag/v0.3.0
[0.2.1]: https://github.com/bess1lie/gqlhunter/releases/tag/v0.2.1
