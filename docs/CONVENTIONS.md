# Conventions

No source files were detected in the scanned tree. The following conventions are recommended baseline standards for a library project:

## Naming

- Use `kebab-case` for file and directory names
- Use `PascalCase` for exported classes and types
- Use `camelCase` for functions, methods, and variables
- Prefix internal/private symbols with `_` if the language supports it

## Code Style

- Keep public API surface minimal and well-documented
- Export only what consumers need; keep internals private
- Write pure functions where possible to improve testability

## Documentation

- All public API members must have JSDoc/TSDoc/docstring comments
- Keep `docs/` updated with every API change
- Include usage examples in documentation

## Versioning

- Follow Semantic Versioning (SemVer): `MAJOR.MINOR.PATCH`
- Document breaking changes in a `CHANGELOG.md`

## Testing

- Aim for high unit test coverage of public API
- Add integration tests for complex behaviors
- Tests should live in a `tests/` or `__tests__/` directory at the root

## Git

- Use conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, `test:`
- One feature or fix per branch
- Branch naming: `feat/<slug>`, `fix/<slug>`