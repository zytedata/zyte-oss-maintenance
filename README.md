# zyte-oss-maintenance

Shows which of our open-source Python projects are up to date with maintenance
practices, such as dropping end-of-life Python versions, linting with ruff, or
publishing to PyPI through trusted publishing.

- [`projects.toml`](projects.toml): the projects to check, in groups.
- [`oss_maint/checks/`](oss_maint/checks): the checks, each verifying a
  statement about a project, in groups of related checks (Python versions, packaging,
  linting, …), one module per group.
- [`REPORT.md`](REPORT.md): the latest report by check. It has the reference
  data that checks compare projects against, such as the latest Python
  version, a project × group summary, the projects with commits since their
  latest release, then per group the statements, a project × check table,
  and an explanation of every failure.
- [`PROJECTS.md`](PROJECTS.md): the same results by project, listing only
  what fails (and notes worth reading) in each.
- [`trusted-contributors.txt`](trusted-contributors.txt): the GitHub usernames
  that the [unattended-pr-guard](https://github.com/scrapy/unattended-pr-guard)
  action must never check, shared by all our repositories.

## Usage

Requires [uv](https://docs.astral.sh/uv/) and git.

```sh
uv run oss-maint report        # update checkouts, run everything, write the reports
uv run oss-maint checks        # list groups, checks and their statements
uv run oss-maint run -c python-versions -c ruff -p parsel -p w3lib   # print results for a subset
uv run oss-maint sync          # only update checkouts
```

Projects are shallow-cloned from the default branch on GitHub into
`.cache/repos/`. `run` and `report` update the checkouts first unless you pass
`--no-sync`. Syncing also deletes checkouts of projects no longer in
`projects.toml`.

The reports are refreshed weekly by the [Update the report](.github/workflows/report.yml)
workflow, which commits them if anything other than the generation date
changed; it can also be run manually from the Actions tab. To refresh them
locally, run `uv run oss-maint report` and commit `REPORT.md` and
`PROJECTS.md`.

## Adding a project

Add its GitHub `owner/name` to the `repos` of one of the `[[groups]]` in
`projects.toml`; the report shows projects by group. If a check, or a
whole group, does not apply to a project, add an exemption with the reason,
which the report shows as "not applicable":

```toml
[skip."scrapy/sphinx-scrapy"]
py-typed = "Sphinx extension, has no public Python API."
```

`python` exempts a project from every check that only applies to Python code,
and `released` from every check that only applies to released projects;
`uv run oss-maint checks` lists checks with their tags.

## Adding a check

Add a function to the module of the relevant group in `oss_maint/checks/`,
decorated with the group's `check()` and the statement it verifies, which
describes the up-to-date state. The function name is the check ID
(`mypy_strict` → `mypy-strict`):

```python
@group.check("mypy runs in strict mode.")
def mypy_strict(repo: Repo) -> Result:
    mypy = (repo.pyproject or {}).get("tool", {}).get("mypy", {})
    if not mypy.get("strict"):
        return failed("no strict = true in [tool.mypy]")
    return passed()
```

Pass `tags={"released"}` to `check()` if the check only applies to released
projects, and `tags={"python"}` if it only applies to Python code, unless its
group already sets that tag (`Group(..., frozenset({"python"}))`).

`Repo` gives access to the checkout (`read_text()`, `exists()`, `glob()`) and
parsed metadata (`pyproject`, `project`, `dist_name`, `requires_python`,
`classifiers`, `has_sphinx_docs`, `supports_pypy`, `pre_commit_hooks`,
`workflows`, `workflow_steps()`; `workflow_strings` and `tox_strings` with all
strings from workflows and tox config, without comments, and `tox_envs` with
those of each tox environment; `tox_env_in_ci()` to tell if workflows run a tox
environment; and `ci_python_versions` and `ci_pypy_versions` mentioned there).
Return `failed()` with a short reason, `passed()` (optionally with a note worth
reading), or `not_applicable()` with a reason, e.g. for docs checks on
projects without docs. Exceptions are reported as check errors.

Informational checks, added with `@group.info(...)`, report a fact instead of
passing or failing: the function returns a bool, shown as "yes" or "no", or a
value to show, e.g. the license, None for "no", or a `Result`, e.g.
`not_applicable()`. They show facts that other
checks depend on, e.g. `has-sphinx-docs` next to the docs linters, or are
useful to see in the report.

If a check compares projects against a value that is the same for all of
them, e.g. the latest release of a tool, add a fact with `@group.fact(label)`
on a function returning that value as a string. Facts are listed under
"Reference data" at the start of the report.

To add a group, create a module with `group = Group("id", "Title")` and add
`group` to `GROUPS` in `oss_maint/checks/__init__.py`, which sets the report
order. Group and check IDs must be unique together.

Python and PyPy version data (see `oss_maint/pythons.py`) comes from
[endoflife.date](https://endoflife.date/python) (release and EOL dates),
[python.org](https://www.python.org/api/v2/downloads/release/) (release
candidates, and new releases that endoflife.date does not list yet) and
[PyPy's `versions.json`](https://downloads.python.org/pypy/versions.json)
(the Python versions of each PyPy release). Release data of projects and of
the tools of pre-commit hooks (see `oss_maint/pypi.py`) comes from the
[PyPI JSON API](https://docs.pypi.org/api/json/). Public members of GitHub
organizations (see `oss_maint/github.py`) come from the
[GitHub REST API](https://docs.github.com/en/rest/orgs/members#list-public-organization-members),
unauthenticated.

## Development

```sh
uv run tox                  # tests, pre-commit and pyrefly
uv run tox -e py            # or one of them: py, pre-commit, pyrefly
```
