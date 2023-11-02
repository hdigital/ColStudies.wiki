# ColStudies code revision

A brief summary and notes about ColStudies code revisions in this repository.

## pyproject.toml

Add a `pyproject.toml` to include core meta data and project options.

- see [PEP 621 example](https://packaging.python.org/en/latest/specifications/declaring-project-metadata/#example)
  for meta data fields
- _name_ and _version_ are required

## requirements.in

Pin dependencies with [pip-tools](https://github.com/jazzband/pip-tools#requirements-from-requirementsin) defined in `requirements.in` in a `requirements.txt`file.

```sh
# install pip-tools
python -m pip install pip-tools

# install and upgrade dependencies
python -m piptools compile --generate-hashes --upgrade requirements.in

# sync installed packages with requirements.txt
python -m piptools sync
```

## dependabot.yml

Add security updates automatically for Python packages with [dependabot](https://docs.github.com/en/code-security/dependabot/dependabot-security-updates/configuring-dependabot-security-updates#managing-dependabot-security-updates-for-your-repositories) — see `dependabot.yml`.

## Ruff code quality tools

Use [Ruff](https://github.com/astral-sh/ruff) to [format](https://docs.astral.sh/ruff/formatter/) and [lint](https://docs.astral.sh/ruff/linter/) Python code.

```
python -m ruff format .

ruff check . --fix
```

## Zenodo metadata

Add [Zenodo metadata](https://developers.zenodo.org/#github) in `.zenodo.json`

## Readme update

Use VS-Code Markdown linter to correct Markdown issues.

Some minor restructuring of readme.

Add Python usage of project to readme.

