<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg">
  <img src="docs/banner-light.svg" alt="gqlhunter — GraphQL Security Testing & Introspection" width="100%">
</picture>

[![Python](https://img.shields.io/badge/Python-3.11+-FAF9F6?style=flat-square&logo=python&logoColor=4F46E5&labelColor=FAF9F6)](https://pypi.org/project/gqlhunter/)
[![License: MIT](https://img.shields.io/badge/License-MIT-FAF9F6?style=flat-square&labelColor=FAF9F6&color=E7E5E4)](https://opensource.org/licenses/MIT)
[![Build](https://img.shields.io/github/actions/workflow/status/bess1lie/gqlhunter/ci.yml?branch=main&style=flat-square&logo=github&labelColor=FAF9F6&color=4F46E5)](https://github.com/bess1lie/gqlhunter/actions)
[![Coverage](https://img.shields.io/badge/coverage-90%25-FAF9F6?style=flat-square&labelColor=FAF9F6&color=4F46E5)](https://github.com/bess1lie/gqlhunter)
[![Stars](https://img.shields.io/github/stars/bess1lie/gqlhunter?style=flat-square&labelColor=FAF9F6&color=4F46E5)](https://github.com/bess1lie/gqlhunter/stargazers)
[![Downloads](https://img.shields.io/pypi/dm/gqlhunter?style=flat-square&labelColor=FAF9F6&color=4F46E5)](https://pypi.org/project/gqlhunter/)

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
