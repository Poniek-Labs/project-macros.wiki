# Developer Guide

Architecture recap

- Kernel: small, stable core with services exposed via the `browser` API.
- Runtime: engine-agnostic interfaces in `runtime/interfaces/` with a Qt WebEngine reference in `runtime/qtwebengine/`.
- Modules: live under `modules/` and must provide `module.json` and `main.py`.

Module manifest

Example `module.json` fields:

- `id`: unique module id (string)
- `name`: human-friendly name
- `version`: semver
- `author`
- `license`
- `entry`: path to entry Python file relative to module root (e.g. `main.py`)
- `permissions`: optional list of permissions
- `provides`: list of capabilities provided

Module entry point

A module should implement a `load(browser)` function. `browser` is the global `BrowserAPI` instance with these attributes:

- `browser.events`
- `browser.tabs`
- `browser.storage`
- `browser.settings`
- `browser.profiles`
- `browser.modules`
- `browser.repositories`
- `browser.capabilities`
- `browser.permissions`
- `browser.sessions`

Example `main.py`:

```python
from typing import Any

def load(browser: Any) -> dict:
    browser.capabilities.register_provider("demo", {"name": "demo"})
    return {"loaded": True}
```

Tests

- Unit tests live in `tests/` and are run via `pytest`.

Adding a new module

1. Create `modules/<your_module>/` directory
2. Add `module.json` and `main.py`
3. Run `python macros.py run` to verify loading
