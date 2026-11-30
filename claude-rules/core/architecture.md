---
paths:
  - "**/*.cjs"
  - "**/*.js"
  - "**/*.jsx"
  - "**/*.mjs"
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.vue"
---

When the project (e.g. in `CLAUDE.md`) or its framework defines an architecture, follow it instead.

Business logic:
- Keep business logic (e.g. calculations, decisions, validation) out of UI and I/O code (e.g. components, HTTP handlers, storage access)
- When a feature only fetches and displays data, it may call the data source directly

Dependencies:
- Pass external dependencies (e.g. geolocation, HTTP clients, storage) to business logic as arguments; do not add a dependency injection library