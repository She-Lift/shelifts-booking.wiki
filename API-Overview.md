# API Overview

## Base URL

Local backend: `http://localhost:3000/api` (assuming the configured port is 3000). The React client uses relative `/api` paths through the Vite proxy during development.

## Authentication and authorization

Authentication is session-based using Express and PostgreSQL. A successful login returns a session cookie (`connect.sid`). Send the cookie with subsequent protected requests. Same-origin browser requests include cookies by default. In Postman, use the same cookie jar for a login and subsequent requests.

Access is controlled by the server-side ACL. Public endpoints require no session. Protected endpoints require an authenticated, active account with an allowed role (`admin` or `customer`).

JSON request bodies should use `Content-Type: application/json`. Request bodies generally use camelCase, while database-backed list/detail responses use snake_case. Booking creation accepts **numeric** `workoutId` and `punchCardId` (positive JavaScript safe integers); punch card assignment currently accepts **string** `userId` and `punchCardTypeId`. Path parameters are URL strings. PostgreSQL `BIGINT` values are normally returned as strings by `pg` unless a route explicitly converts them. Authentication and user response ID examples should be checked against the running backend before relying on a particular JSON type.

Workout timestamps include a timezone/offset and are typically returned in UTC. Punch card validity dates use `YYYY-MM-DD`. Present workout times in `Europe/Stockholm`. Route-generated errors generally contain a `message` field; `204 No Content` responses have no body.

## Endpoint index

| Method | Path | Access | Description |
|---|---|---|---|
| GET | `/api/health` | Public | Health check |
| POST | `/api/auth` | Public | Log in |
| GET | `/api/auth` | Admin, Customer | Verify session |
| DELETE | `/api/auth` | Admin, Customer | Log out |
| POST | `/api/users` | Admin | Create customer |
| GET | `/api/users` | Admin | List customers |
| GET | `/api/users/:id` | Admin | Retrieve customer |
| PATCH | `/api/users/me/password` | Admin, Customer | Change own password |
| PATCH | `/api/users/:id/password` | Admin | Reset customer password |
| PATCH | `/api/users/:id/deactivate` | Admin | Deactivate customer account |
| PATCH | `/api/users/:id/activate` | Admin | Reactivate customer account |
| POST | `/api/punch-cards/types` | Admin | Create punch card type |
| GET | `/api/punch-cards/types` | Admin | List punch card types |
| GET | `/api/punch-cards/types/:id` | Admin | Retrieve punch card type |
| PATCH | `/api/punch-cards/types/:id` | Admin | Update punch card type |
| PATCH | `/api/punch-cards/types/:id/deactivate` | Admin | Deactivate punch card type |
| PATCH | `/api/punch-cards/types/:id/activate` | Admin | Reactivate punch card type |
| POST | `/api/punch-cards` | Admin | Assign punch card to customer |
| GET | `/api/punch-cards` | Admin | List assigned punch cards |
| GET | `/api/punch-cards/me` | Customer | List own punch cards |
| GET | `/api/punch-cards/:id` | Admin | Retrieve assigned punch card |
| POST | `/api/workouts` | Admin | Create standalone workout |
| GET | `/api/workouts` | Admin, Customer | List workouts |
| GET | `/api/workouts/:id` | Admin, Customer | Retrieve workout |
| PATCH | `/api/workouts/:id` | Admin | Update workout |
| PATCH | `/api/workouts/:id/cancel` | Admin | Cancel workout and refund affected bookings |
| GET | `/api/bookings` | Admin | List all bookings |
| GET | `/api/bookings/me` | Customer | List own bookings |
| GET | `/api/bookings/:id` | Admin | Retrieve booking |
| POST | `/api/bookings` | Customer | Book workout with a selected punch card |
| PATCH | `/api/bookings/:id/cancel` | Customer | Cancel own booking and refund eligible credit |

For detailed API contracts, business rules, and examples, see [Authentication](Authentication), [Users](Users), [Punch Cards](Punch-Cards), [Workouts](Workouts), and [Bookings](Bookings).

## GET /api/health

Public endpoint that checks whether the API responds. No request body is required. It does not itself test database connectivity.

**200 OK**

```json
{
  "status": "ok",
  "message": "SHE LIFTS API is running"
}
```

## Common status codes

| Status | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Successful request without response body |
| 400 | Invalid request data |
| 401 | Authentication required or invalid login credentials |
| 403 | Access denied or incorrect current password |
| 404 | Requested resource not found or required active resource unavailable |
| 409 | Resource conflict, such as a duplicate punch card type name, concurrent account change, invalid workout state, insufficient workout capacity, or a booking rule violation |
| 500 | Unexpected server error |

## Implementation and verification notes

- The endpoint index contains currently developed routes, not deferred features such as punch card revocation, workout templates, or manual workout completion.
- Refund handling on administrative workout cancellation is provisional pending product-owner confirmation.
- Full integration/concurrency testing of booking operations remains pending; consult the individual resource pages for specific cases.
- The `dev` source links below are references, not proof that deployed environments or current code match these examples.

## Source references

- [ACL](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/config/acl.json)
- [Health route](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/health.js)
- [Authentication routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/auth.js)
- [User routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/users.js)
- [Punch card routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/punchCards.js)
- [Workout routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/workouts.js)
- [Booking routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/bookings.js)
