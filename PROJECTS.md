# Maintenance report by project

Generated on 2026-12-07 with `oss-maint report`. Do not edit by hand. Lists failing checks and notes for each project; see [REPORT.md](REPORT.md) for all results.

## Scrapy and its deps

### scrapy/scrapy

[Repository](https://github.com/scrapy/scrapy) · commit [`d890731`](https://github.com/scrapy/scrapy/commit/d890731bd74d2da560df5d1e77e7004400fc1e82) · 45/50 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: yes · has-sphinx-docs: yes · latest-release: 2.20.0 (2026-11-06) · unreleased-changes: yes

**Dependencies**

- ❌ [`dependency-lower-bounds`](REPORT.md#dependency-lower-bounds): no lower bound: packaging, tldextract

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Linting**

- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`pr-guard-trusted-users`](REPORT.md#pr-guard-trusted-users): public members of trusted orgs: diogosuguimoto, kishan3

**Documentation**

- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapy/scrapy/wiki has pages

### scrapy/cssselect

[Repository](https://github.com/scrapy/cssselect) · commit [`38ee1a5`](https://github.com/scrapy/cssselect/commit/38ee1a56df5c50c58c19ca75be06e1141b88333b) · 38/48 checks passing

supports-pypy: yes · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: yes · has-sphinx-docs: yes · latest-release: 1.6.0 (2026-10-09) · unreleased-changes: yes

**Python versions**

- ❌ [`latest-pypy`](REPORT.md#latest-pypy): PyPy 3.12 not found in CI workflows or tox config
- ❌ [`no-eol-pypy`](REPORT.md#no-eol-pypy): CI tests PyPy 3.11

**Packaging**

- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog, documentation

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/checks.yml, .github/workflows/tests-macos.yml, .github/workflows/tests-ubuntu.yml, .github/workflows/tests-windows.yml
- ❌ [`workflow-push-branches`](REPORT.md#workflow-push-branches): runs on pushes to any branch: .github/workflows/checks.yml, .github/workflows/tests-macos.yml, .github/workflows/tests-ubuntu.yml, .github/workflows/tests-windows.yml

**Documentation**

- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapy/cssselect/wiki has pages
- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy`](REPORT.md#sphinx-scrapy): sphinx_scrapy not in docs/conf.py

### scrapy/formerly

[Repository](https://github.com/scrapy/formerly) · commit [`7927674`](https://github.com/scrapy/formerly/commit/79276745130e6588f721b4626f8bbbc2d72437ee) · 38/42 checks passing

supports-pypy: yes · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.1.0 (2026-08-05) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-pypy`](REPORT.md#no-eol-pypy): CI tests PyPy 3.11

**Tests and coverage**

- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in codecov.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### scrapy/itemadapter

[Repository](https://github.com/scrapy/itemadapter) · commit [`bab5cc7`](https://github.com/scrapy/itemadapter/commit/bab5cc7f5bd3973b82fbca470ae833398a547f5d) · 33/44 checks passing

supports-pypy: yes · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: yes · has-sphinx-docs: no · latest-release: 0.14.0 (2026-10-29) · unreleased-changes: yes

**Python versions**

- ❌ [`latest-pypy`](REPORT.md#latest-pypy): PyPy 3.12 not found in CI workflows or tox config
- ❌ [`no-eol-pypy`](REPORT.md#no-eol-pypy): CI tests PyPy 3.11

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/checks.yml, .github/workflows/tests.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapy/itemadapter/wiki has pages

### scrapy/itemloaders

[Repository](https://github.com/scrapy/itemloaders) · commit [`02e59bb`](https://github.com/scrapy/itemloaders/commit/02e59bb384c2385bc3366db0d5e240fae5b0828b) · 38/51 checks passing

supports-pypy: yes · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: yes · has-sphinx-docs: yes · latest-release: 1.5.0 (2026-09-29) · unreleased-changes: yes

**Python versions**

- ❌ [`latest-pypy`](REPORT.md#latest-pypy): PyPy 3.12 not found in CI workflows or tox config
- ❌ [`no-eol-pypy`](REPORT.md#no-eol-pypy): CI tests PyPy 3.11

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/tests-macos.yml, .github/workflows/tests-ubuntu.yml, .github/workflows/tests-windows.yml
- ❌ [`workflow-push-branches`](REPORT.md#workflow-push-branches): runs on pushes to any branch: .github/workflows/tests-macos.yml, .github/workflows/tests-ubuntu.yml, .github/workflows/tests-windows.yml
- ❌ [`pr-guard-trusted-users`](REPORT.md#pr-guard-trusted-users): public members of trusted orgs: diogosuguimoto

**Documentation**

- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapy/itemloaders/wiki has pages
- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy`](REPORT.md#sphinx-scrapy): sphinx_scrapy not in docs/conf.py
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst; latest in pyproject.toml

**Releases**

- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): .github/workflows/publish.yml is triggered by GitHub releases
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapy/parsel

[Repository](https://github.com/scrapy/parsel) · commit [`f458edd`](https://github.com/scrapy/parsel/commit/f458edd33e54dc0986e0a918fafa9a39788f73c3) · 44/53 checks passing

supports-pypy: yes · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: yes · has-sphinx-docs: yes · latest-release: 1.12.1 (2026-09-28) · unreleased-changes: yes

**Python versions**

- ❌ [`latest-pypy`](REPORT.md#latest-pypy): PyPy 3.12 not found in CI workflows or tox config
- ❌ [`no-eol-pypy`](REPORT.md#no-eol-pypy): CI tests PyPy 3.11

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/checks.yml, .github/workflows/tests-macos.yml, .github/workflows/tests-ubuntu.yml, .github/workflows/tests-windows.yml
- ❌ [`workflow-push-branches`](REPORT.md#workflow-push-branches): runs on pushes to any branch: .github/workflows/checks.yml, .github/workflows/tests-macos.yml, .github/workflows/tests-ubuntu.yml, .github/workflows/tests-windows.yml
- ❌ [`pr-guard-trusted-users`](REPORT.md#pr-guard-trusted-users): public members of trusted orgs: diogosuguimoto

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.in, docs/requirements.txt
- ❌ [`sphinx-scrapy-latest`](REPORT.md#sphinx-scrapy-latest): pinned to 0.13.0, latest is 0.15.0
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in pyproject.toml
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### scrapy/protego

[Repository](https://github.com/scrapy/protego) · commit [`6379061`](https://github.com/scrapy/protego/commit/637906185b2a54bb5cb2695d1cabf5188d83461e) · 38/42 checks passing

supports-pypy: yes · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.7.0 (2026-09-21) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-pypy`](REPORT.md#no-eol-pypy): CI tests PyPy 3.11

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/checks.yml, .github/workflows/comparison.yml, .github/workflows/tests.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapy/protego/wiki has pages

### scrapy/queuelib

[Repository](https://github.com/scrapy/queuelib) · commit [`b8901e7`](https://github.com/scrapy/queuelib/commit/b8901e740f6041c63341d42ab81a1f23d7cdb79b) · 35/42 checks passing

supports-pypy: yes · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: yes · has-sphinx-docs: no · latest-release: 1.10.0 (2026-08-24) · unreleased-changes: yes

**Python versions**

- ❌ [`latest-pypy`](REPORT.md#latest-pypy): PyPy 3.12 not found in CI workflows or tox config
- ❌ [`no-eol-pypy`](REPORT.md#no-eol-pypy): CI tests PyPy 3.11

**Tests and coverage**

- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/checks.yml, .github/workflows/tests.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### scrapy/w3lib

[Repository](https://github.com/scrapy/w3lib) · commit [`54f6222`](https://github.com/scrapy/w3lib/commit/54f6222a3138669a355be62ddec343b25dd28676) · 40/49 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: yes · has-sphinx-docs: yes · latest-release: 2.6.0 (2026-11-05) · unreleased-changes: yes

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/checks.yml, .github/workflows/test.yml
- ❌ [`pr-guard-trusted-users`](REPORT.md#pr-guard-trusted-users): public members of trusted orgs: diogosuguimoto, kishan3

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy`](REPORT.md#sphinx-scrapy): sphinx_scrapy not in docs/conf.py
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in pyproject.toml
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### scrapy/xtractmime

[Repository](https://github.com/scrapy/xtractmime) · commit [`673de9c`](https://github.com/scrapy/xtractmime/commit/673de9caecb0a83f1e43f984a0374a52cb703bca) · 27/41 checks passing

supports-pypy: yes · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.2.1 (2024-01-16) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15
- ❌ [`latest-pypy`](REPORT.md#latest-pypy): PyPy 3.12 not found in CI workflows or tox config
- ❌ [`no-eol-pypy`](REPORT.md#no-eol-pypy): CI tests PyPy 3.11

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff-rules`](REPORT.md#ruff-rules): only the default rules are enabled
- ❌ [`dependabot`](REPORT.md#dependabot): no .github/dependabot.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

## Scrapy plugins

### scrapy-plugins/scrapy-download-handlers-incubator

[Repository](https://github.com/scrapy-plugins/scrapy-download-handlers-incubator) · commit [`ff4eb0d`](https://github.com/scrapy-plugins/scrapy-download-handlers-incubator/commit/ff4eb0d7eb4f71842f4ab3947f465dd1fa99a441) · 39/43 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.7.1 (2026-11-07) · unreleased-changes: yes

**Tests and coverage**

- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### scrapy-plugins/scrapy-playwright

[Repository](https://github.com/scrapy-plugins/scrapy-playwright) · commit [`f3fdcb7`](https://github.com/scrapy-plugins/scrapy-playwright/commit/f3fdcb7160a5e373c74ebcdcead65bb6f3e24291) · 18/48 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: yes · has-sphinx-docs: yes · latest-release: 0.0.48 (2026-07-10) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: pylintrc; tool sections in setup.cfg: [flake8]
- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog, documentation
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/tests.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): missing pre-commit hooks: ruff-check, ruff-format
- ❌ [`pre-commit-in-ci`](REPORT.md#pre-commit-in-ci): not run in CI workflows or tox
- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/checks.yml, .github/workflows/tests.yml
- ❌ [`workflow-push-branches`](REPORT.md#workflow-push-branches): runs on pushes to any branch: .github/workflows/checks.yml, .github/workflows/tests.yml
- ❌ [`blacken-docs`](REPORT.md#blacken-docs): missing pre-commit hooks: blacken-docs

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.in, docs/requirements.txt
- ❌ [`sphinx-scrapy-latest`](REPORT.md#sphinx-scrapy-latest): pinned to 0.9.0, latest is 0.15.0
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml: job 'publish' has no environment; .github/workflows/publish.yml publishes with twine upload
- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): .github/workflows/publish.yml is triggered by GitHub releases
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapy-plugins/scrapy-spider-metadata

[Repository](https://github.com/scrapy-plugins/scrapy-spider-metadata) · commit [`b087c55`](https://github.com/scrapy-plugins/scrapy-spider-metadata/commit/b087c55c55473114694e9ae37c93c6293596b6c2) · 40/52 checks passing

supports-pypy: yes · license: BSD License · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.2.0 (2024-09-26) · unreleased-changes: yes

**Python versions**

- ❌ [`latest-pypy`](REPORT.md#latest-pypy): PyPy 3.12 not found in CI workflows or tox config

**Packaging**

- ❌ [`pep639-license`](REPORT.md#pep639-license): license is a table, not an SPDX expression; has license classifiers: License :: OSI Approved :: BSD License
- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog, documentation

**Tests and coverage**

- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/test.yml
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.in, docs/requirements.txt
- ❌ [`sphinx-scrapy-latest`](REPORT.md#sphinx-scrapy-latest): pinned to 0.13.0, latest is 0.15.0
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### zytedata/duplicate-url-discarder

[Repository](https://github.com/zytedata/duplicate-url-discarder) · commit [`8db08b3`](https://github.com/zytedata/duplicate-url-discarder/commit/8db08b3edf638f34ee6ad7393612f579b5bfb90f) · 14/38 checks passing

supports-pypy: no · license: BSD License · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.3.0 (2024-12-30) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.9' allows 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01); classifiers list 3.9, 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.14, 3.15

**Packaging**

- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: .coveragerc, .flake8
- ❌ [`pep639-license`](REPORT.md#pep639-license): license is a table, not an SPDX expression; has license classifiers: License :: OSI Approved :: BSD License
- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/test.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): missing pre-commit hooks: ruff-check, ruff-format; pre-commit still runs black, flake8, isort
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml: job 'deploy' has no environment; .github/workflows/publish.yml uses an API token; .github/workflows/publish.yml lacks the id-token: write permission
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'deploy' builds and publishes
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): only legacy (bump2version) configuration, in .bumpversion.cfg

### zytedata/duplicate-url-discarder-rules

[Repository](https://github.com/zytedata/duplicate-url-discarder-rules) · commit [`7281048`](https://github.com/zytedata/duplicate-url-discarder-rules/commit/7281048b2cfa0538c0b355e8f91185f27367649d) · 12/35 checks passing

supports-pypy: no · license: MIT License · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 2024.11.5 (2024-11-05) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.9' allows 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01); classifiers list 3.9, 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.14, 3.15

**Packaging**

- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): tool sections in setup.cfg: [flake8]
- ❌ [`pep639-license`](REPORT.md#pep639-license): license is a table, not an SPDX expression; has license classifiers: License :: OSI Approved :: MIT License
- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/test.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): missing pre-commit hooks: ruff-check, ruff-format; pre-commit still runs black, flake8, isort
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml: job 'deploy' has no environment; .github/workflows/publish.yml publishes with twine upload
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'deploy' builds and publishes
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): no [tool.bumpversion] in pyproject.toml or .bumpversion.toml

## Scrapy tools

### scrapy/scrapy-lint

[Repository](https://github.com/scrapy/scrapy-lint) · commit [`d77585c`](https://github.com/scrapy/scrapy-lint/commit/d77585c0e0c998af0448ea802a9b8a3a11c8f49a) · 34/49 checks passing

supports-pypy: no · license: MIT · mypy: yes · pyrefly: no · pylint: yes · has-sphinx-docs: yes · latest-release: 0.1.1 (2026-01-27) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: documentation

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch

**Linting**

- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/ci.yml

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy-pins`](REPORT.md#sphinx-scrapy-pins): not pinned in tox, .pre-commit-config.yaml
- ❌ [`sphinx-scrapy-latest`](REPORT.md#sphinx-scrapy-latest): not pinned
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapinghub/scrapyrt

[Repository](https://github.com/scrapinghub/scrapyrt) · commit [`066cdaf`](https://github.com/scrapinghub/scrapyrt/commit/066cdafb9dc5e864f3e1dd19cb7fafec7fefb7fe) · 27/47 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: yes · has-sphinx-docs: yes · latest-release: 0.18.1 (2026-06-29) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.9' allows 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01); classifiers list 3.9, 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.14, 3.15

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`pre-commit-updates`](REPORT.md#pre-commit-updates): outdated: ruff v0.12.5 (0.15.16 or later expected)
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/main.yml

**Documentation**

- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapinghub/scrapyrt/wiki has pages
- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy-pins`](REPORT.md#sphinx-scrapy-pins): not pinned in tox, .pre-commit-config.yaml
- ❌ [`sphinx-scrapy-latest`](REPORT.md#sphinx-scrapy-latest): not pinned
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst; latest in pyproject.toml

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml uses an API token
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

## Feed exporters

### scrapy-plugins/scrapy-feedexport-warc

[Repository](https://github.com/scrapy-plugins/scrapy-feedexport-warc) · commit [`ad7956f`](https://github.com/scrapy-plugins/scrapy-feedexport-warc/commit/ad7956f4825fa2c4671c1849a8ad7a4eb2cc34d1) · 9/36 checks passing

supports-pypy: no · license: Apache Software License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: no

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.9' allows 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01); classifiers list 3.9, 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.13, 3.14, 3.15

**Packaging**

- ❌ [`pep639-license`](REPORT.md#pep639-license): license is a table, not an SPDX expression; has license classifiers: License :: OSI Approved :: Apache Software License
- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: changelog
- ❌ [`twine-check`](REPORT.md#twine-check): twine check runs in a workflow, not in tox

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`pre-commit-updates`](REPORT.md#pre-commit-updates): outdated: ruff v0.8.4 (0.15.16 or later expected)
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/tests.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ❌ [`changelog`](REPORT.md#changelog): no changelog file
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): .github/workflows/release.yml is not triggered by tag pushes
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/release.yml: job 'release' builds and publishes
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): no [tool.bumpversion] in pyproject.toml or .bumpversion.toml

### scrapy-plugins/scrapy-feedexporter-azure-storage

[Repository](https://github.com/scrapy-plugins/scrapy-feedexporter-azure-storage) · commit [`4f36ff8`](https://github.com/scrapy-plugins/scrapy-feedexporter-azure-storage/commit/4f36ff805239bace39bacc8c1e02cc8c876013b4) · 2/25 checks passing

supports-pypy: no · license: no · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: no

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.8' allows 3.8 (EOL 2024-10-07), 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01)
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no Python version classifiers

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists
- ❌ [`hatchling`](REPORT.md#hatchling): no pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): no .pre-commit-config.yaml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ❌ [`changelog`](REPORT.md#changelog): no changelog file
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): no workflow publishes to PyPI
- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): no workflow publishes to PyPI
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): no workflow publishes to PyPI
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): no [tool.bumpversion] in pyproject.toml or .bumpversion.toml

### scrapy-plugins/scrapy-feedexporter-dropbox

[Repository](https://github.com/scrapy-plugins/scrapy-feedexporter-dropbox) · commit [`4e4cca6`](https://github.com/scrapy-plugins/scrapy-feedexporter-dropbox/commit/4e4cca6f5240d790708219c0344b812eb76a854f) · 1/23 checks passing

supports-pypy: no · license: no · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: no

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python is not declared
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists
- ❌ [`hatchling`](REPORT.md#hatchling): no pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): no .pre-commit-config.yaml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ❌ [`changelog`](REPORT.md#changelog): no changelog file
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): no workflow publishes to PyPI
- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): no workflow publishes to PyPI
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): no workflow publishes to PyPI
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): no [tool.bumpversion] in pyproject.toml or .bumpversion.toml

### scrapy-plugins/scrapy-feedexporter-google-drive

[Repository](https://github.com/scrapy-plugins/scrapy-feedexporter-google-drive) · commit [`2c539c0`](https://github.com/scrapy-plugins/scrapy-feedexporter-google-drive/commit/2c539c06f16590a01b11341d740e72f0df131ec3) · 17/38 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.1.0 (2026-10-21) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.9' allows 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01); classifiers list 3.9, 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`dependency-lower-bounds`](REPORT.md#dependency-lower-bounds): no lower bound: google-api-python-client, google-auth, scrapy
- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapy-plugins/scrapy-feedexporter-google-sheets

[Repository](https://github.com/scrapy-plugins/scrapy-feedexporter-google-sheets) · commit [`25f2a8c`](https://github.com/scrapy-plugins/scrapy-feedexporter-google-sheets/commit/25f2a8c6079e85823c7e640b17eea2ad5ed8f767) · 1/24 checks passing

supports-pypy: no · license: no · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: no

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.8' allows 3.8 (EOL 2024-10-07), 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01)
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no Python version classifiers

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists
- ❌ [`hatchling`](REPORT.md#hatchling): no pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): no .pre-commit-config.yaml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ❌ [`changelog`](REPORT.md#changelog): no changelog file
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): no workflow publishes to PyPI
- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): no workflow publishes to PyPI
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): no workflow publishes to PyPI
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): no [tool.bumpversion] in pyproject.toml or .bumpversion.toml

### scrapy-plugins/scrapy-feedexporter-onedrive

[Repository](https://github.com/scrapy-plugins/scrapy-feedexporter-onedrive) · commit [`786b6c8`](https://github.com/scrapy-plugins/scrapy-feedexporter-onedrive/commit/786b6c85222b5330ffa213e52be652dc695cb3b9) · 12/36 checks passing

supports-pypy: no · license: BSD License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.1.0 (2026-10-21) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.8' allows 3.8 (EOL 2024-10-07), 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01); classifiers list 3.8, 3.9, 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.14, 3.15

**Packaging**

- ❌ [`pep639-license`](REPORT.md#pep639-license): license is a table, not an SPDX expression; has license classifiers: License :: OSI Approved :: BSD License
- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`dependency-lower-bounds`](REPORT.md#dependency-lower-bounds): no lower bound: requests
- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`pre-commit-in-ci`](REPORT.md#pre-commit-in-ci): not run in CI workflows or tox
- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapy-plugins/scrapy-feedexporter-sftp

[Repository](https://github.com/scrapy-plugins/scrapy-feedexporter-sftp) · commit [`38c9e5b`](https://github.com/scrapy-plugins/scrapy-feedexporter-sftp/commit/38c9e5b244bfa363de9ede92f7069ae7bcbce469) · 17/39 checks passing

supports-pypy: no · license: BSD License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 1.1.0 (2025-02-12) · unreleased-changes: no

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.9' allows 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01); classifiers list 3.9, 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.14, 3.15

**Packaging**

- ❌ [`pep639-license`](REPORT.md#pep639-license): license is a table, not an SPDX expression; has license classifiers: License :: OSI Approved :: BSD License
- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`pre-commit-updates`](REPORT.md#pre-commit-updates): outdated: ruff v0.9.3 (0.15.16 or later expected)
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

## scrapy-poet and its deps

### scrapinghub/scrapy-poet

[Repository](https://github.com/scrapinghub/scrapy-poet) · commit [`c54e48e`](https://github.com/scrapinghub/scrapy-poet/commit/c54e48e7c4332529436667cc79448509ab4beb61) · 38/50 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.28.0 (2026-11-06) · unreleased-changes: no

**Packaging**

- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: requirements-dev.txt
- ❌ [`pep639-license`](REPORT.md#pep639-license): has license classifiers: License :: OSI Approved :: BSD License

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/scrapy-unreleased.yml, .github/workflows/test.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in .codecov.yml
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`pre-commit-updates`](REPORT.md#pre-commit-updates): outdated: ruff v0.15.6 (0.15.16 or later expected)
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/scrapy-unreleased.yml, .github/workflows/test.yml

**Documentation**

- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapinghub/andi

[Repository](https://github.com/scrapinghub/andi) · commit [`5b7f109`](https://github.com/scrapinghub/andi/commit/5b7f1094a5526a016477a3d1c3f7617909f3bbbf) · 32/40 checks passing

supports-pypy: no · license: Apache-2.0 · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.9.0 (2026-09-17) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10

**Packaging**

- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: changelog

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in codecov.yml
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapinghub/andi/wiki has pages

### scrapinghub/web-poet

[Repository](https://github.com/scrapinghub/web-poet) · commit [`d7d92ad`](https://github.com/scrapinghub/web-poet/commit/d7d92ad976818a37c581bf2ead59116bf59728f1) · 37/50 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.25.0 (2026-11-06) · unreleased-changes: yes

**Packaging**

- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: requirements-dev.txt
- ❌ [`pep639-license`](REPORT.md#pep639-license): has license classifiers: License :: OSI Approved :: BSD License
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/tests-ubuntu.yml, .github/workflows/tests-windows.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in .codecov.yml
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch

**Linting**

- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/tests-ubuntu.yml, .github/workflows/tests-windows.yml

**Documentation**

- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'deploy' builds and publishes

### zytedata/url-matcher

[Repository](https://github.com/zytedata/url-matcher) · commit [`ae343f9`](https://github.com/zytedata/url-matcher/commit/ae343f927772d88e0892b0af45d419f24f76193f) · 43/50 checks passing

supports-pypy: no · license: Apache-2.0 · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.6.0 (2025-02-14) · unreleased-changes: yes

**Tests and coverage**

- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/test.yml
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.in, docs/requirements.txt
- ❌ [`sphinx-scrapy-latest`](REPORT.md#sphinx-scrapy-latest): pinned to 0.13.0, latest is 0.15.0
- ❌ [`changelog-date`](REPORT.md#changelog-date): no file replacement of (unreleased) with {now:%Y-%m-%d}
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### scrapy/frostwork

[Repository](https://github.com/scrapy/frostwork) · commit [`63cd5fc`](https://github.com/scrapy/frostwork/commit/63cd5fcebddedb0bf71a95374a9f39d0a2b1a3d5) · 19/35 checks passing

supports-pypy: no · license: Apache-2.0 · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.2.2 (2026-11-05) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): missing pre-commit hooks: ruff-check, ruff-format
- ❌ [`pre-commit-in-ci`](REPORT.md#pre-commit-in-ci): not run in CI workflows or tox
- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/ci.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py; Markdown files: docs/BENCHMARKS.md, docs/BROWSER_MODE.md, docs/COMPATIBILITY.md, docs/DESIGN.md, docs/MIGRATION.md, docs/PYTHON.md, docs/RELEASING.md, docs/SUPPORT_SNAPSHOT.md, docs/TESTING.md, docs/WEBPOET_SURFACE.md
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

## Zyte API

### scrapy-plugins/scrapy-zyte-api

[Repository](https://github.com/scrapy-plugins/scrapy-zyte-api) · commit [`4ac4958`](https://github.com/scrapy-plugins/scrapy-zyte-api/commit/4ac4958bded5a8598ae19dcef57bb7e7d2bb77f2) · 40/51 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.37.0 (2026-11-06) · unreleased-changes: yes

**Packaging**

- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/test.yml

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.in, docs/requirements.txt
- ❌ [`sphinx-scrapy-latest`](REPORT.md#sphinx-scrapy-latest): pinned to 0.8.12, latest is 0.15.0
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst; latest in pyproject.toml
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### zytedata/python-zyte-api

[Repository](https://github.com/zytedata/python-zyte-api) · commit [`5ca09d3`](https://github.com/zytedata/python-zyte-api/commit/5ca09d3691312b0d51fba41e20f92a8426e51f49) · 35/49 checks passing

supports-pypy: no · license: BSD License · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.11.0 (2026-07-23) · unreleased-changes: yes

**Packaging**

- ❌ [`pep639-license`](REPORT.md#pep639-license): license is a table, not an SPDX expression; has license classifiers: License :: OSI Approved :: BSD License
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/test.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in codecov.yml
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`pre-commit-in-ci`](REPORT.md#pre-commit-in-ci): tox environments that run pre-commit are not run in CI: pre-commit
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapy-plugins/scrapy-zyte-smartproxy

[Repository](https://github.com/scrapy-plugins/scrapy-zyte-smartproxy) · commit [`debd444`](https://github.com/scrapy-plugins/scrapy-zyte-smartproxy/commit/debd4445343d0c3a1eba9fa0ce269613bb3b9d5c) · 16/41 checks passing

supports-pypy: no · license: BSD License · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 2.4.1 (2025-03-24) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.14, 3.15

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: .bandit.yml, .flake8, .isort.cfg; tool sections in setup.cfg: [mypy], [mypy-pytest.*], [mypy-scrapy.*], [mypy-twisted.*], [mypy-w3lib.*]
- ❌ [`hatchling`](REPORT.md#hatchling): no build-backend in pyproject.toml

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/main.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): missing pre-commit hooks: ruff-check, ruff-format; pre-commit still runs black, flake8, isort
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/main.yml
- ❌ [`blacken-docs`](REPORT.md#blacken-docs): missing pre-commit hooks: blacken-docs
- ❌ [`sphinx-lint`](REPORT.md#sphinx-lint): missing pre-commit hooks: sphinx-lint

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy`](REPORT.md#sphinx-scrapy): sphinx_scrapy not in docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### zytedata/zyte-common-items

[Repository](https://github.com/zytedata/zyte-common-items) · commit [`fccd5d4`](https://github.com/zytedata/zyte-common-items/commit/fccd5d44cf037698c3742a4362cf492712878cf1) · 38/50 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.31.0 (2026-10-16) · unreleased-changes: yes

**Packaging**

- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: requirements-dev.txt

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/test.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in .codecov.yml
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy-pins`](REPORT.md#sphinx-scrapy-pins): not pinned in tox, .pre-commit-config.yaml
- ❌ [`sphinx-scrapy-latest`](REPORT.md#sphinx-scrapy-latest): not pinned
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

## Scrapy Cloud

### scrapinghub/python-scrapinghub

[Repository](https://github.com/scrapinghub/python-scrapinghub) · commit [`c60ab46`](https://github.com/scrapinghub/python-scrapinghub/commit/c60ab4620f67f302a5685e30674fdf41c281af39) · 17/43 checks passing

supports-pypy: yes · license: BSD License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 2.9.0 (2026-08-12) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.14, 3.15
- ❌ [`latest-pypy`](REPORT.md#latest-pypy): PyPy 3.12 not found in CI workflows or tox config

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists; setup.cfg has setuptools sections: [metadata], [bdist_wheel]
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: pytest.ini
- ❌ [`hatchling`](REPORT.md#hatchling): no build-backend in pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): twine check runs in a workflow, not in tox

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/main.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): missing pre-commit hooks: ruff-check, ruff-format
- ❌ [`pre-commit-in-ci`](REPORT.md#pre-commit-in-ci): not run in CI workflows or tox
- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/main.yml
- ❌ [`blacken-docs`](REPORT.md#blacken-docs): missing pre-commit hooks: blacken-docs
- ❌ [`sphinx-lint`](REPORT.md#sphinx-lint): missing pre-commit hooks: sphinx-lint

**Documentation**

- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### scrapinghub/shub

[Repository](https://github.com/scrapinghub/shub) · commit [`83e2722`](https://github.com/scrapinghub/shub/commit/83e272227385b9b4c97f7985ebe9ef00c049ffe2) · 24/47 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 2.18.1 (2026-07-08) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`pep639-license`](REPORT.md#pep639-license): has license classifiers: License :: OSI Approved :: BSD License
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: changelog
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`dependency-lower-bounds`](REPORT.md#dependency-lower-bounds): no lower bound: docker, importlib-metadata, packaging, PyYAML, requests, retrying, setuptools, toml

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/tests.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in codecov.yml
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/checks.yml, .github/workflows/tests.yml
- ❌ [`blacken-docs`](REPORT.md#blacken-docs): missing pre-commit hooks: blacken-docs
- ❌ [`sphinx-lint`](REPORT.md#sphinx-lint): missing pre-commit hooks: sphinx-lint

**Documentation**

- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapinghub/shub/wiki has pages

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml: job 'publish' has no environment; .github/workflows/publish.yml publishes with twine upload
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapinghub/scrapinghub-entrypoint-scrapy

[Repository](https://github.com/scrapinghub/scrapinghub-entrypoint-scrapy) · commit [`bf9632c`](https://github.com/scrapinghub/scrapinghub-entrypoint-scrapy/commit/bf9632c78355b545126363ce557106c1b9c3bb54) · 6/31 checks passing

supports-pypy: no · license: BSD License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.18.1 (2026-01-28) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.14, 3.15

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists; setup.cfg has setuptools sections: [bdist_wheel], [sdist_dsc]
- ❌ [`hatchling`](REPORT.md#hatchling): no build-backend in pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/tests.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): no .pre-commit-config.yaml
- ❌ [`actionlint`](REPORT.md#actionlint): no .pre-commit-config.yaml
- ❌ [`zizmor`](REPORT.md#zizmor): no .pre-commit-config.yaml
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/tests.yml
- ❌ [`workflow-push-branches`](REPORT.md#workflow-push-branches): runs on pushes to any branch: .github/workflows/tests.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml: job 'publish' has no environment; .github/workflows/publish.yml publishes with twine upload
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapinghub/shub-workflow

[Repository](https://github.com/scrapinghub/shub-workflow) · commit [`f17f08c`](https://github.com/scrapinghub/shub-workflow/commit/f17f08c353d7a9a8413d02cb8784ea56f9ad00a4) · 3/28 checks passing

supports-pypy: no · license: Apache Software License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 1.14.51.2 (2026-11-25) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python is not declared
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): tool sections in setup.cfg: [flake8], [tool:pytest], [coverage:run]
- ❌ [`hatchling`](REPORT.md#hatchling): no build-backend in pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): no .pre-commit-config.yaml
- ❌ [`actionlint`](REPORT.md#actionlint): no .pre-commit-config.yaml
- ❌ [`zizmor`](REPORT.md#zizmor): no .pre-commit-config.yaml
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/python-app.yml
- ❌ [`workflow-push-branches`](REPORT.md#workflow-push-branches): runs on pushes to any branch: .github/workflows/python-app.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapinghub/shub-workflow/wiki has pages

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): no workflow publishes to PyPI
- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): no workflow publishes to PyPI
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): no workflow publishes to PyPI
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): no [tool.bumpversion] in pyproject.toml or .bumpversion.toml

### scrapinghub/scrapy-frontera

[Repository](https://github.com/scrapinghub/scrapy-frontera) · commit [`56ea2e1`](https://github.com/scrapinghub/scrapy-frontera/commit/56ea2e1ef39a174eac61da2edcdb21d1f1ecf5e5) · 11/36 checks passing

supports-pypy: no · license: BSD License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.3.0 (2025-06-06) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01)
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no Python version classifiers

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: .flake8
- ❌ [`hatchling`](REPORT.md#hatchling): no build-backend in pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/tests.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`pre-commit-updates`](REPORT.md#pre-commit-updates): outdated: ruff v0.9.4 (0.15.16 or later expected)
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/tests.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml uses an API token
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapinghub/frontera

[Repository](https://github.com/scrapinghub/frontera) · commit [`c94beae`](https://github.com/scrapinghub/frontera/commit/c94beae2f438492139d24759729d0201779ccf1c) · 4/29 checks passing

supports-pypy: no · license: BSD License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.8.1 (2019-04-05) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python is not declared
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists; setup.cfg has setuptools sections: [metadata]
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: .coveragerc; tool sections in tox.ini: [flake8], [pytest]
- ❌ [`hatchling`](REPORT.md#hatchling): no pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/test.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): no .pre-commit-config.yaml
- ❌ [`actionlint`](REPORT.md#actionlint): no .pre-commit-config.yaml
- ❌ [`zizmor`](REPORT.md#zizmor): no .pre-commit-config.yaml
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapinghub/frontera/wiki has pages
- ❌ [`changelog`](REPORT.md#changelog): no changelog file

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml uses an API token
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): no [tool.bumpversion] in pyproject.toml or .bumpversion.toml

### scrapinghub/hcf-backend

[Repository](https://github.com/scrapinghub/hcf-backend) · commit [`bbdc50c`](https://github.com/scrapinghub/hcf-backend/commit/bbdc50cd1d250742234aacc2d5da10c4fe4d9508) · 10/34 checks passing

supports-pypy: no · license: BSD License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.6.1 (2025-10-31) · unreleased-changes: no

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python is not declared
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: .flake8
- ❌ [`hatchling`](REPORT.md#hatchling): no build-backend in pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/test.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff-rules`](REPORT.md#ruff-rules): only the default rules are enabled
- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`pre-commit-updates`](REPORT.md#pre-commit-updates): outdated: ruff v0.11.12 (0.15.16 or later expected)
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml uses an API token
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

## Data extraction

### zytedata/zyte-parsers

[Repository](https://github.com/zytedata/zyte-parsers) · commit [`4d56e9b`](https://github.com/zytedata/zyte-parsers/commit/4d56e9b88a0ce3cf89a37a00fa38342ecb478d91) · 34/48 checks passing

supports-pypy: no · license: Apache-2.0 · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.6.0 (2025-10-24) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Dependencies**

- ❌ [`dependency-lower-bounds`](REPORT.md#dependency-lower-bounds): no lower bound: html-text, lxml, parsel, six, w3lib
- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/test.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy`](REPORT.md#sphinx-scrapy): sphinx_scrapy not in docs/conf.py
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst; latest in pyproject.toml
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### zytedata/clear-html

[Repository](https://github.com/zytedata/clear-html) · commit [`3744d13`](https://github.com/zytedata/clear-html/commit/3744d13f470ae2f146239f9ed4d72f1bbe25a78e) · 31/42 checks passing

supports-pypy: no · license: Apache-2.0 · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.5.0 (2025-10-24) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/test.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml
- ❌ [`workflow-push-branches`](REPORT.md#workflow-push-branches): runs on pushes to any branch: .github/workflows/test.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### zytedata/html-text

[Repository](https://github.com/zytedata/html-text) · commit [`7de76ec`](https://github.com/zytedata/html-text/commit/7de76eceb58cd39d7220c3c082bbe218d80cbdb6) · 30/41 checks passing

supports-pypy: no · license: MIT · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.7.1 (2025-10-06) · unreleased-changes: yes

**Packaging**

- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected tokenless, found token in .github/workflows/test.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in codecov.yml
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### scrapinghub/price-parser

[Repository](https://github.com/scrapinghub/price-parser) · commit [`80bd24f`](https://github.com/scrapinghub/price-parser/commit/80bd24fd0daf79ea0917b0ee78eec8a8b4ce9d6d) · 24/43 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.5.1 (2026-03-19) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.9' allows 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01); classifiers list 3.9, 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: changelog
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/main.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in codecov.yml
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`pre-commit-updates`](REPORT.md#pre-commit-updates): outdated: ruff v0.13.2 (0.15.16 or later expected)
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/main.yml
- ❌ [`workflow-push-branches`](REPORT.md#workflow-push-branches): runs on pushes to any branch: .github/workflows/main.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapinghub/price-parser/wiki has pages

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml uses an API token
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapinghub/dateparser

[Repository](https://github.com/scrapinghub/dateparser) · commit [`51405bf`](https://github.com/scrapinghub/dateparser/commit/51405bfb5f453ff570add0245c131ae5f162682b) · 37/49 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 1.5.1 (2026-11-17) · unreleased-changes: yes

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): setup.py exists
- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, documentation

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file

**Tests and coverage**

- ❌ [`codecov-status`](REPORT.md#codecov-status): project status target not 100% in .codecov.yml

**Linting**

- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`pr-guard-trusted-users`](REPORT.md#pr-guard-trusted-users): public members of trusted orgs: diogosuguimoto, kishan3
- ❌ [`blacken-docs`](REPORT.md#blacken-docs): missing pre-commit hooks: blacken-docs
- ❌ [`sphinx-lint`](REPORT.md#sphinx-lint): missing pre-commit hooks: sphinx-lint

**Documentation**

- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst; latest in pyproject.toml
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): .github/workflows/publish.yml is triggered by GitHub releases

### scrapinghub/extruct

[Repository](https://github.com/scrapinghub/extruct) · commit [`d24f541`](https://github.com/scrapinghub/extruct/commit/d24f5414fd32c874989492ebd04cb1deb6d7d04e) · 10/33 checks passing

supports-pypy: no · license: BSD License · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.18.0 (2024-11-08) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.8' allows 3.8 (EOL 2024-10-07), 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01); classifiers list 3.8, 3.9, 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.13, 3.14, 3.15

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists; setup.cfg has setuptools sections: [wheel]
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: .coveragerc, .isort.cfg, pytest.ini, requirements-dev.txt
- ❌ [`hatchling`](REPORT.md#hatchling): no build-backend in pyproject.toml

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/python-package.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): missing pre-commit hooks: ruff-check, ruff-format; pre-commit still runs black, isort, pyupgrade
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/python-package.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`no-wiki`](REPORT.md#no-wiki): https://github.com/scrapinghub/extruct/wiki has pages

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/python-publish.yml: job 'deploy' has no environment; .github/workflows/python-publish.yml publishes with twine upload
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/python-publish.yml: job 'deploy' builds and publishes
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): only legacy (bump2version) configuration, in setup.cfg

### scrapinghub/number-parser

[Repository](https://github.com/scrapinghub/number-parser) · commit [`74b4c25`](https://github.com/scrapinghub/number-parser/commit/74b4c257c0a430eb35362d0c31c92df501d7ea0f) · 11/34 checks passing

supports-pypy: no · license: BSD License · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.3.2 (2023-03-28) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python is not declared

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists; setup.cfg has setuptools sections: [wheel]
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: .coveragerc
- ❌ [`hatchling`](REPORT.md#hatchling): no build-backend in pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found tokenless in .github/workflows/main.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in codecov.yml
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/main.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml: job 'deploy' has no environment; .github/workflows/publish.yml publishes with twine upload
- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): .github/workflows/publish.yml is triggered by GitHub releases
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'deploy' builds and publishes
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): only legacy (bump2version) configuration, in .bumpversion.cfg

## Forms

### scrapy/form2request

[Repository](https://github.com/scrapy/form2request) · commit [`93af5f1`](https://github.com/scrapy/form2request/commit/93af5f15b9b0c5a0cd0cbddbc404c9ee28006578) · 35/48 checks passing

supports-pypy: no · license: Apache-2.0 · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.2.0 (2024-07-15) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`pep639-license`](REPORT.md#pep639-license): has license classifiers: License :: OSI Approved :: Apache Software License
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy`](REPORT.md#sphinx-scrapy): sphinx_scrapy not in docs/conf.py
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst; latest in pyproject.toml
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### scrapinghub/Formasaurus

[Repository](https://github.com/scrapinghub/Formasaurus) · commit [`4bb46a9`](https://github.com/scrapinghub/Formasaurus/commit/4bb46a95c7851622bb63ca7459d4d6d2587297ab) · 13/38 checks passing

supports-pypy: no · license: MIT License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.10.0 (2024-11-07) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.9' allows 3.9 (EOL 2025-10-31), 3.10 (EOL 2026-10-01); classifiers list 3.9, 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.13, 3.14, 3.15

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists; setup.cfg has setuptools sections: [bdist_wheel]
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: .coveragerc, .flake8; tool sections in setup.cfg: [isort]
- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): missing pre-commit hooks: ruff-check, ruff-format; pre-commit still runs black, flake8, isort, pyupgrade
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml
- ❌ [`blacken-docs`](REPORT.md#blacken-docs): missing pre-commit hooks: blacken-docs
- ❌ [`sphinx-lint`](REPORT.md#sphinx-lint): missing pre-commit hooks: sphinx-lint

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy`](REPORT.md#sphinx-scrapy): sphinx_scrapy not in docs/conf.py
- ❌ [`readthedocs`](REPORT.md#readthedocs): the README does not link to Formasaurus.readthedocs.io or Formasaurus.readthedocs.org
- ❌ [`changelog-date`](REPORT.md#changelog-date): no file replacement of (unreleased) with {now:%Y-%m-%d}
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml: job 'deploy' has no environment; .github/workflows/publish.yml uses an API token; .github/workflows/publish.yml lacks the id-token: write permission
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'deploy' builds and publishes

### scrapinghub/sklearn-crfsuite

[Repository](https://github.com/scrapinghub/sklearn-crfsuite) · commit [`e18a02a`](https://github.com/scrapinghub/sklearn-crfsuite/commit/e18a02ae11b61f703c0ec460c44cfdd90db00591) · 11/36 checks passing

supports-pypy: no · license: MIT License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.5.0 (2024-06-18) · unreleased-changes: no

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python is not declared
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists; setup.cfg has setuptools sections: [bdist_wheel]
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: .coveragerc, .flake8
- ❌ [`hatchling`](REPORT.md#hatchling): no pyproject.toml

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): missing pre-commit hooks: ruff-check, ruff-format; pre-commit still runs black, flake8, isort, pyupgrade
- ❌ [`pre-commit-hooks`](REPORT.md#pre-commit-hooks): https://github.com/pre-commit/pre-commit-hooks is not used
- ❌ [`actionlint`](REPORT.md#actionlint): missing pre-commit hooks: actionlint
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/test.yml
- ❌ [`blacken-docs`](REPORT.md#blacken-docs): missing pre-commit hooks: blacken-docs
- ❌ [`sphinx-lint`](REPORT.md#sphinx-lint): missing pre-commit hooks: sphinx-lint

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy`](REPORT.md#sphinx-scrapy): sphinx_scrapy not in docs/conf.py
- ❌ [`readthedocs`](REPORT.md#readthedocs): no .readthedocs.yml
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/publish.yml: job 'deploy' has no environment; .github/workflows/publish.yml uses an API token; .github/workflows/publish.yml lacks the id-token: write permission
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'deploy' builds and publishes
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): only legacy (bump2version) configuration, in .bumpversion.cfg

### scrapinghub/python-crfsuite

[Repository](https://github.com/scrapinghub/python-crfsuite) · commit [`d3ee2eb`](https://github.com/scrapinghub/python-crfsuite/commit/d3ee2eba443d5d3b313741bed5076b5a36a840d1) · 8/36 checks passing

supports-pypy: no · license: MIT License · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.9.12 (2025-12-23) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): setup.py exists
- ❌ [`no-legacy-config`](REPORT.md#no-legacy-config): legacy files: .flake8
- ❌ [`pep639-license`](REPORT.md#pep639-license): license is a table, not an SPDX expression; has license classifiers: License :: OSI Approved :: MIT License
- ❌ [`hatchling`](REPORT.md#hatchling): build backend is setuptools.build_meta
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues, changelog, documentation
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): no .pre-commit-config.yaml
- ❌ [`actionlint`](REPORT.md#actionlint): no .pre-commit-config.yaml
- ❌ [`zizmor`](REPORT.md#zizmor): no .pre-commit-config.yaml
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/build_and_upload.yml, .github/workflows/tests.yml
- ❌ [`workflow-push-branches`](REPORT.md#workflow-push-branches): runs on pushes to any branch: .github/workflows/build_and_upload.yml
- ❌ [`blacken-docs`](REPORT.md#blacken-docs): no .pre-commit-config.yaml
- ❌ [`sphinx-lint`](REPORT.md#sphinx-lint): no .pre-commit-config.yaml

**Documentation**

- ❌ [`sphinx-scrapy`](REPORT.md#sphinx-scrapy): sphinx_scrapy not in docs/conf.py
- ❌ [`readthedocs`](REPORT.md#readthedocs): no .readthedocs.yml; the README does not link to python-crfsuite.readthedocs.io or python-crfsuite.readthedocs.org
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): .github/workflows/build_and_upload.yml: job 'upload_to_pypi' has no environment; .github/workflows/build_and_upload.yml uses an API token; .github/workflows/build_and_upload.yml lacks the id-token: write permission
- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): .github/workflows/build_and_upload.yml is triggered by GitHub releases

## Monitoring

### scrapinghub/spidermon

[Repository](https://github.com/scrapinghub/spidermon) · commit [`5bac6dd`](https://github.com/scrapinghub/spidermon/commit/5bac6dd768463ece308ca67dc9fd18525364c940) · 30/47 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 1.27.0 (2026-08-10) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`pep639-license`](REPORT.md#pep639-license): has license classifiers: License :: OSI Approved :: BSD License

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`mypy-strict`](REPORT.md#mypy-strict): no strict = true in mypy config, and no --strict

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-auth`](REPORT.md#codecov-auth): expected OIDC, found token in .github/workflows/main.yml
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`scrapy-master`](REPORT.md#scrapy-master): no CI workflow or tox environment installs Scrapy master

**Linting**

- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`zizmor`](REPORT.md#zizmor): missing pre-commit hooks: zizmor

**Documentation**

- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.txt
- ❌ [`sphinx-scrapy`](REPORT.md#sphinx-scrapy): sphinx_scrapy not in docs/conf.py
- ❌ [`docs-stable-links`](REPORT.md#docs-stable-links): links to latest in README.rst; latest in pyproject.toml
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapy-plugins/zyte-spidermon

[Repository](https://github.com/scrapy-plugins/zyte-spidermon) · commit [`8186fbe`](https://github.com/scrapy-plugins/zyte-spidermon/commit/8186fbe6d1c9233dc576ec725d3b2e046de032dd) · 3/27 checks passing

supports-pypy: no · license: no · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: no

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python is not declared
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config

**Packaging**

- ❌ [`pyproject-metadata`](REPORT.md#pyproject-metadata): no [project] table in pyproject.toml; setup.py exists
- ❌ [`hatchling`](REPORT.md#hatchling): no pyproject.toml
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): no .pre-commit-config.yaml
- ❌ [`actionlint`](REPORT.md#actionlint): no .pre-commit-config.yaml
- ❌ [`zizmor`](REPORT.md#zizmor): no .pre-commit-config.yaml
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/main.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ❌ [`changelog`](REPORT.md#changelog): no changelog file
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`trusted-publishing`](REPORT.md#trusted-publishing): no workflow publishes to PyPI
- ❌ [`publish-on-tag`](REPORT.md#publish-on-tag): no workflow publishes to PyPI
- ❌ [`separate-build-job`](REPORT.md#separate-build-job): no workflow publishes to PyPI
- ❌ [`bump-my-version`](REPORT.md#bump-my-version): no [tool.bumpversion] in pyproject.toml or .bumpversion.toml

## AI agents

### scrapy/scrapy-agent-plugin

[Repository](https://github.com/scrapy/scrapy-agent-plugin) · commit [`d424e42`](https://github.com/scrapy/scrapy-agent-plugin/commit/d424e42a35116c108e986614b75ec7cd9cf9909e) · 4/5 checks passing

has-sphinx-docs: no

**Documentation**

- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### scrapy/scrapy-mcp-official

[Repository](https://github.com/scrapy/scrapy-mcp-official) · commit [`5bfe7c9`](https://github.com/scrapy/scrapy-mcp-official/commit/5bfe7c9a8a9b080c2359e9b07a54e5ac190ac591) · 34/42 checks passing

supports-pypy: no · license: Apache-2.0 · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.1.2 (2026-09-07) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10

**Typing**

- ❌ [`typed-classifier`](REPORT.md#typed-classifier): no 'Typing :: Typed' classifier

**Tests and coverage**

- ❌ [`codecov-status`](REPORT.md#codecov-status): no Codecov config
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/checks.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### zytedata/agent-exam

[Repository](https://github.com/zytedata/agent-exam) · commit [`bc06918`](https://github.com/zytedata/agent-exam/commit/bc06918ba87a89f1f6c0bd87c97e50727060ccda) · 31/48 checks passing

supports-pypy: no · license: Apache-2.0 · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: yes · latest-release: 0.3.0 (2026-10-20) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`pep639-license`](REPORT.md#pep639-license): has license classifiers: License :: OSI Approved :: Apache Software License
- ❌ [`sdist-contents`](REPORT.md#sdist-contents): no include in [tool.hatch.build.targets.sdist]
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: issues

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov-status`](REPORT.md#codecov-status): patch status not disabled, project status target not 100% in codecov.yml
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`dependabot`](REPORT.md#dependabot): no .github/dependabot.yml
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/ci.yml

**Documentation**

- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ❌ [`no-docs-requirements`](REPORT.md#no-docs-requirements): found docs/requirements.in, docs/requirements.txt
- ❌ [`sphinx-scrapy-latest`](REPORT.md#sphinx-scrapy-latest): pinned to 0.8.10, latest is 0.15.0
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### zytedata/claude-measure-usage

[Repository](https://github.com/zytedata/claude-measure-usage) · commit [`692a185`](https://github.com/zytedata/claude-measure-usage/commit/692a1850a253566845478045e7cdb5500f883acd) · 19/38 checks passing

supports-pypy: no · license: Apache-2.0 · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.1.1 (2026-09-14) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`sdist-contents`](REPORT.md#sdist-contents): not included: docs, tox.ini
- ❌ [`project-urls`](REPORT.md#project-urls): missing URLs: changelog
- ❌ [`twine-check`](REPORT.md#twine-check): twine check runs in a workflow, not in tox

**Dependencies**

- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff-rules`](REPORT.md#ruff-rules): only the default rules are enabled
- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/checks.yml, .github/workflows/tests.yml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py; Markdown files: docs/tui-ux.md
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### zytedata/harness-run

[Repository](https://github.com/zytedata/harness-run) · commit [`b955fad`](https://github.com/zytedata/harness-run/commit/b955fad2e58aa276460cf86fc71c261dec63f911) · 14/32 checks passing

supports-pypy: no · license: Apache-2.0 · mypy: no · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.5.0 (2026-12-01) · unreleased-changes: no

**Packaging**

- ❌ [`sdist-contents`](REPORT.md#sdist-contents): no include in [tool.hatch.build.targets.sdist]
- ❌ [`twine-check`](REPORT.md#twine-check): twine check runs in a workflow, not in tox

**Dependencies**

- ❌ [`dependency-lower-bounds`](REPORT.md#dependency-lower-bounds): no lower bound: google-cloud-storage, google-auth, packaging, pyyaml, jsonschema
- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file
- ❌ [`type-checker`](REPORT.md#type-checker): no type checker found

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`ruff`](REPORT.md#ruff): no .pre-commit-config.yaml
- ❌ [`ruff-rules`](REPORT.md#ruff-rules): only the default rules are enabled
- ❌ [`actionlint`](REPORT.md#actionlint): no .pre-commit-config.yaml
- ❌ [`zizmor`](REPORT.md#zizmor): no .pre-commit-config.yaml

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py; Markdown files: docs/configuration.md, docs/gcp-setup.md, docs/getting-started.md, docs/harnesses-and-models.md, docs/local-runtime.md, docs/observability.md, docs/openrouter.md, docs/runs-and-sessions.md, docs/sandbox-runtime.md, docs/secrets-and-security.md, docs/structured-output.md
- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`bump-my-version`](REPORT.md#bump-my-version): no [tool.bumpversion] in pyproject.toml or .bumpversion.toml

### scrapy/sphinx-llm-friendly

[Repository](https://github.com/scrapy/sphinx-llm-friendly) · commit [`387a162`](https://github.com/scrapy/sphinx-llm-friendly/commit/387a162761a7d7a9a0e4618cb9545439a8364bad) · 26/39 checks passing

supports-pypy: no · license: MIT · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.7.0 (2026-10-03) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10

**Packaging**

- ❌ [`sdist-contents`](REPORT.md#sdist-contents): not included: tox.ini
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`dependency-lower-bounds`](REPORT.md#dependency-lower-bounds): no lower bound: docutils, tabulate

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

## Maintenance

### scrapy/sphinx-scrapy

[Repository](https://github.com/scrapy/sphinx-scrapy) · commit [`a740c8e`](https://github.com/scrapy/sphinx-scrapy/commit/a740c8e0f53c96209f65fa5f444eb3a02ca7b94b) · 22/39 checks passing

supports-pypy: no · license: BSD-3-Clause · mypy: yes · pyrefly: no · pylint: no · has-sphinx-docs: no · latest-release: 0.15.0 (2026-10-27) · unreleased-changes: yes

**Python versions**

- ❌ [`no-eol-python`](REPORT.md#no-eol-python): requires-python '>=3.10' allows 3.10 (EOL 2026-10-01); classifiers list 3.10
- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier; 3.15 not found in CI workflows or tox config
- ❌ [`python-classifiers`](REPORT.md#python-classifiers): no classifiers for 3.15

**Packaging**

- ❌ [`sdist-contents`](REPORT.md#sdist-contents): no include in [tool.hatch.build.targets.sdist]
- ❌ [`twine-check`](REPORT.md#twine-check): no twine check in tox config

**Dependencies**

- ❌ [`dependency-lower-bounds`](REPORT.md#dependency-lower-bounds): no lower bound: docutils, packaging, sphinx-copybutton, sphinx-design, sphinx-sitemap, sphinxcontrib-youtube, tomli
- ❌ [`min-deps-env`](REPORT.md#min-deps-env): no tox environment for minimum dependency versions

**Typing**

- ❌ [`py-typed`](REPORT.md#py-typed): no py.typed file

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Linting**

- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`pre-commit-updates`](REPORT.md#pre-commit-updates): outdated: ruff v0.11.13 (0.15.16 or later expected)

**Documentation**

- ❌ [`sphinx-docs`](REPORT.md#sphinx-docs): no docs/conf.py
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

**Releases**

- ❌ [`separate-build-job`](REPORT.md#separate-build-job): .github/workflows/publish.yml: job 'publish' builds and publishes

### scrapy/unattended-pr-guard

[Repository](https://github.com/scrapy/unattended-pr-guard) · commit [`f15191e`](https://github.com/scrapy/unattended-pr-guard/commit/f15191eebabc3dc4421f8fd205660e9040ef504e) · 10/14 checks passing

has-sphinx-docs: no

**Linting**

- ❌ [`pre-commit-tox`](REPORT.md#pre-commit-tox): no tox environment runs pre-commit run --all-files
- ❌ [`workflow-concurrency`](REPORT.md#workflow-concurrency): no cancel-in-progress: .github/workflows/ci.yml

**Documentation**

- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled

### zytedata/zyte-oss-maintenance

[Repository](https://github.com/zytedata/zyte-oss-maintenance) · commit [`1632272`](https://github.com/zytedata/zyte-oss-maintenance/commit/1632272aa918b3ad00484fdb2bd0583ca49effdf) · 17/24 checks passing

supports-pypy: no · license: Apache-2.0 · mypy: no · pyrefly: yes · pylint: no · has-sphinx-docs: no

**Python versions**

- ❌ [`latest-python`](REPORT.md#latest-python): no 'Programming Language :: Python :: 3.15' classifier

**Tests and coverage**

- ❌ [`codecov`](REPORT.md#codecov): no codecov/codecov-action step for coverage
- ❌ [`codecov-test-results`](REPORT.md#codecov-test-results): no codecov/codecov-action step with report_type: test_results
- ❌ [`branch-coverage`](REPORT.md#branch-coverage): no branch = true in coverage config, and no --cov-branch
- ❌ [`warnings-as-errors`](REPORT.md#warnings-as-errors): no "error" in pytest filterwarnings, and no -W error

**Documentation**

- ❌ [`readme-rst`](REPORT.md#readme-rst): README.md instead
- ⚠️ [`no-wiki`](REPORT.md#no-wiki): SyncError: fatal: could not read Username for 'https://github.com': terminal prompts disabled
