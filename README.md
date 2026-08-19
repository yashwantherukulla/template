# template

Python 3.12 library scaffold using `uv`, Ruff, Pyright, and Prek.

Before writing code, rename the distribution in `pyproject.toml` and rename
`src/template` to the intended import package name. Update this README with the
project's purpose, installation instructions, and a small usage example.

## Development

```bash
uv sync
git commit -m "Describe the change"
```

The pre-commit hook formats, lints, and type-checks automatically. Run these
directly when you want feedback before committing:

```bash
uv run ruff format .
uv run ruff check --fix .
uv run pyright
```

## Tooling

- Python 3.12 is the default. Change it only for a real compatibility requirement.
- Ruff formats code and checks imports, common bugs, modern syntax, and
  straightforward simplifications.
- Pyright runs in strict mode over `src` and `tests`.
- Prek runs formatting, linting, and type checking before every commit.
- `uv.lock` is ignored by this template. Decide whether to commit it in a
  derived project based on that project's reproducibility requirements.

Keep `src/<package_name>/py.typed` when publishing a typed library.
