# Sumsmaster

[Product page](https://matthewdeanmartin.github.io/sumsmaster/)

<!-- TODO (generated from template — delete this block once done)
  - [ ] Replace this description with a real one-paragraph summary
  - [ ] Update pyproject.toml [project] keywords with real search terms
  - [ ] Update pyproject.toml classifiers Development Status (3-Alpha → 4-Beta → 5-Production)
  - [ ] Update pyproject.toml description (shown on PyPI)
  - [ ] Add a PyPI badge: https://badge.fury.io/py/sumsmaster
  - [ ] Add a CI badge from your GitHub Actions build.yml
  - [ ] Fill in docs/overview/README.md with a real project overview
  - [ ] Add real subcommands to sumsmaster/cli.py and update scripts/basic_checks.sh
  - [ ] Register project on Read the Docs and point it at mkdocs.yml
  - [ ] Set up PyPI OIDC trusted publishing (no token needed) for publish_to_pypi.yml
  - [ ] Run `make pre-commit-install` to install git hooks
  - [ ] Run `make gha-upgrade` after first push to pin GHA action SHAs
  - [ ] Add project-specific words to private_dictionary.txt
  - [ ] Update SECURITY.md scope section with what's actually in scope for this project
  - [ ] Update CHANGELOG.md 0.1.0 entry with real release notes
-->

Practice mental arithmetic by learning the tricks behind it. Sumsmaster picks problems for the trick you are working on
and tracks which ones you have mastered. It has no third-party dependencies.

## Installation

```bash
pipx install sumsmaster
```

Or with pip:

```bash
pip install sumsmaster
```

### Run from a git clone, without installing

This needs only Python and tkinter: no pip, no virtual environment and no access to PyPI.

```bash
git clone https://github.com/matthewdeanmartin/sumsmaster.git
cd sumsmaster
python -m sumsmaster gui
```

No git? Use **Code > Download ZIP** on GitHub, unzip it, and run the last command in that folder.

## Usage

```bash
sumsmaster --help
sumsmaster tricks     # list the trick taxonomy
sumsmaster coverage   # trick-coverage report over the fact space
sumsmaster gui        # graphical app: profiles, plans, practice, progress
```

The GUI (also installed as `sumsmaster-gui`) is the free, self-hosted
edition: local unauthenticated profiles stored under `~/.sumsmaster/`, plan
selection, trick-weighted practice with mastery tracking, and pause/resume.
It needs tkinter, which ships with CPython on Windows/macOS; on Debian/Ubuntu
install `python3-tk`.

## Sumsmaster Lite

[`sumsmaster_lite/`](sumsmaster_lite/) contains the static Angular edition for GitHub Pages. It provides the same
plans, trick-weighted practice, mastery tracking, session resume, trick library, and coverage analysis for one learner,
persisted entirely in browser `localStorage`.

## Contributing

See [CONTRIBUTING.md](docs/extending/CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
