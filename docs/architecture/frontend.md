# Frontend architecture

Candidate `aabcdbb` has an Angular app organized around traveler, provider and Admin route groups. `src/app/app.routes.ts` composes application routes and lazy feature entry points. Admin routes have a dedicated layout and route group. Domain API clients connect pages to the backend.

To trace a feature, follow its route and guards to the component, client method, backend mount and response schema. Check redirects, environment-specific routes, loading and error states, and the selected build configuration. Backend enforcement provides the authoritative role and ownership boundary.

Frontend reference `f96ddd2` contains traveler verification matrices and About/Contact work. Check feature ancestry before attributing its behavior to the Admin candidate. See [modules](../modules/index.md) and [API contracts](api-contract-index.md).
