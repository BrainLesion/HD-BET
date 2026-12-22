# HD-BET

Python package `brainles_hd_bet` (Poetry, PyPI name `brainles_hd_bet`). It wraps the HD-BET brain extraction network (Isensee et al., Hum Brain Mapp 2019) with an easy-to-use Python API: `from brainles_hd_bet import run_hd_bet` (see `test.py`).

## Layout
- `brainles_hd_bet/`: package code, the model weights are in `brainles_hd_bet/model_weights/`.
- `test.py`: small usage example, there is no test suite yet.

## Commands
```bash
poetry install --with dev
poetry run pytest   # no tests exist yet, new behavior should come with one
```
Python >= 3.8 is declared in `pyproject.toml`. Releases are built by the release workflow, the version comes from git tags (poetry-dynamic-versioning), so never edit a version number.

## Rules for reviews and answers

- This repository is public, so everything you write here is public. Never quote patient data, credentials or private information about people.
- Claude only reviews and answers in this repository, it does not push to branches.
- Report problems that a change introduces and that you checked, with the file and line. Do not comment on formatting: it is done automatically by black (a maintainer comments `/format` on the pull request).
- Check the numerics of image code: array axes and orientation, voxel spacing, dtype and value range, and whether label maps stay integer-valued.
- Check that a change keeps the public API and the documented behavior (README, `docs/`) consistent, and that new behavior has a test.
