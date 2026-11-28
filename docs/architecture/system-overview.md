# System architecture

```mermaid
flowchart LR
  Users["Traveler, provider and Admin"] --> Angular["Angular frontend"]
  Angular --> API["FastAPI academic runtime"]
  API --> Data["SQLAlchemy and SQL Server"]
  API --> Integrations["Configured AI, map, weather and email services"]
```

The documented pair is Angular `aabcdbb` and FastAPI `c6e4394`. The diagram groups supported service boundaries. Some directions or map interactions are launched by the client. Mobile is a declared scope item with source pending confirmation.

See [frontend](frontend.md), [backend](backend.md), [data model](data-model.md), [contract index](api-contract-index.md) and [release baselines](../project/release-baselines.md).
