# Kernel Development Guide

This page documents the architecture and development guidelines for the `kernel` component of Project Macros. It is intended for core contributors who need to extend or maintain the kernel.

## Overview

The kernel is the stable, minimal foundation that wires together services required by modules and runtimes. It exposes a single public `browser` API object used by modules and GUI layers. The kernel aims for a small trusted surface area and uses dependency injection to assemble services at startup.

## Responsibilities

- Bootstrap core services and lifecycle (startup/shutdown)
- Load and manage modules (discovery, validation, lifecycle)
- Provide persistent storage and session/profile management
- Manage capabilities and permission enforcement
- Route global events via the `EventBus`
- Expose `BrowserAPI` for modules to interact with runtime and kernel services

## Key Components

- `EventBus` (`kernel/events/bus.py`): Lightweight pub/sub for internal events. Use `emit`, `subscribe`, `unsubscribe` to communicate between services and modules.

- `Storage` (`kernel/storage/sqlite.py`): SQLite-backed JSON key/value store used for settings, provider data, and session snapshots. It centralizes serialization and provides query utilities.

- `ModuleLoader` (`kernel/modules/loader.py`): Discovers modules in the `modules` directory, validates manifest files, and loads module packages dynamically.

- `ModuleRegistry` (`kernel/modules/registry.py`): Tracks loaded modules, their metadata, and exported providers.

- `CapabilityManager` (`kernel/capabilities/manager.py`): Registers and exposes capability providers. Modules declare which capability they implement and the manager restricts access to capability contracts.

- `PermissionsManager` (`kernel/permissions/manager.py`): Centralized policy for dangerous operations. UI layers should ask for approval through `PermissionsManager` before granting escalate-worthy permissions.

- `ProfileManager` and `SessionManager` (`kernel/profiles/*`, `kernel/sessions/manager.py`): Manage user profiles and snapshot/restore session state (tabs, windows, active tab).

- `TabManager`, `WindowManager` & `CookieManager`: Lightweight bookkeeping for tabs, windows, and cookies. Tabs are persisted as dataclasses and saved in session snapshots.

- `PackageManager` & `RepositoryManager`: Stubs for package installation and repository-backed module distribution. They validate manifests before installing modules into `modules/`.

- `SettingsManager`: Centralized settings interface stored in `Storage`.

- `BrowserAPI` (`kernel/browser_api.py`): The single exported API object attached to the kernel. Modules import `browser` and call methods exposed there. Keep this surface small and stable.

## Startup & Shutdown

- `Kernel.startup()`: Initializes services in dependency order, sets up `browser` bindings.
- `Kernel.load_modules()`: Load discovered modules and register their providers with `CapabilityManager`.
- `Kernel.shutdown()`: Gracefully stop services, flush storage, and save session snapshots.

## Module Interaction Patterns

- Modules should never import kernel internals directly. Use `from kernel.browser_api import browser` to interact with kernel services.
- For long-running or background work, modules should register to `EventBus` or use the provided manager APIs.
- Respect permissions for operations that touch the filesystem, network, or user data.

## Persistence and Migrations

- The storage schema is intentionally minimal (JSON-serialized values). If you need schema migration, provide a migration path in `Storage` and include version checks in startup.

## Concurrency

- The kernel is single-threaded by default. If you introduce background threads, ensure thread-safety when accessing `Storage` or `EventBus`.

## Testing

- Use pytest located in `tests/`.
- Keep kernel tests focused on service wiring and state transitions (startup, module loading, save/restore).
- Mock external dependencies (network, filesystem) where appropriate.

## Debugging Tips

- Use `kernel.events.emit("debug.info", {...})` to log structured debug information consumed by any debug listener.
- Session snapshots are stored via `SessionManager` — inspect snapshots to reproduce UI states.

## Adding Core Services

1. Create the service class under `kernel/` and add an interface where appropriate.
2. Register initialization and shutdown hooks in `Kernel.startup()` and `Kernel.shutdown()`.
3. Add tests under `tests/` demonstrating lifecycle behavior.
4. Update `developer_kernel.md` with the new service documentation.

## File References

- Kernel root: `kernel/`
- Browser API: `kernel/browser_api.py`
- Event bus: `kernel/events/bus.py`
- Storage: `kernel/storage/sqlite.py`
- Sessions: `kernel/sessions/manager.py`
- Modules: `kernel/modules/`

