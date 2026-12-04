# Vendored third-party code

## tradingview_screener 3.2.2

- **Upstream:** `tradingview-screener` by Shneor Elmaleh, MIT License (see
  [tradingview_screener/LICENSE](tradingview_screener/LICENSE)).
  Formerly at https://pypi.org/project/tradingview-screener/ and
  https://github.com/shner-elmo/TradingView-Screener.
- **Why it is vendored:** by 4 Dec 2026 the package had been removed from PyPI and its
  GitHub repository was gone, so `pip install tradingview-screener==3.2.2` failed and
  tvreport could not be installed. tvreport depended on exactly that version.
- **Where the copy came from:** an installed 3.2.2 wheel in a local environment. Before
  copying, all 12 hashed files were checked against the wheel's `RECORD` (pip's
  install record): none had been modified since installation.
- **Changes from upstream:** one only. The package's absolute self-imports
  (`from tradingview_screener.query import ...`) were changed to relative imports
  (`from .query import ...`) so it works inside `tvreport._vendor`. Nothing else was
  edited; a docstring example still shows the original import.
- **Not linted or type-checked** by this repository's ruff and strict mypy settings
  (see `pyproject.toml`), so the code stays exactly as published.
- **Its dependencies**, `pandas>=2,<4` and `requests>=2,<3`, are pinned in
  `requirements.txt` already.

SHA-256 of the vendored files after the import change:

```
    __init__.py    sha256 459850fe69d1d7908e80c30ca2fd7c52df952537ffbb531597a184984151c64e
    column.py      sha256 07a646ab2daf31bcf911cdc47a0c3d1670beeaaa7bd744baa7177ae3e1bdc7ba
    models.py      sha256 246e4fa5d3e8f8828d070041a5ea35e8b2bfecc581f76fda6f161ea08a4c7efb
    query.py       sha256 6bddabb9cb47e775bc568b0168e89f7be0ccaebbda3236ac63d4f759f4388b16
    screeners.py   sha256 3e0d45dd525c71ff6083d12053d121303174d6a5f271e9a8e18fdd13a62f5987
    util.py        sha256 0e23ab4e4e1d97f6c128b75d090eeca4a759d9d8e4e19afecd7cbca7806d88ae
```

Updating: there is no upstream to update from. If TradingView changes its scanner
endpoint, fix it here and record the change in this file.
