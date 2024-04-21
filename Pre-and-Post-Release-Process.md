# Pre-Release

1. Create a `prep-for-release` branch
1. Have Github generate a draft release, and have it auto-generate release notes
1. Copy the auto-generated release notes into `CHANGELOG` and cancel the release process
1. Sort the entries in `CHANGELOG` until conforming to your linking.
1. Change the version in `pyqtgraph/__init__.py` to conform to the release version
1. Commit the changes in the `prep-for-release` branch push and merge
1. When merged, have Github draft a new release, copy/paste the respective portion from `CHANGELOG` to the release notes field
1. Generate Release With GitHub

# Post-Release

1. Create a `post-release` branch
1. Bump the version in `pyqtgraph/__init__.py` to the next patch version with `dev0` appended (for example: 0.13.5 -> 0.13.6dev0)
1. Merge branch

# Bump Dependencies

Check the following files and update accordingly:

*. `pyproject.toml` 
*. `setup.py`
*. `tox.ini`
*. `binder/requirements.txt` and `binder/runtime.txt`
*. `.github/workflows/etc/environment*.yaml` and `.github/workflows/requirements.txt`
*. `.github/workflows/main.yml`
