---
name: add-bitvavo-endpoint
description: Adds a new Bitvavo API endpoint to the Python SDK with matching REST, WebSocket, testApi example, and docs. Use when implementing or wrapping a new Bitvavo API method.
disable-model-invocation: true
---

# Add Bitvavo endpoint

## 1. Confirm in official docs

From https://docs.bitvavo.com/ note:

- HTTP path and method (or WebSocket `action` name)
- Public vs private (authentication required?)
- Required vs optional parameters and response shape
- Rate limit weight

## 2. Add REST method on `Bitvavo`

In `python_bitvavo_api/bitvavo.py`:

- Public: `createPostfix(options)` + `publicRequest(self.base + '<path>' + postfix)`
- Private: `privateRequest('<endpoint>', postfix, body, '<METHOD>')`
- Follow camelCase naming and 2-space indent
- Add a short comment listing `options` keys when non-obvious

## 3. Add WebSocket support

In nested `Bitvavo.websocket`:

1. New method: register callback, set `action` in payload, `doSend(..., private)` if needed
2. In `on_message`, add `elif` for the `action` string → invoke callback

Mirror an existing pair (e.g. `ticker24h` REST + WS) for structure.

## 4. Extend `testApi.py`

Add a commented example in `testREST` or `testWebsockets`, matching surrounding style. Do not commit real API keys.

## 5. Update docs (if user-facing)

| Surface | File |
|---------|------|
| WebSocket | `README.md` |
| REST | `docs/rest.md` |

Link parameter details to Bitvavo docs; do not paste full API reference.

## 6. Verify

- Run public calls without keys, or ask the user to test private flows
- There is no pytest — manual checks only
