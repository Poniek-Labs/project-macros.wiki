# Getting Started

1. Clone the repository:

```bash
git clone https://github.com/Poniek-Labs/project-macros.git
cd project-macros
```

2. (Optional) Create a virtual environment:

```bash
python -m venv .venv
source .venv/Scripts/activate   # Windows
# or
source .venv/bin/activate       # Linux/macOS
```

3. Install test requirements (for development):

```bash
python -m pip install -r requirements-dev.txt
```

4. Run the test suite:

```bash
python -m pytest -q
```

5. Run the headless kernel to verify module loading:

```bash
python macros.py run
```

If you want to develop a GUI module, see `docs/developer.md` for runtime interfaces and how to implement a `gui` provider.