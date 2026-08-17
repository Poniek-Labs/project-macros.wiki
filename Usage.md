# Usage

This document explains how to run the Project Macros kernel, run the test suite, and try the default modules.

Prerequisites
- Python 3.12+
- (Optional) A virtual environment

Run tests

```bash
# from repository root
python -m pytest -q
```

Quick run (headless kernel)

```bash
python macros.py run
```

This starts the kernel, loads available modules from the `modules/` directory, prints loaded providers, then shuts down. This is a safe way to validate the kernel and module loading without a GUI.

GUI-less validation means use `python macros.py run`.

Inspect storage

Storage file defaults to `~/.config/poniek-labs/project-macros.sqlite3`. You can provide a custom path with the `--storage` option when running `macros.py`.

Developers
- Add modules under `modules/<module_name>/` with a `module.json` and `main.py` implementing `load(browser)`.
- See `docs/developer.md` for module manifest details and the public `browser` API available inside modules.

GUI run (Qt WebEngine)

```bash
python macros.py gui-web
```

This requires `PySide6` with `QtWebEngine` support. Install with:

```bash
python -m pip install PySide6
```

The `gui-web` command restores the last session on startup and saves open tabs when you close the window.