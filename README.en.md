# gqlhunter

[Русский](README.md) · **English**

gqlhunter helps application security reviewers inspect authorized GraphQL services and compare schema observations between runs. The CLI keeps results in SQLite and offers reports, exports and a local dashboard.

**Published release:** [v0.3.0](https://github.com/bess1lie/gqlhunter/releases/tag/v0.3.0) · Python 3.11+ · [MIT](LICENSE)

## Review the output

- Compare accessible schemas and identify added, removed or changed definitions.
- Inspect observations about authentication and schema risk in HTML or Markdown.
- Export results as JSON or SARIF to review alongside other evidence.

The [dashboard preview](screenshots/dashboard-preview.png) shows run history. The [report preview](screenshots/report-preview.png) shows how observations are presented.

## Installation

The published package is [gqlhunter on PyPI](https://pypi.org/project/gqlhunter/). See the [installation reference](docs/installation.md) for supported environments.

```sh
pipx install gqlhunter
```

## Authorization and limits

Only review systems you own or have explicit permission from the owner to assess. Schema visibility can depend on the caller's permissions and server configuration. Risk labels are heuristic and require manual review. An inaccessible schema limits what the report can conclude.

[Changelog](CHANGELOG.md) · [CI workflow](.github/workflows/ci.yml) · [Security policy](SECURITY.md)
