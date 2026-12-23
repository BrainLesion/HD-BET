# HD-BET

Python package `brainles_hd_bet` (Poetry). It wraps the HD-BET brain extraction network (Isensee et al., Hum Brain Mapp 2019) with an easy-to-use Python API: `from brainles_hd_bet import run_hd_bet`.

## Layout
- `brainles_hd_bet/`: package code: `run.py` (`run_hd_bet`), `hd_bet.py` (command line `hd-bet`), `predict_case.py`, `data_loading.py`, `network_architecture.py`, `config.py`, `utils.py`.
- `brainles_hd_bet/model_weights/`: five binary model files (`0.model` to `4.model`), excluded from the PyPI package in `pyproject.toml`. Do not try to read them, and point out every change to them.
- `test.py`: contains only the import `from brainles_hd_bet import run_hd_bet`, there is no test suite yet.

## Commands
```bash
poetry install
poetry run pytest   # no tests exist yet, new behavior should come with one
```
Python >= 3.8 is declared in `pyproject.toml`. Releases are built by the release workflow, the version comes from git tags (poetry-dynamic-versioning), so never edit a version number.

## Rules for reviews and answers

- This repository is public, so everything you write here is public. Never quote patient data, credentials or private information about people.
- Claude pushes only when a user with write access asks for it with `@claude`. It never pushes to the default branch and never force-pushes. It works on the branch of the pull request, or on a new branch. For a pull request from a fork it pushes to a branch `pr-N` of this repository, not to the fork. A review that nobody asked to fix does not push.
- Report problems that a change introduces and that you checked, with the file and line. Do not comment on formatting: the lint workflow checks it with black, and a separate autoformat workflow fixes it. Never write a slash command (a word that starts with `/`) in a comment, because comments can trigger that workflow.
- Check the numerics of image code: array axes and orientation, voxel spacing, dtype and value range, and whether label maps stay integer-valued.
- Check that a change keeps the public API and the documented behavior (README and the Sphinx documentation in `docs/source`, where the repository has one) consistent, and that new behavior has a test.
