# xie-qiangepa-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m xie_qiangepa_kit.cli --help
```

```python
from xie_qiangepa_kit.core import XieQiangepaTool

tool = XieQiangepaTool()
print(tool)
```

## Layout

```
xie_qiangepa_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 xie-qiangepa
