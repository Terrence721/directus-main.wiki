`packages/constants` — the zero-dependency leaf of the real dependency graph (checked the real project's actual `package.json` dependencies fields, not guessed from names). `PERMISSION_ACTIONS` (the five CRUD+share actions) and `LOCAL_AUTH_DRIVER`, the latter wired into `packages/stores`' `useServerStore` as a real consumer rather than a speculative one. 2 tests, 100% coverage.

Grows only against real consumers as they come up, not ahead of time. See [`todo.md`](https://github.com/Terrence721/directus-main/blob/main/todo.md) for the full commit-by-commit log.
