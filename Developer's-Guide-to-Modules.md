# Developing Modules for Project Macros

This guide explains how to build, test, and package modules for Project Macros. Modules provide capability providers (bookmarks, history, GUI components, etc.) and run in the context of the kernel.

## Module Layout

A module is a directory under `modules/` with at minimum:

- `manifest.json` — metadata and capability declarations
- `main.py` — module entrypoint (exports provider classes/functions)

Optional files:
- `ui/` — UI assets or QML for GUI-capable modules
- `tests/` — module unit tests
- `README.md` — module documentation

## manifest.json (example)

```json
{
  "name": "bookmarks",
  "version": "0.1.0",
  "description": "Bookmarks provider",
  "capabilities": ["bookmarks"],
  "author": "You <you@example.com>",
  "entry": "main.py"
}
```

## Capability Providers

Modules implement capabilities by exposing provider objects that match the capability contract. The `CapabilityManager` validates and registers providers at module load time.

- A provider should be a simple Python object (class instance or module-level functions) that implements the documented methods for the capability.
- Keep provider state minimal and persist data into `browser.storage` or via the `Storage` interface.

## Lifecycle

- Module `main.py` should export a well-known entry (e.g., `setup(kernel)` or a callable) that the `ModuleLoader` will call.
- Providers should support `start()` and `stop()` if they manage background work.
- Modules should register event handlers via `kernel.events.subscribe()` and clean them up on shutdown.

## Permissions

- If your module performs sensitive operations (file I/O, network calls), declare required permissions in the manifest and use `browser.permissions.request()` at runtime to ask for user consent.

## UI Modules

- GUI-capable modules should expose a provider that the default GUI can embed. The runtime provides platform-agnostic `BrowserView` interfaces.
- Prefer QWidgets/QWebEngine for web content and use `view.titleChanged`/`view.iconChanged` hooks to update the tab UI.

## Packaging & Distribution

- Keep module directories under `modules/` for local development.
- For distributable modules, package them as archives (zip) with a top-level manifest and code. `PackageManager` can install them into `modules/`.

## Testing

- Unit test providers' logic without starting the full GUI.
- Use pytest and provide fixtures to inject a fake `browser` API or a kernel instance with mocked services.

## Example: Bookmarks Module

See `modules/bookmarks/main.py` in the repo for a compact example. It registers a `BookmarksProvider` that offers `add`, `remove`, `list`, and `search` methods and persists to `browser.storage`.

## Best Practices

- Keep providers small and focused; prefer composition over one large provider.
- Avoid importing heavy GUI libraries at module import time; import lazily in functions that run only when GUI is active.
- Persist structured data under a module-specific prefix in `Storage` (e.g., `bookmarks:`).
- Document public provider methods in your `README.md` so other modules and the default GUI can integrate.

## Troubleshooting

- If module fails to load, check `kernel` logs and `ModuleLoader` exceptions.
- Validate `manifest.json` fields (name, version, capabilities, entry) for typos.
