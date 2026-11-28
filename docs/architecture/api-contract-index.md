# API contract index

Observed examples below apply to backend candidate `c6e4394`. The route mount and handler schema are authoritative for this snapshot. The requirements document contains illustrative paths.

| Contract area | Example mount or operation | Source group |
| --- | --- | --- |
| Traveler identity | `POST /api/v1/auth/login`, `GET /api/v1/auth/me` | MVP auth and account |
| Bookable discovery | `GET /api/v1/homestays`, `/api/v1/rental-vehicles`, `/api/v1/activities`, `/api/v1/tour-guides` | Category routers |
| Booking and payments | `POST /api/v1/bookings`, `GET /api/v1/bookings/my`, `POST /api/v1/payments/simulate` | MVP bookings and payments |
| Provider | `GET /api/v1/providers/me`, `GET /api/v1/provider/listings` | MVP providers and listing management |
| Admin | `GET /api/v1/admin/providers`; auth and management under `/api/v1/admin` | MVP admin and dedicated Admin routers |
| Discovery tools | `POST /api/v1/itinerary/generate`, `GET /api/v1/map/markers`, `GET /api/v1/weather/forecast` | Itinerary, map and weather |
| Community | `GET /api/v1/community/posts` | MVP community |
| Extensions | `GET /api/v1/provider/wallet`, `GET /api/v1/recommendations/home` | MVP wallet and recommendations |

For integration work confirm exact method, prefix, request shape, response, role or ownership requirements, and expected errors in the selected revision. [Module details](../modules/index.md) link operations to user workflows.
