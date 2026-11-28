# MVP runtime and API compatibility

**Status** Observed at backend `c6e4394`.

`app/main.py` selects the lean academic runtime. Core routers mount under two API prefixes for client compatibility. The legacy runtime is retained separately. Document the selected runtime, check per-router mount behavior, and test client compatibility before changing these routes.

See [backend architecture](../architecture/backend.md) and [API contracts](../architecture/api-contract-index.md).
