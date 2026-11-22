# SHE LIFTS Booking API

Technical reference for the SHE LIFTS Booking MVP on the `dev` branch. This wiki describes the API endpoints developed to date, their expected contracts, and outstanding implementation and product decisions. It is not a certification that all endpoints have passed integration or concurrency testing.

## Documentation

- [API Overview](API-Overview) — base URL, authentication, response conventions, and complete endpoint index.
- [Authentication](Authentication) — login, session verification, logout, and outstanding session security work.
- [Users](Users) — customer administration and password management.
- [Punch Cards](Punch-Cards) — punch card types, customer assignments, and credit history.
- [Workouts](Workouts) — standalone workout creation, retrieval, modification, and cancellation.
- [Bookings](Bookings) — booking creation, customer cancellations, and credit transactions.

## Implementation status

The documented API currently covers **31 endpoints**: Health (1), Authentication (3), Users (7), Punch Cards (10), Workouts (5), and Bookings (5). Endpoints described here were developed during the MVP implementation; deployment state and comprehensive test coverage should be verified against the current server branch.

Full booking integration and concurrency tests remain outstanding, particularly when booking creation, workout updates, workout cancellation, and customer cancellation happen concurrently.

## Deferred features and open decisions

- **Workout templates:** future bulk generation of independent workouts; not part of the current API.
- **Assigned punch card revocation:** endpoint deferred until the product owner approves its effects on credits and bookings.
- **Product rules:** weekly punch card limits, validity end-date inclusion, handling of moved workouts, refunds to expired/revoked cards, and account deactivation effects on bookings require confirmation.
- **Security hardening:** see [Authentication](Authentication) and [Users](Users) for implementation notes.

See [API Overview](API-Overview) for the authoritative endpoint index; future endpoints are not included in that list until developed.
