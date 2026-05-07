# Contributing to PLF

Thanks for your interest in PromptLine Format.

## Ways to contribute

- **Use the format** — Build tools that read or write `.plf` files. Share your experience.
- **Report bugs** — Open an issue if the spec is ambiguous or the parser misbehaves.
- **Propose changes to the format** — Open a discussion issue first. Format changes go through a proposal process.
- **Submit code** — See the roadmap in README.md for areas that need work.

## Proposing format changes

PLF is a specification first, code second. Before implementing a format change:

1. Open an issue with the `format-proposal` label.
2. Describe the problem, proposed solution, and backward compatibility impact.
3. Include example PLF snippets showing before/after.
4. Wait for maintainer feedback before writing code.

## Development workflow

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature`
3. Write code and tests. The parser library (`plf/`) must maintain 100% round-trip fidelity.
4. Run tests: `python -m pytest tests/`
5. Open a pull request against `main`.

## Code standards

- Python 3.10+ with type annotations.
- Follow PEP 8.
- Use `dataclasses` for PLF schema objects.
- No external dependencies in the core `plf/` library (parser, writer, validator, query).
- External dependencies only in `pipeline/`, `vector/`, and `model_b/`.

## Format stability promise

Once PLF v1.0 is published as a formal spec (`spec/PLF_FORMAT_v1.0.md`), the format will follow semantic versioning:

- **MAJOR** — Breaking changes to the grammar or controlled vocabulary.
- **MINOR** — New track types or optional fields (backward compatible).
- **PATCH** — Clarifications, examples, documentation fixes.

## Questions?

Open a discussion issue.
