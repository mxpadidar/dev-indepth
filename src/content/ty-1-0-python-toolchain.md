---
title: "How I’d set up a Python project now that ty has reached 1.0"
description: >-
  A one-line change makes Ruff happy and breaks the last working case
  in a Python script. Here's what ty can see that the linter misses.
tags: [python, python-tooling, type-checking]
relatedPosts: [asyncio-cooperative-scheduling]
draft: false
author: mxpadidar
publishedAt: 2026-12-18
heroImage: ../assets/hero-images/ty-1-0-python-toolchain.png
---

I've been waiting for ty to become stable, and I'm really happy it's finally here.

When Astral [released ty 1.0](https://astral.sh/blog/ty-1.0) on December 1 and recommended it for production, I knew what I'd reach for the next time I started a Python project. uv to manage Python and dependencies, Ruff to format and lint the code, and now ty for type checking and editor support.

A few years ago, that setup might have included Black, isort, Flake8 with a handful of plugins, and mypy. There were settings to keep in sync across `pyproject.toml` and `.flake8`, plugins to install everywhere, and, on larger projects, enough of a wait for a full type check to interrupt the work.

What excites me most about ty is getting that feedback while I'm still editing the line. Here's a case where I'd want it even on a ten-line script.

## Two complaints about the same line

Here's a small report generator that names each file after the offset of its first record. Each page holds 50 records.

```python
import os
from pathlib import Path


def page_path(page: int) -> Path:
    offset = (page - 1) * 50
    return Path(f"report-{offset}.csv")


print(page_path(os.getenv("PAGE", 1)))
```

Run it with no environment variable and it prints `report-0.csv`. Set `PAGE=2` and it fails before it gets to the second page.

```text
TypeError: unsupported operand type(s) for -: 'str' and 'int'
```

With Ruff 0.17.8 and ty 1.5.0, both tools complained about the last line. I think the most useful way to understand the difference is to fix just one complaint.

Ruff's [PLW1508 rule](https://docs.astral.sh/ruff/rules/invalid-envvar-default/) recognizes the call to `os.getenv`. An environment variable arrives as a string. The default is an integer. Ruff suggests using a string or `None` as the default, so let's try a string.

```python
print(page_path(os.getenv("PAGE", "1")))
```

Ruff passes. **Now the script fails even when `PAGE` is missing.**

ty's original diagnostic said it expected an `int` and found `str | Literal[1]`. That odd-looking type describes the two runs exactly. Python either gives us a string from the environment or returns the integer `1` we supplied. The edit removed the only case that worked. Now ty simply reports that it found a `str`.

To reach that conclusion, ty needs the signature of `os.getenv` from the standard library stubs and the parameter type of a function we wrote. Move `page_path` into another module and the relationship still matters. Ruff's rule would have the same advice even if we were passing the result to a function that wanted a string.

I'd convert the value where it enters the program.

```python
page = int(os.getenv("PAGE", "1"))
print(page_path(page))
```

Now `PAGE=2` produces `report-50.csv`. Whether page zero should be allowed is still a question for whoever owns the report.

## What ty can reuse while you edit

Mypy can catch this bug too. The part of ty I find particularly interesting is how it handles the next edit.

Astral built uv, Ruff and ty in Rust. Of the engineering decisions behind those tools, my favorite is one you can understand just by changing the example. Suppose I change the file extension from CSV to JSON. Which callers of `page_path` need their types checked again?

The function still accepts an integer and returns a `Path`. Callers that depend only on that signature can keep their previous results. Change the return annotation to `Path | None`, though, and a caller that immediately calls `.open()` deserves another look.

[ty's language server](https://docs.astral.sh/ty/features/language-server/) tracks dependencies down to individual definitions. That gives it a way to decide which results it can reuse. A fast cold run is useful in CI. In an editor I'd much rather avoid repeating work on every keystroke.

The production recommendation makes ty my starting choice for a new project. For an existing Django application, I'd first look at what its mypy plugins do. For example, a `Book` model can declare a foreign key with `related_name="books"`, and Django will make `author.books` available on the other side. [ty's Django support](https://docs.astral.sh/ty/features/third-party/django/) currently misses that reverse attribute, and [ty can't load mypy plugins](https://docs.astral.sh/ty/coming-from-mypy-or-pyright/).

I'd try a valid access and a deliberate typo like `author.bookz` with both checkers. If the new checker complains about both, silencing the warning on the valid line gets me a green build. It doesn't give me back the ability to tell those two cases apart. I'd keep mypy there. Nothing about using uv or Ruff makes that difficult.

## How I'd set up the project with uv and Ruff

Here's the whole setup I'd use for the report script. With [uv installed](https://docs.astral.sh/uv/getting-started/installation/), run the following commands.

```sh
uv init --app --no-package --python 3.12 report-cli
cd report-cli
uv add --dev ruff 'ty>=1,<2'
```

The report uses only the standard library, so its runtime dependencies are empty. The [development group](https://packaging.python.org/en/latest/specifications/dependency-groups/) is where Ruff and ty belong. The constraint `ty>=1,<2` allows any stable 1.x release. When I ran the command, uv selected 1.5.0 and recorded it in `uv.lock`. That's the version a teammate gets when they sync this checkout.

Keep the generated project metadata and add the Ruff settings. These are the relevant parts of my `pyproject.toml`.

```toml
[project]
name = "report-cli"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = []

[dependency-groups]
dev = ["ruff>=0.17.8", "ty>=1,<2"]

[tool.ruff]
line-length = 100

[tool.ruff.lint]
extend-select = ["I", "B"]
```

Ruff handles import sorting through its `I` lint rules. The `B` rules cover checks from flake8-bugbear. Both run alongside the defaults, so there's no separate plugin to install. Run the linter with fixes enabled before the formatter, since [formatting alone won't sort imports](https://docs.astral.sh/ruff/formatter/).

Put the first Python example in `main.py`. Try the two versions of the last line before applying the conversion. You can also move the `pathlib` import above `import os` to see the import sorter at work.

```sh
uv run ruff check --fix
uv run ruff format
uv run ty check
uv run python main.py
PAGE=2 uv run python main.py
```

The last command uses shell syntax for setting a variable for one process.

`uv add` already wrote the lockfile. I'd commit `pyproject.toml`, `uv.lock` and `.python-version` alongside the code. On a clean CI runner with uv installed, I'd run these checks.

```sh
uv sync --locked
uv run --locked ruff check
uv run --locked ruff format --check
uv run --locked ty check
```

[`uv sync --locked`](https://docs.astral.sh/uv/concepts/projects/sync/) fails if the lockfile needs updating. The remaining commands check the code without rewriting it.

## Bonus – Using ty as a Python language server in Neovim

The same ty executable we just ran in CI can also answer questions about the code under your cursor. With Neovim 0.11 or newer, you can configure its built-in LSP client directly. Here's a minimal `init.lua` setup for this project.

```lua
vim.lsp.config('ty', {
  cmd = { 'ty', 'server' },
  filetypes = { 'python' },
  root_markers = { 'pyproject.toml', 'ty.toml', '.git' },
})
vim.lsp.enable('ty')
```

If you already use a recent version of `nvim-lspconfig`, it [provides the configuration](https://docs.astral.sh/ty/editors/#neovim). You only need the last line.

Launch Neovim from the project directory through uv so that `ty` on its `PATH` comes from the project environment.

```sh
uv run --locked nvim main.py
```

Try replacing the last two lines of the corrected script with these.

```python
page = os.getenv("PAGE", 1)
print(page_path(page))
```

Put the cursor on `page` and press `K` for hover information with Neovim's default mappings. Change the default from `1` to `"1"` and check again. You can watch the type narrow to `str` while the diagnostic on the next line stays right where it belongs.

That's the part I'm happiest about. I can see why the fix is wrong before I even leave the editor.
