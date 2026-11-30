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

Files:
- Use `kebab-case` for filenames (e.g. `date-utils.ts`, `user-service.ts`, `validation-schema.ts`), unless the framework requires another name (e.g. `_app.tsx`, `[id].vue`, `+page.ts`)

Types and classes:
- Use `PascalCase` for classes and type-like names

Constants:
- Use `UPPER_SNAKE_CASE` only for primitives and frozen config known when writing the code (e.g. `API_BASE_URL`, `DEFAULT_LOCALE`, `MAX_RETRIES`)

Functions and methods:
- Use verb-first names for actions (e.g. `fetchUser`, `parseInput`, `sendEmail`)
- Use `get*` for side-effect-free non-boolean functions that retrieve or compute a value (e.g. `getCurrentTime`, `getUserName`, `getVisibleItem`)
- Prefix booleans and boolean-returning functions with `can`, `has`, `is`, or `should` (e.g. `canEdit`, `hasAccess`, `isReady`)

Variables and properties:
- Use `camelCase`
- Pluralize arrays and other collections (e.g. `errors`, `items`, `users`)
- Prefix unvalidated input with `raw` when the function derives a validated value from it (e.g. `rawBody`, `rawEmail`, `rawUrl`)
