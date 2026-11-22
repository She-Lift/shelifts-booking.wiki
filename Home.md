# SHE LIFTS Booking API

Technical reference for the SHE LIFTS Booking MVP. This wiki documents the implemented REST API on the `dev` branch (2026-11-22).

## Documentation

- [API Overview](API-Overview) — base URL, access control, response conventions and endpoint index.
- [Authentication](Authentication) — login, session verification and logout.
- [Users](Users) — customer administration and password management.

- [Punch Cards](Punch-Cards) — punch card types, customer assignments and credit history.
- [Workouts](Workouts) — standalone workout creation, retrieval, updates and cancellation.
- [Bookings](Bookings) — booking creation, customer cancellations, credit transactions and concurrency rules.

## Future functionality

Workout templates for generating standalone workouts and punch card revocation are deferred. Punch card revocation awaits product-owner decisions. Booking management endpoints have been drafted; comprehensive integration and concurrency testing is still pending.

Product-owner decisions about weekly limits, validity dates, workout moves and refund edge cases remain open.
