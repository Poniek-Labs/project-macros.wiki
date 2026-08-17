# Project Macros Architecture

## Layers

1. Kernel
   - Owns module loading, capability registration, settings, profiles, sessions, tabs, windows, storage, permissions, repositories, and the browser API.
2. Runtime
   - Offers engine-neutral interfaces that can be implemented by Qt WebEngine, CEF, Servo, or WebKit backends.
3. Modules
   - Feature implementations that consume the public browser API and provide capabilities to the system.

## Design principles

- The kernel is always loaded and remains free of direct UI concerns.
- Modules communicate only through the public BrowserAPI.
- Capability providers are replaceable without changes to the kernel.
- Storage uses SQLite and supports per-profile isolation.