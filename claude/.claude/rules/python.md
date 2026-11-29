---
paths:
  - "**/*.py"
  - "**/pyproject.toml"
---

# Python

- Explicit checks over truthiness: `if len(xs) == 0`, not `if not xs`.
- `pytest.raises(ExnType)` without matching on the message.
- Unless the project has its own layout: `tests/unit/` for pure functions, `tests/integration/` for end-to-end checks against real outputs.
