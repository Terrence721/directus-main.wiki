A personal demonstration workspace: a Node.js/Vue 3/Yarn monorepo built one file at a time, taking the real, battle-tested Directus project as a reference point rather than a source to reproduce — redesigning is the default, not the exception. Not affiliated with the upstream [Directus](https://github.com/directus/directus) project or Monospace Inc.

This wiki is a set of short pointers, not a duplicate of the real documentation — each page states one thing worth knowing and links to the authoritative source (`todo.md`, the commit that did the work) rather than repeating it. For the full picture, start with [`README.md`](https://github.com/Terrence721/directus-main#readme) and [`todo.md`](https://github.com/Terrence721/directus-main/blob/main/todo.md) in the main repo.

## Packages

- [Stores](./Stores) — Pinia-based Vue stores: session, current user, server info, app-shell state
- [Constants](./Constants) — shared constant values with real consumers, grown just-in-time
- [Errors](./Errors) — a real `DirectusError` class hierarchy
- [System Data](./SystemData) — the real `types.ts` type surface: filters, permissions, collection/field/relation metadata
- [Utils](./Utils) — a real, 61-function package, started (`toBoolean`, `toArray`)

## App

- [App](./App) — the real, deployed Vue app: routing, auth, styling, live at [terrence721.github.io/directus-main/app](https://terrence721.github.io/directus-main/app/)

## Elsewhere

- [GitHub Project board](https://github.com/users/Terrence721/projects/6)
- [Issues](https://github.com/Terrence721/directus-main/issues)
