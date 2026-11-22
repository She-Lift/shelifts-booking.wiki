# SHE LIFTS Booking API

Technical reference for the SHE LIFTS Booking MVP. This wiki documents the implemented REST API on the `dev` branch (2026-11-22).

## Documentation

- [API Overview](API-Overview) — base URL, access control, response conventions and endpoint index.
- [Authentication](Authentication) — login, session verification and logout.
- [Users](Users) — customer administration and password management.

- [Punch Cards](Punch-Cards) — punch card types, customer assignments and credit history.
- [Workouts](Workouts) — standalone workout creation, retrieval, updates and cancellation.

## Future functionality

Booking management, workout templates for generating standalone workouts, and punch card revocation are not yet implemented. Punch card revocation awaits product-owner decisions. Workout templates are deferred until after booking management.

Booking-related integration tests for workout updates and cancellation remain pending.
