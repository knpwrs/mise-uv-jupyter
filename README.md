# mise-uv-jupyter

A Jupyter project that uses [mise](https://mise.jdx.dev) to pin [uv](https://docs.astral.sh/uv/), and uv to manage Python and the dependencies. It follows uv's [Jupyter guide](https://docs.astral.sh/uv/guides/integration/jupyter/).

## Setup

```sh
mise install    # installs the pinned uv
mise run sync   # uv sync: creates .venv with Python 3.14, JupyterLab and ipykernel
```

## Use

```sh
mise run lab    # uv run jupyter lab
```

mise activates uv's `.venv` in this directory (`python.uv_venv_auto` in `mise.toml`), so `python`, `jupyter` and other installed tools are on your `PATH` without `uv run`. Run `mise run sync` first so the `.venv` exists.

Notebooks run on the project's `.venv`, so anything added with `uv add <package>` can be imported. To install a package from inside a notebook, use `!uv add <package>` (it updates `pyproject.toml` and `uv.lock`), or `%pip install <package>` for a one-off that isn't recorded.

### VS Code and other editors

Point the editor's kernel picker at `.venv/bin/python`. `ipykernel` is already a dev dependency.
