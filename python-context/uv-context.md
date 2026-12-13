# uv (Python package manager)

`uv` and `uvx` are installed in `/usr/local/bin`, so they work out of the box.
uv is an extremely fast, drop-in replacement for pip, pip-tools, pipx, virtualenv
and more, and it can also provision Python interpreters for you.

## IMPORTANT: installs are install-phase only — do NOT sync at runtime

This sandbox gates egress by phase. The package install domains (`pypi.org`,
`files.pythonhosted.org`, and the GitHub hosts serving Python builds) are open
**only during the install phase**, while the kit's create-time hook runs, and
are **blocked for the entire session**. This kit grants the running agent no
network egress of its own, so nothing uv does can reach a package index.

At create time, a hook scans every `uv.lock` under `$WORKSPACE_DIR` and runs
`uv sync --frozen` for each project, strictly from the lock as it exists on
`origin/main` (falling back to `origin/master`). That environment is what you
have. Do not try to install or resolve packages during the session — the
requests will be refused by the proxy, and `uv` will surface them as confusing
network errors:

- Do NOT run `uv sync`, `uv add`, `uv remove`, `uv pip install`, `uv tool
  install`, or anything that resolves or downloads packages.
- Do NOT run `uvx <tool>` for a tool that is not already cached — it fetches
  from PyPI at run time.
- Do NOT run `uv python install` — provision interpreters in the lockfile
  (`[tool.uv]` / `requires-python`) so the create-time sync fetches them.
- Plain `pip install`, `poetry install`, `pipenv install`, etc. are blocked by
  the same policy.

Instead, run with what is already installed:

```sh
# Run inside the project's synced environment (no network needed).
uv run python -c "import requests; print(requests.__version__)"
uv run pytest
uv run <entry-point>

# Or use the venv directly.
.venv/bin/python -m pytest
.venv/bin/python myscript.py
```

`uv run` normally re-checks the environment against `uv.lock`; after the
create-time sync the lock on disk is exactly the one the environment was built
from, so this check is a local no-op. If a project is missing its `.venv`
(the install hook skipped it — check the `[uv kit]` lines in the create log),
report that to the user instead of trying to sync it yourself.

If your task genuinely requires a dependency that is not installed, the
change is a repository change, not a sandbox change: propose a `pyproject.toml`
/ `uv.lock` update, have it reviewed and merged to the default branch, and it
will be installed when the sandbox is recreated. Never edit `uv.lock` by hand
to work around the block.

## Commands that are safe at runtime

```sh
uv --version
uv run <anything already installed>
uv tree                       # inspect the installed environment
uv pip list                   # what is in the current environment
uv python list                # interpreters already present
```

## Notes

- The kit ships the fully static musl builds of uv/uvx, so it runs on any base
  (glibc or musl) with no interpreter or libc dependency of its own.
- uv caches downloads under `$XDG_CACHE_HOME` / `~/.cache/uv`. The create-time
  sync populates it; at runtime that cache is read-only in practice since the
  install domains are closed.
- Runtime egress beyond the sandbox's own configuration is out of this kit's
  scope: if your session needs network access (a git remote, an API), that is
  configured on the workload or by the user, not by this kit.
