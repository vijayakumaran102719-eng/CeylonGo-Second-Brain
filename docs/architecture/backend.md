# Backend architecture

At `c6e4394`, `app/main.py` selects the MVP app in `app/main_mvp.py`. FastAPI routers expose transport contracts and dispatch to services. Pydantic schemas validate requests and shape responses. SQLAlchemy and the MVP session layer connect services to SQL Server. Tests include isolated fixtures and separate historical legacy suites.

The MVP mounts core routers under both `/api` and `/api/v1`. Individual mounts for Admin, wallet, map, recommendations and weather have their own prefix conventions. The retained legacy runtime has its own registration and database footprint.

Confirm the entry point and schema profile before comparing behavior. Use the [contract index](api-contract-index.md) and [data model](data-model.md).
