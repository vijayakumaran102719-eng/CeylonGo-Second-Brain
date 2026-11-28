# Testing strategy

| Layer | Evidence required |
| --- | --- |
| Unit and contract | Request validation, presenter behavior, status and error mapping, and permission checks |
| Frontend and backend integration | Pinned pair, expected response, authentication and ownership for two synthetic actors |
| Isolated SQL Server | Schema profile, migration rerun, allocation consistency and concurrent confirmation |
| Browser acceptance | Full academic paths, responsive layouts, unavailable states and accessible interaction |
| External service acceptance | Authorized environment, expected data exposure and known limits for map, weather, AI and email |

Use targeted tests during development and report the broader regression result separately. Record stubs, exclusions and environment in the [ledger](verification-ledger.md). Map checks back to [requirements](../requirements/traceability.md).
