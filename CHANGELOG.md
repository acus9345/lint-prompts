# Changelog

## 0.1.1

- `--syntax` rejects unknown values, numeric flags reject empty, non-numeric and out-of-range values, and `varsFrom` must be `path/to/file.ts#TypeName`; each fails with a clear error instead of linting with a bad setting.

## 0.1.0

- First release: CLI, library and GitHub Action.
- Rules: unfilled-variable, unused-variable, misspelled-variable, syntax-mismatch, duplicate-instruction, contradicting-instruction, token-budget, invalid-json, unclosed-tag.
- Syntaxes: `{{x}}` (Mustache/Handlebars), Jinja, `{x}`, `${x}`.
- Config file with per-file globs, token budgets and `varsFrom` for TypeScript types.
