# 🚀 gqlhunter — GraphQL Recon & Analysis

[![PyPI version](https://img.shields.io/pypi/v/gqlhunter?color=blue&style=flat-square)](https://pypi.org/project/gqlhunter/)
[![Python version](https://img.shields.io/pypi/pyversions/gqlhunter?style=flat-square)](https://pypi.org/project/gqlhunter/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Build Status](https://img.shields.io/github/actions/workflow/status/bess1lie/gqlhunter/ci.yml?branch=main&style=flat-square)](https://github.com/bess1lie/gqlhunter/actions)
[![Code Coverage](https://img.shields.io/badge/coverage-195%20tests-brightgreen?style=flat-square)](https://github.com/bess1lie/gqlhunter)
[![Style: Black](https://img.shields.io/badge/style-black-000000?style=flat-square)](https://github.com/psf/black)
[![Type: Mypy](https://img.shields.io/badge/types-mypy-blue?style=flat-square)](http://mypy-lang.org/)
[![Security: Bandit](https://img.shields.io/badge/security-bandit-yellow?style=flat-square)](https://github.com/PyCQA/bandit)
[![Stars](https://img.shields.io/github/stars/bess1lie/gqlhunter?style=flat-square)](https://github.com/bess1lie/gqlhunter/stargazers)
[![Issues](https://img.shields.io/github/issues/bess1lie/gqlhunter?style=flat-square)](https://github.com/bess1lie/gqlhunter/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](https://github.com/bess1lie/gqlhunter/pulls)

**GraphQL recon & analysis CLI for bug bounty programs.**

---

## 🚀 Demo

```bash
$ gqlhunter discover https://example.com --scope scope.yaml
╭───────────────── Discovered GraphQL Endpoints ─────────────────╮
│ URL                                        │ Status           │
├────────────────────────────────────────────┼──────────────────┤
│ https://example.com/graphql                │ 200 OK           │
│ https://example.com/api/graphql            │ 404 Not Found    │
│ https://example.com/graphiql               │ 200 OK           │
╰────────────────────────────────────────────┴──────────────────╯

$ gqlhunter scan https://example.com/graphql
╭────────────────────── Scan Summary ──────────────────────╮
│ Schema: 12 types, 8 queries, 3 mutations                │
│ Risk findings: 2 high, 1 medium, 3 low                  │
│ Auth: accessible without token                          │
╰──────────────────────────────────────────────────────────╯

$ gqlhunter dashboard --db gqlhunter.db
Dashboard started at http://127.0.0.1:8080
```

---

## ❓ Why gqlhunter?

GraphQL APIs expose the entire data model through a single endpoint. Manual testing means copy-pasting introspection queries, reading JSON schemas by hand, and guessing which fields are dangerous.

gqlhunter automates: endpoint discovery, schema introspection, risk classification, IDOR candidate detection, auth analysis, and change tracking.

| Feature | Manual | gqlhunter |
|---------|--------|-----------|
| Endpoint discovery | ❌ | ✅ |
| Introspection | Manual query | ✅ |
| Risk heuristics | ❌ | ✅ |
| IDOR candidates | ❌ | ✅ |
| Auth comparison | Manual | ✅ |
| Schema diff | ❌ | ✅ |
| SARIF export | ❌ | ✅ |

---

## ✨ Features

- **Discovery** — Scans 18 common GraphQL paths
- **Schema Analysis** — Full introspection with configurable depth
- **Risk Classification** — Field-name heuristics (delete*, admin*, reset*)
- **IDOR Detection** — Argument-based candidate detection
- **Auth Analysis** — Compares queries with and without credentials
- **Diff Engine** — Schema changes across scan runs
- **Dashboard** — Built-in web UI with scan history and filters
- **Export** — JSON (no tokens) and SARIF 2.1.0
- **Notifications** — Slack, Telegram, webhook templates

## 🛠️ Built With

- **Language:** Python 3.11+
- **CLI Framework:** Typer
- **Database:** SQLite
- **HTTP Client:** httpx
- **Reports:** Jinja2
- **Export:** SARIF 2.1.0
- **Deployment:** Docker

---

## 🏗️ Architecture

```mermaid
flowchart LR
    T[Target URL] --> D[Endpoint Discovery]
    D --> I[Introspection]
    I --> P[Schema Parser]
    P --> A[Risk Analyzer]
    P --> Q[Query Generator]
    P --> U[Auth Analyzer]
    A --> DB[(SQLite)]
    Q --> DB
    U --> DB
    DB --> R[Report]
    DB --> V[Dashboard]
    DB --> E[Export]
    DB --> N[Diff / Notify]
```

---

## ⚡ Quick Start

```bash
# From source
git clone https://github.com/bess1lie/gqlhunter.git
cd gqlhunter
pip install .

# Or Docker
docker build -t gqlhunter .
docker run --rm -v .:/app gqlhunter --help
```

### Full scan

```bash
gqlhunter scan https://example.com/graphql --scope scope.yaml
gqlhunter scan https://example.com/graphql --max-depth 5
```

---

## 📖 Commands

| Command | Purpose |
|---------|---------|
| `discover` | Find GraphQL endpoints |
| `scan` | Introspection + analysis + risk classification |
| `auth` | Compare authenticated vs anonymous responses |
| `variants` | Generate query variants |
| `report` | HTML or Markdown report |
| `export` | JSON or SARIF export |
| `diff` | Schema comparison across runs |
| `notify` | Slack / Telegram / Webhook |
| `dashboard` | Launch web dashboard |
| `batch` | Multi-target scan |

---

## 🗺️ Roadmap

| Feature | Status |
|---------|--------|
| Endpoint discovery | ✅ |
| Schema introspection | ✅ |
| Risk classification | ✅ |
| Auth analysis | ✅ |
| Schema diff | ✅ |
| Dashboard | ✅ |
| Batch diff over N runs | 🚧 |
| WebSocket subscription tester | 🔮 |
| VS Code extension | 🔮 |

---

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

MIT — see [LICENSE](LICENSE).

---

<p align="center">
  <a href="https://github.com/bess1lie/apihunter">🔍 apihunter</a> ·
  <a href="https://github.com/bess1lie/bounthunt">🎯 bounthunt</a> ·
  <a href="https://bess1lie.github.io">🌍 bess1lie.github.io</a>
</p>
