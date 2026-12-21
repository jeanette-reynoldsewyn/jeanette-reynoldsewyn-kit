# jeanette-reynoldsewyn-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m jeanette_reynoldsewyn_kit.cli --help
```

```python
from jeanette_reynoldsewyn_kit.core import JeanetteReynoldsewynTool

tool = JeanetteReynoldsewynTool()
print(tool)
```

## Layout

```
jeanette_reynoldsewyn_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 jeanette-reynoldsewyn
