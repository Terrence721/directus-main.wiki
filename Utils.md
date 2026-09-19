`packages/utils` — a real, 61-function package, grown one function at a time against real need. `toBoolean` and `toArray` done so far, 27 tests, 100% coverage. Structured flat rather than the real source's `shared`/`node`/`browser` split — that split only earns its keep once there's an actual node- or browser-specific function to justify it.

See [`todo.md`](https://github.com/Terrence721/directus-main/blob/main/todo.md) for the full commit-by-commit log.
