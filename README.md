# luo-haoas-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m luo_haoas_kit.cli --help
```

```python
from luo_haoas_kit.core import LuoHaoasTool

tool = LuoHaoasTool()
print(tool)
```

## Layout

```
luo_haoas_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 luo-haoas
