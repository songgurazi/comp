# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## Overview

This is a small, early-stage repository. It currently contains two standalone
sample files and no build system, dependency manifest, or test suite. Treat it
as a sandbox/scratch project rather than a structured application.

Several source files contain Korean text (greetings), so assume the project may
be authored in Korean — preserve existing Korean strings and encoding (UTF-8)
exactly when editing.

## Repository structure

```
.
├── comp.py    # Python script: prints a Korean greeting
└── a.html     # Single static HTML page with a Korean heading
```

- `comp.py` — a one-line Python script (`print(...)`). No dependencies, no
  arguments, no functions or classes.
- `a.html` — a minimal standalone HTML fragment. No CSS, JS, or external assets.

There is **no** package manager, virtualenv, lockfile, CI config, linter config,
or test directory at this time.

## Running the code

Run the Python script directly with a Python 3 interpreter:

```bash
python3 comp.py
```

Open the HTML file in a browser (no server required):

```bash
xdg-open a.html   # Linux
```

## Development workflow

- **Default branch:** `main`.
- **Active development branch:** `claude/claude-md-docs-038bqr` (changes are
  developed here and pushed to `origin`, not directly to `main`).
- Commit messages in history are short and may be in Korean (e.g. `1번`).
  Keep messages clear and descriptive; either language is fine.

Typical loop:

```bash
git add <files>
git commit -m "<message>"
git push -u origin claude/claude-md-docs-038bqr
```

## Conventions

- **Encoding:** All files are UTF-8. Do not mangle or re-encode Korean
  characters when editing.
- **Scope:** Keep changes minimal and self-contained — there is no framework or
  shared infrastructure to integrate with yet.
- **No tooling assumptions:** Do not introduce a build system, dependencies, or
  test framework unless explicitly requested. If the project grows, update this
  file to document the new structure, commands, and conventions.

## Notes for AI assistants

- This file should be kept in sync with the actual state of the repo. When you
  add real structure (dependencies, tests, build steps), revise the sections
  above rather than leaving them stale.
- Verify file contents before assuming behavior — the codebase is small enough
  to read in full.
