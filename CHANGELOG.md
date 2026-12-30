## v0.3.0 / 2026-12-30

- feat: use `@hapi/bourne` to parse JSON bodies, protecting against prototype pollution via `__proto__` keys
- feat: add `protoAction` option (`'remove'` default, `'error'`, `'ignore'`) to control how `__proto__` keys in JSON bodies are handled

## v0.2.0 / 2026-06-22

- feat: use `qs-esm` to parse urlencoded form bodies, supporting nested objects and arrays

## v0.1.3 / 2026-03-29

- fix: node compatibility

## v0.1.2 / 2026-02-12

- refactor: use tsdown instead of tsup
- chore(deps): update deps

## v0.1.1 / 2025-10-26

- fix(types): use HoaMiddleware

## v0.1.0 / 2025-10-11

- init
