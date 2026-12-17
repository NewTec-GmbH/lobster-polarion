# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Process (V-model) — mandatory

The tool is developed strictly according to the V-model and every work result is reviewed (code review via PR).

- **Never skip ahead.** Only produce the artefacts of the current phase. Do not write architecture, code or tests before the
  requirements they are based on exist and were reviewed. Ask if unsure which phase is active (see the GitHub issues).
- Left side: SW requirements → SW architecture → implementation. There are no stakeholder requirements in this
  project; the structure follows [lobster-doxygen](https://github.com/NewTec-GmbH/lobster-doxygen).
  Right side: SW tests (verify SW requirements).
- One PR per feature; the PR contains the artefacts of the feature in the order of the V-model.
- Open questions are recorded in the `note` attribute with the prefix `Open issue:` and must be resolved in the review.

### Traceability

| Level                   | TRLC                                     | Traces to (field)                                                                    |
| ----------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------ |
| SW requirement          | `trlc/swe-req` (`SwReq`, `SwReqNonFunc`) | -                                                                                    |
| SW constraint           | `trlc/swe-req` (`SwConstraint`)          | -                                                                                    |
| SW architecture         | `trlc/swe-arch` (`SwArchSpec`)           | `satisfies` → SW requirements                                                        |
| SW test case            | `trlc/swe-test` (`SwTestCase`)           | `verifies` → `SwReq`                                                                 |
| Code                    | `src/lobster_polarion`                   | `# lobster-trace: SwRequirements.<id>`                                               |
| Test code               | `tests`                                  | `# lobster-trace: SwTests.<id>` + `record_property("lobster-trace", "SwTests.<id>")` |

The tracing policy is defined in the `trace` section of `trlcdoc.yaml` (levels, `requires`, `trace_to`); `trlcdoc`
creates the tracing report from it. Do not remove trace comments when modifying traced functions. Do not annotate a class *and* its methods — lobster-python ignores the method traces then.

## Development Setup

```bash
python -m venv .venv
source .venv/bin/activate          # Linux/macOS
# .venv\Scripts\activate.ps1       # Windows PowerShell

pip install -e .[dev]
```

## Common Commands

```bash
# Check TRLC model and requirements (once the trlc folder exists)
trlc --verify trlc

# Lint (must be clean — score 10.00/10, no warnings or errors tolerated)
pylint --rcfile=.pylintrc src/lobster_polarion tests

# Run all tests / a single test
pytest tests
pytest tests/test_cli.py::test_tc_help
```

The documentation (TRLC -> RST, LOBSTER tracing report, Sphinx) is built with `trlcdoc` as configured in
`trlcdoc.yaml`. The CI workflow `.github/workflows/test.yml` runs `pylint`, `pytest` (once tests exist) and the
documentation build on every pull request and on pushes to `main` and `develop`.

## Concept Reference

The tool concept shall be similar to lobster-codebeamer
(https://github.com/bmw-software-engineering/lobster/tree/main/packages/lobster-tool-codebeamer): JSON configuration file,
selection by query / tagged items / baseline, `refs` from item links, selectable LOBSTER schema. The repository structure and
Python code shall be similar to lobster-doxygen (https://github.com/NewTec-GmbH/lobster-doxygen).

## Coding Standards

- Follow `coding-guidelines/README.md`: PEP8, Google-style docstrings, max line length 120, autopep8 formatting.
- Review against `coding-guidelines/code-review-checklist.md`.
- Every function/method must have exactly one `return` statement.
- Every module, class, function, and method must have a docstring with all parameters and return value.
- Every Python file starts with a module docstring (incl. `Author:`), followed by the GPL v3 license header, then the section
  separator comments (`# Imports ***`, `# Variables ***`, `# Classes ***`, `# Functions ***`, `# Main ***`).
  Use the `template_lobster_polarion` VS Code snippet.
- Use the `logging` module — never `print()`.
- When releasing, update the version in `pyproject.toml`.

See the `/python-coding-standard` skill for the full workflow and file template.

## TRLC Language

TRLC (Treat Requirements Like Code) is the DSL used for requirement definitions (`.rsl`) and instances (`.trlc`).
Type definitions live in `trlc/model/`; requirement objects live in the further `trlc/` sub-folders.

Write `description`, `verification_criteria` and `note` texts in Markdown, they are rendered as Markdown in the
documentation. Otherwise the converted documentation contains long text blocks:

- Start a longer description with a **bold** short title.
- Use lists for enumerations, steps (numbered) and alternatives instead of long sentences.
- Use backticks for code elements: file names, commands, options, API methods, TRLC record names.
- Use **bold** for important terms and results, sparingly.
- Example: [trlc-doc swe-arch.trlc](https://github.com/nhjschulz/trlc-doc/blob/main/trlc/swe-arch/swe-arch.trlc).

See the `/trlc` skill for the full language reference and syntax rules.

## Commits

Commit messages follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format.
See the `/conventional-commit` skill.
