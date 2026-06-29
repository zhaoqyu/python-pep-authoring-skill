# python/peps Repository Validation

Use this when preparing a PEP PR, diagnosing CI, or deciding which local checks to run.

Source snapshot: `python/peps` commit `63b05773e2b5e8355910df520e8cf319f70944be` from 2026-06-28.

## Repository Files To Inspect

- `README.rst`: overview, canonical links, local rendering summary.
- `CONTRIBUTING.rst`: contribution process, PR templates, commit/PR naming, CLA, pre-commit, spelling.
- `peps/pep-0001.rst`: PEP process and policy.
- `peps/pep-0012.rst`: PEP template and reST rules.
- `peps/pep-0012/pep-NNNN.rst`: new PEP template source.
- `check-peps.py`: metadata and direct-link checker.
- `.pre-commit-config.yaml`: hooks used in local linting and CI.
- `Makefile`: validation, render, spellcheck, and test targets.

## Useful Commands

Run from the root of a `python/peps` checkout.

```bash
python check-peps.py peps/pep-NNNN.rst
```

Checks a single PEP for metadata and direct PEP/RFC link mistakes.

```bash
make lint
```

Installs pre-commit into the repository virtual environment if needed and runs hooks on all files.

```bash
pre-commit run
pre-commit run --all-files
```

Runs pre-commit only against modified files or against the full repo.

```bash
make spellcheck
pre-commit run --hook-stage manual codespell
pre-commit run --all-files --hook-stage manual codespell
```

Runs spelling checks.

```bash
make html
python build.py
```

Renders PEPs locally. The rendered output is under `build`.

```bash
python build.py --check-links
make linkcheck
```

Runs link checking. This is slower and can be affected by network issues.

## Local Build Setup

The official build docs assume Python 3.9 or later.

```bash
make venv
```

or, without `make`:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Then run:

```bash
make html
```

or:

```bash
python build.py
```

## check-peps.py Coverage

`check-peps.py` checks all PEP files if no filenames are passed, or only the specified PEP files when filenames are provided. It catches:

- missing required headers;
- duplicate or invalid headers;
- headers out of PEP 12 order;
- missing space after a header colon;
- invalid or empty `PEP`, `Title`, `Author`, `Sponsor`, `PEP-Delegate`, `Discussions-To`, `Status`, `Type`, `Topic`, `Requires`, `Created`, `Python-Version`, `Post-History`, `Replaces`, `Superseded-By`, and `Resolution` values;
- `Title` longer than 79 characters;
- author continuation lines missing commas or over-indented;
- invalid status/type/topic values;
- topic duplicates or unsorted topic lists;
- PEP references not separated by comma-space;
- invalid dates;
- direct links to PEPs or RFCs where `:pep:` or `:rfc:` roles should be used.

Use `python check-peps.py --detailed peps/pep-NNNN.rst` when line content is needed in diagnostics.

## Pre-Commit Hooks

The official hook suite includes:

- end-of-file, mixed-line-ending, trailing-whitespace, and merge-conflict checks;
- JSON, TOML, YAML checks;
- VCS permalink checks;
- Black for selected Python files;
- Ruff check/format for selected infrastructure files;
- Sphinx lint;
- reST backtick, inline-touching-normal, and directive-colon checks;
- codespell as a manual hook;
- local `check-peps.py`;
- release schedule regeneration when release management files change.

## PR And CI Expectations

- For every PR, Read the Docs creates rendered previews. Use the PR checks area and open the `docs/readthedocs.org:pep-previews` details link.
- Do not commit reST syntax errors that fail generation or create obvious rendering defects.
- If a local render differs from expected output, inspect `build/pep-NNNN.html`.
- If using the GitHub web flow, choose the repository PR template rather than a branch push URL that bypasses templates. The `gh pr create` flow can prompt for templates.
