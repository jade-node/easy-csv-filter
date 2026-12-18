# easy-csv-filter

> Lightweight Python CLI utility (4c4163) for csv filter with clean stdout formatting.

## Installation

```bash
git clone https://github.com/jade-node/easy-csv-filter.git
cd easy-csv-filter
pip install .
```

## Usage

```bash
csv-filter --input "amber; alpha; ledger"
csv-filter --verbose
```

## Highlights

- Build `0.6.5` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 jade-node.
