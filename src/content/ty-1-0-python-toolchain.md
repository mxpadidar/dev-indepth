---
title: "How I’d set up a Python project now that ty has reached 1.0"
description: >-
  Ruff and uv have taken much of the coordination out of Python tooling.
  A script that breaks only when you set an environment variable shows
  why I’d add ty to the mix.
tags: [python, python-tooling, type-checking]
relatedPosts: [asyncio-cooperative-scheduling]
draft: true
author: mxpadidar
publishedAt: 2026-12-18
heroImage: ../assets/hero-images/ty-1-0-python-toolchain.png
---

I've been waiting for ty to reach 1.0. When Astral [announced the release](https://astral.sh/blog/ty-1.0) on December 1 and recommended it for production, I started thinking about what I'd put in a new Python project today.

One of the first things I'd leave out is a line I quite like.

```toml
[tool.isort]
profile = "black"
```

There's a small piece of Python tooling history in that setting.

## Why an import sorter needs to know about a formatter

Suppose you add a name to a long `from ... import ...` statement. Sorting the names is easy. Now the line is too long. Do you put as many names as possible on each line? One per line? Where does the closing parenthesis go?

Those sound like questions for Black. But isort has to write the import back to the file, so it needs answers too. If you run isort followed by Black, Black can undo part of what isort just did. Run isort again and you can get another diff without touching the code yourself.

The [Black profile](https://pycqa.github.io/isort/docs/configuration/black_compatibility.html) lets you adopt a compatible set of choices in one line. I like that someone solved this once for everyone.

Now imagine that the same project uses Flake8 with flake8-bugbear and mypy. A perfectly reasonable configuration might look like this.

```toml
[tool.black]
line-length = 100

[tool.isort]
profile = "black"
line_length = 100

[tool.mypy]
python_version = "3.12"
```

There's also a `.flake8` file, since [Flake8 reads INI configuration](https://flake8.pycqa.org/en/latest/user/configuration.html).

```ini
[flake8]
max-line-length = 100
extend-select = B
```

Even after agreeing on 100 everywhere, you still have a decision to make. If a string literal is too long, Black may leave it alone. Should Flake8 fail the build over it?

That distinction survives a move to Ruff. I can set the line length once, enable import sorting with the `I` rules and pick up Ruff's implementations of Bugbear checks with `B`. I can also leave the line-length check, `E501`, disabled. That's what I'd do. I'm happy for the formatter to aim for 100 characters and occasionally go over.

What disappears is the work of getting independently released tools to agree on how to rewrite the same import. I still run [two commands](https://docs.astral.sh/ruff/formatter/). `ruff check --fix` sorts imports when enabled, then `ruff format` formats the result.

## What happens on the next checkout?

There's a question the old configuration leaves unanswered. Which version of flake8-bugbear did we install?

That's surprisingly important. A Flake8 configuration can select checks from a plugin that nobody installed on the new machine. There may be fewer warnings, and the command can still succeed.

A team using pip could keep a pinned set of development requirements and install it in a fresh virtual environment. Tools like pip-tools could generate those pins. The interesting part of uv for me is what happens after that first install.

Suppose I remove a dependency from the requirements file and run `pip install -r requirements.txt` again. The package can stay in my environment. An import I forgot to remove still works locally. The first person to discover the mistake may be whoever builds the next clean environment.

By default, [`uv sync` performs an exact sync](https://docs.astral.sh/uv/concepts/projects/sync/). If nothing else needs that package and it falls out of the selected dependencies, uv removes it from the project environment. I can expose the stale import without deleting my virtual environment. This is a reason to run `uv sync` after switching branches even if I haven't added anything.

Python's packaging standards deserve some credit here. Black, isort and mypy could already share `pyproject.toml`. More recently, [dependency groups](https://packaging.python.org/en/latest/specifications/dependency-groups/) gave us a standard place to declare development tools without making everyone who installs a library download its formatter.

I can now review the project at two levels. In `pyproject.toml` I can see that we're willing to use any ty release from 1.0 up to 2.0. In `uv.lock` I can see exactly which release we'll get on a fresh checkout. That distinction mattered when I tried the example below. The release that prompted this post was 1.0. The version uv installed was already 1.5.0.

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

## Why I wanted ty to get here

Mypy can catch this bug too. What interests me about ty is how quickly it can keep checking those relationships while I'm changing the code.

Astral built uv, Ruff and ty in Rust. Of the engineering decisions behind those tools, my favorite is one you can understand just by changing the example. Suppose I change the file extension from CSV to JSON. Which callers of `page_path` need their types checked again?

The function still accepts an integer and returns a `Path`. Callers that depend only on that signature can keep their previous results. Change the return annotation to `Path | None`, though, and a caller that immediately calls `.open()` deserves another look.

[ty's language server](https://docs.astral.sh/ty/features/language-server/) tracks dependencies down to individual definitions. That gives it a way to decide which results it can reuse. A fast cold run is useful in CI. In an editor I'd much rather avoid repeating work on every keystroke.

The production recommendation makes ty my starting choice for a new project. For an existing Django application, I'd first look at what its mypy plugins do. For example, a `Book` model can declare a foreign key with `related_name="books"`, and Django will make `author.books` available on the other side. [ty's Django support](https://docs.astral.sh/ty/features/third-party/django/) currently misses that reverse attribute, and [ty can't load mypy plugins](https://docs.astral.sh/ty/coming-from-mypy-or-pyright/).

I'd try a valid access and a deliberate typo like `author.bookz` with both checkers. If the new checker complains about both, silencing the warning on the valid line gets me a green build. It doesn't give me back the ability to tell those two cases apart. I'd keep mypy there. Nothing about using uv or Ruff makes that difficult.

## Starting the project

Here's the whole setup I'd use for the report script. With [uv installed](https://docs.astral.sh/uv/getting-started/installation/), run the following commands.

```sh
uv init --app --no-package --python 3.12 report-cli
cd report-cli
uv add --dev ruff 'ty>=1,<2'
```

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

Put the first Python example in `main.py`. Try the two versions of the last line before applying the conversion. You can also move the `pathlib` import above `import os` to see the import sorter at work.

```sh
uv run ruff check --fix
uv run ruff format
uv run ty check
uv run python main.py
PAGE=2 uv run python main.py
```

The last command uses shell syntax for setting a variable for one process. In the editor, select the project's `.venv` and enable the [ty language server](https://docs.astral.sh/ty/editors/). Try changing the default while watching the inferred type.

`uv add` already wrote the lockfile. I'd commit `pyproject.toml`, `uv.lock` and `.python-version` alongside the code. On a clean CI runner with uv installed, I'd run these checks.

```sh
uv sync --locked
uv run --locked ruff check
uv run --locked ruff format --check
uv run --locked ty check
```

The first command fails if the lockfile needs updating. The others check the code without rewriting it.

What I like most about this setup is what someone can learn from the first pull request. They can see which Python versions the project supports, which checks we've chosen and which versions ran. And if they wonder why a script this small needs a type checker, they can try the two defaults in the original example and watch the linter go green just as the last working case breaks.
