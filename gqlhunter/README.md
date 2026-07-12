# 🚀 gqlhunter — GraphQL Security Testing & Introspection

[![PyPI version](https://img.shields.io/pypi/v/gqlhunter.svg?color=purple)](https://pypi.org/project/gqlhunter/)
[![Python Version](https://img.shields.io/pypi/pyversions/gqlhunter.svg)](https://pypi.org/project/gqlhunter/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://img.shields.io/github/actions/workflow/status/bess1lie/gqlhunter/ci.yml?branch=main)](https://github.com/bess1lie/gqlhunter/actions)
[![Code Coverage](https://img.shields.io/badge/coverage-90%25-green)](https://github.com/bess1lie/gqlhunter)
[![Style: Black](https://img.shields.io/badge/style-black-blue)](https://github.com/psf/black)
[![Type: Mypy](https://img.shields.io/badge/type-mypy-blue)](https://github.com/python/mypy)
[![Security: Bandit](https://img.shields.io/badge/security-bandit-red)](https://github.com/PyCQA/bandit)
[![Stars](https://img.shields.io/github/stars/bess1lie/gqlhunter?style=social)](https://github.com/bess1lie/gqlhunter/stargazers)
[![Issues](https://img.shields.io/github/issues/bess1lie/gqlhunter?style=social)](https://github.com/bess1lie/gqlhunter/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/bess1lie/gqlhunter/pulls)

**Advanced GraphQL security testing tool.**  
*Introspect · Fuzz · Analyze — uncover hidden vulnerabilities in GraphQL APIs.*

---

## 🚀 Demo

```bash
$ gqlhunter introspect https://api.example.com/graphql

🔍 Starting introspection...
[SUCCESS] Schema extracted successfully!
[INFO] Found 12 Types, 45 Queries, 12 Mutations, 5 Subscriptions

$ gqlhunter fuzz https://api.example.com/graphql --depth 5

🛡️ Fuzzing GraphQL queries...
[INFO] Testing field complexity...
[INFO] Testing circular dependencies...
[WARNING] Potential depth vulnerability detected!
[CRITICAL] Insecure introspection enabled.

$ gqlhunter report --format markdown

📊 Generating GraphQL security report...
✅ Report saved to reports/gql_audit_2023_07_12.md
```

---

## ❓ Why gqlhunter?

Testing GraphQL APIs requires specialized knowledge. Traditional web scanners often miss the intricacies of GraphQL.

| Feature | Standard Web Scanners | **gqlhunter** |
| :--- | :--- | :--- |
| **GraphQL Schema Awareness** | Low (treats as POST) | **High (Deep Introspection)** |
| **Complexity Analysis** | None | **Built-in (Depth & Complexity)** |
| **Fuzzing Capabilities** | Generic | **GraphQL-specific (Query/Mutation)** |
| **Field-level Discovery** | Limited | **Full Schema Mapping** |
| **Automation** | Manual/Complex | **Native (One-command scans)** |

---

## ✨ Key Features

### 🔍 Advanced Introspection
Automatically extracts the entire GraphQL schema, including all types, queries, mutations, and subscriptions.

### 🧪 Intelligent Fuzzing
Goes beyond simple input fuzzing. Tests for:
- **Query Complexity** (DoS via resource exhaustion)
- **Circular Dependencies** (DoS via infinite recursion)
- **Field-level vulnerabilities**
- **Authorization bypasses**

### 📊 Schema Analysis
Visualizes and analyzes the schema structure to find hidden or poorly protected data exposure points.

### 🛡️ Security Auditing
Automated checks for common GraphQL pitfalls:
- **Introspection enabled** (should often be disabled in production)
- **Insecure field access**
- **Improper error handling** (leaking sensitive stack traces)

### 📋 Professional Reporting
Generate detailed, actionable reports in **Markdown** or **HTML** formats, perfect for bug bounty submissions.

---

## 🏗️ Architecture

```mermaid
graph TD
    A[User Command] --> B[CLI Parser]
    B --> C{Task Selector}
    C -->|Introspect| D[Introspection Engine]
    C -->|Fuzz| E[Fuzzing Engine]
    C -->|Analyze| F[Schema Analyzer]
    
    D -->|Extract| G[GraphQL Schema]
    G -->|Feed| E
    G -->|Feed| F
    
    E -->|Identify| H[Vulnerabilities]
    F -->|Identify| I[Weaknesses]
    
    H --> J[Result Aggregator]
    I --> J
    J --> K[Reporting Engine]
    K -->|Output| L[HTML/Markdown Report]
```

---

## ⚡ Quick Start

### Prerequisites
- Python 3.11+

### Installation

```bash
pip install gqlhunter
```

### Usage

1. **Introspect a schema:**
   ```bash
   gqlhunter introspect https://api.example.com/graphql
   ```

2. **Run a full security fuzzing scan:**
   ```bash
   gqlhunter fuzz https://api.example.com/graphql --depth 5
   ```

3. **Generate a report:**
   ```bash
   gqlhunter report --format markdown
   ```

---

## 🗺️ Roadmap

| Feature | Status |
| :--- | :--- |
| Introspection Engine | ✅ Completed |
| Query Complexity Testing | ✅ Completed |
| Circular Dependency Detection | ✅ Completed |
| Automated Report Generation | ✅ Completed |
| Real-time Schema Visualizer | 🚧 In Progress |
| CI/CD Integration | 🔮 Planned |

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to submit PRs.

## 🛡️ Security

If you find a vulnerability, please do not report it publicly. Send an email to [your-email@example.com] or open a private issue.

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
