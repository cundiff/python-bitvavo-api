---
name: release-bitvavo-sdk
description: Releases a new python-bitvavo-api version via bump.py, GitHub Actions, TestPyPI, and production PyPI. Use for version bumps, publishing, or following CONTRIBUTING release steps.
disable-model-invocation: true
---

# Release Bitvavo SDK

Full detail: [CONTRIBUTING.md](../../../CONTRIBUTING.md). Do not commit version bumps unless the user requested a release.

## Prerequisites

- Changes merged to `master` after PR approval
- [PyPI history](https://pypi.org/project/python-bitvavo-api/#history) reviewed for semver

## Release workflow

1. **Choose version** — semver from latest PyPI release (e.g. `1.4.3`)

2. **Run Release action** — [.github/workflows/release.yml](../../../.github/workflows/release.yml)
   - Workflow dispatch with `version` input
   - Runs `.scripts/bump.py` → updates `version="vX.Y.Z"` in `setup.py`
   - Commits, tags `vX.Y.Z`, publishes to **TestPyPI**

3. **Test TestPyPI package** — clean venv:

   ```bash
   python3 -m pip install --index-url https://test.pypi.org/simple/ python-bitvavo-api
   ```

   Smoke-test per README (public `time()` / `markets()` is enough for a quick check).

4. **Publish production**
   - Open the **draft** GitHub release created by the action
   - Add release notes → **Publish**
   - Triggers publish workflow → [pypi.org/project/python-bitvavo-api](https://pypi.org/project/python-bitvavo-api/)

## Agent constraints

- Do not run release workflows or push tags unless the user explicitly asks
- Never put PyPI or GitHub tokens in the repo
