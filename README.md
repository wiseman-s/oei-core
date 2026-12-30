# OEI Core

[![CI](https://github.com/wiseman-s/oei-core/actions/workflows/ci.yml/badge.svg)](https://github.com/wiseman-s/oei-core/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/badge/pypi-oei--core-blue)](https://pypi.org/project/oei-core/)
[![License](https://img.shields.io/badge/license-Apache--2.0-green)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-blue)](pyproject.toml)
[![Docker](https://img.shields.io/badge/docker-ready-blue)](Dockerfile)

**Open Energy Intelligence Core** is an open-source integration and validation engine for energy data. It maps heterogeneous CSV and JSON energy datasets into a shared schema, validates them, records provenance and exports harmonised
results through a Python library and a CLI, with a REST API for quality checks.

- Status: `0.2.2` (beta)
- Licence: Apache-2.0
- Python: 3.10+
- Starting point: Kenya; developed on Windows 11, local-first, zero-cost development
- Long-term ambition: a globally reusable Digital Public Good for the energy sector

## Why

Energy information is scattered across spreadsheets, databases, reports and modelling tools. Data uses different column names, units, time intervals, geographic references and definitions. This makes it hard to combine datasets, check completeness, prepare model inputs, trace results back to sources or reproduce an analysis.

OEI provides a shared integration and validation layer. It does not replace specialist modelling software such as PyPSA or OSeMOSYS; it connects to them.

## Install

```bash
python -m pip install oei-core
```

## Command line

You need a source dataset and a YAML mapping file.

```bash
oei harmonise data.csv mapping.yaml --record
oei adapt data.csv mapping.yaml --adapter osemosys
oei provenance-list
oei provenance-show 1
```

`harmonise` writes CSV to `exports/` by default; add `--json` for JSON. Run `oei --help` for all options.

## REST API

```bash
uvicorn oei.api.app:app --host 127.0.0.1
```

- `GET /v1/health`
- `POST /v1/harmonise` returns a quality summary and source hash

**Security:** the API has no authentication and reads file paths on the server. Run it only on your own machine; do not expose it to a network.

## Development

```bash
git clone https://github.com/wiseman-s/oei-core.git
cd oei-core
python -m pip install -e ".[dev]"
pytest
```

## Digital Public Good

- [SDG relevance](docs/dpg/sdg-relevance.md) (SDG 7)
- [Ownership](OWNERSHIP.md)
- [Privacy](PRIVACY.md)

## Project

- [Contributing](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

## Licence

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
