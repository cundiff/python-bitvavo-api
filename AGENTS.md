# Agent guide — python-bitvavo-api

Official Python wrapper for [Bitvavo API v2](https://docs.bitvavo.com/). Single-package SDK: REST and WebSocket live in `python_bitvavo_api/bitvavo.py`.

## Cursor configuration

| Type | Location |
|------|----------|
| Rules (always-on + file-scoped) | [.cursor/rules/](.cursor/rules/) |
| Skills (workflows) | [.cursor/skills/](.cursor/skills/) |

**Skills**

- `learn-bitvavo-sdk` — repo map, entry points, manual verification
- `add-bitvavo-endpoint` — add REST + WebSocket + testApi + docs
- `release-bitvavo-sdk` — TestPyPI → PyPI release process

## Quick start

```bash
python -m pip install -e .
python python_bitvavo_api/testApi.py
```

Use placeholder or omitted keys for public endpoints only. See [README.md](README.md) for WebSocket examples and [docs/rest.md](docs/rest.md) for REST.

## Key files

- `python_bitvavo_api/bitvavo.py` — all SDK logic
- `python_bitvavo_api/testApi.py` — manual integration examples (not pytest)
- `CONTRIBUTING.md` — release process
- `setup.py` — package version and dependencies

## Constraints for agents

- No automated test suite; verify with `testApi.py` or public API calls
- Never commit real `APIKEY` / `APISECRET`
- New endpoints must match https://docs.bitvavo.com/ — do not invent API surface
