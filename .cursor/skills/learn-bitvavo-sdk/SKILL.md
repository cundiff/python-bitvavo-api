---
name: learn-bitvavo-sdk
description: Maps the Bitvavo Python SDK layout, entry points, REST/WebSocket flow, and manual verification. Use when onboarding to the repo, asking how the SDK works, or before the first code change.
disable-model-invocation: true
---

# Learn Bitvavo SDK

## 1. Read project context

- Start with [AGENTS.md](../../../AGENTS.md) at the repo root
- Rules in `.cursor/rules/` (especially `repo-overview`, `sdk-conventions`)

## 2. Entry points

`Bitvavo` constructor options (case-insensitive keys):

| Key | Purpose |
|-----|---------|
| `APIKEY` / `APISECRET` | Authenticated REST and private WebSocket |
| `DEBUGGING` | Verbose request/response logging |
| `RESTURL` / `WSURL` | Override API endpoints |
| `ACCESSWINDOW` | Signature time window (default 10000 ms) |

```python
from python_bitvavo_api.bitvavo import Bitvavo

bitvavo = Bitvavo({'APIKEY': '<key>', 'APISECRET': '<secret>', 'DEBUGGING': False})
ws = bitvavo.newWebsocket()
```

## 3. Trace one REST and one WebSocket call

In `python_bitvavo_api/bitvavo.py`:

- **REST**: `time()` → `publicRequest` → `updateRateLimit`
- **WebSocket**: `ticker24h(options, callback)` → sets `action: getTicker24h` → `on_message` dispatches to `callbacks['ticker24h']`

## 4. Manual verification

No pytest. From repo root (with deps installed):

```bash
python -m pip install -e .
python python_bitvavo_api/testApi.py
```

Public methods (`time()`, `markets()`) work without API keys. Full `testApi.py` needs valid credentials for private calls.

## 5. Rate limits

- 1000 weight points per minute per IP or API key
- REST: remaining weight in response headers
- WebSocket: track with `bitvavo.getRemainingLimit()`
- Ban / reset: error code `105`; see `updateRateLimit` and `rateLimitThread`

Official weights: https://docs.bitvavo.com/
