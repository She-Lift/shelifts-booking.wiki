# Bookings

## Overview

Booking Management connects customers, standalone workouts and issued punch cards. A customer can book a future workout with a punch card they own, review their bookings, and cancel a booking under the six-hour cancellation rule. Administrators can list and inspect all bookings.

A successful booking consumes **one credit**, and an eligible customer cancellation restores **one credit** to the original punch card. Each balance change is recorded in `credit_transactions`. Booking creation and cancellation are transactional.

See [API Overview](API-Overview), [Authentication](Authentication), [Punch Cards](Punch-Cards), and [Workouts](Workouts).

## Authentication and authorization

All endpoints require an authenticated, active account and the `connect.sid` session cookie. Access is enforced by the server-side ACL.

| Role | Permissions |
|---|---|
| Admin | List all bookings; retrieve one booking by ID |
| Customer | List their own bookings; create bookings; cancel their own bookings |

The authenticated customer is always identified using `request.user.id`. No `userId` is accepted in a booking creation request. Unauthorized access returns `401`, and insufficient role permissions return `403`. Customers cannot query another customer's bookings or cancel them by modifying an ID.

## Endpoint index

| Method | Path | Role | Success |
|---|---|---|---|
| GET | `/api/bookings` | Admin | `200 OK` |
| GET | `/api/bookings/me` | Customer | `200 OK` |
| GET | `/api/bookings/:id` | Admin | `200 OK` |
| POST | `/api/bookings` | Customer | `201 Created` |
| PATCH | `/api/bookings/:id/cancel` | Customer | `204 No Content` |

## API conventions

- The base route is `/api/bookings`. JSON requests use `Content-Type: application/json`.
- `workoutId` and `punchCardId` in the **POST request body are JSON numbers**, not strings. They must be positive JavaScript safe integers (`Number.isSafeInteger`).
- Path parameter `:id` is a positive decimal string within PostgreSQL's signed `BIGINT` range, without leading zeros, as implemented in the route.
- PostgreSQL `BIGINT` identifiers in responses are strings by default with `pg`, including `bookingId`.
- Read responses from `vw_bookings` use snake_case. The booking creation request uses camelCase.
- Successful `204` responses have no response body. Error responses contain a `message` property.
- Booking times are returned as timezone-aware ISO timestamps (typically UTC); display them in `Europe/Stockholm` on the client.

## Read model: `vw_bookings`

The view joins `bookings`, `users`, `workout_sessions`, `user_punch_cards`, and `punch_card_types`. It includes the booking's status and cancellation time, customer username, workout information, and punch card type name. `workout_session_id` is exposed as `workout_id` to match the public `/api/workouts` naming.

```sql
CREATE OR REPLACE VIEW vw_bookings AS
SELECT
    b.id,
    b.user_id,
    u.username,
    b.workout_session_id AS workout_id,
    ws.title AS workout_title,
    ws.starts_at AS workout_starts_at,
    ws.ends_at AS workout_ends_at,
    ws.status AS workout_status,
    b.user_punch_card_id,
    pct.name AS punch_card_type_name,
    b.status,
    b.created_at,
    b.cancelled_at
FROM bookings b
INNER JOIN users u ON b.user_id = u.id
INNER JOIN workout_sessions ws ON b.workout_session_id = ws.id
INNER JOIN user_punch_cards upc ON b.user_punch_card_id = upc.id
INNER JOIN punch_card_types pct ON upc.punch_card_type_id = pct.id;
```

The view is for reading. Mutations use the underlying tables in a PostgreSQL transaction.

### Booking response schema

```json
{
  "id": "1",
  "user_id": "5",
  "username": "anna",
  "workout_id": "3",
  "workout_title": "Full Body Strength",
  "workout_starts_at": "2026-12-01T17:00:00.000Z",
  "workout_ends_at": "2026-12-01T18:00:00.000Z",
  "workout_status": "scheduled",
  "user_punch_card_id": "2",
  "punch_card_type_name": "8 Sessions",
  "status": "booked",
  "created_at": "2026-11-22T09:00:00.000Z",
  "cancelled_at": null
}
```

The JSON above is illustrative, not a live booking.

## GET /api/bookings

**Admin only.** Returns all bookings, including active, cancelled and historical records, sorted by `created_at DESC, id DESC`.

```http
GET /api/bookings
```

**200 OK:** An array of booking objects in the schema above. Returns `[]` if none exist. No request body is needed.

**Authorization errors:** `401` unauthenticated; `403` customer role.

## GET /api/bookings/me

**Customer only.** Returns bookings belonging to the currently authenticated customer, including upcoming, historical and cancelled bookings, sorted by `workout_starts_at DESC, id DESC`.

```http
GET /api/bookings/me
```

The query filters on `user_id = request.user.id`; the caller does not supply a customer ID.

**200 OK:** An array of booking objects, or `[]` when the customer has no bookings.

**Authorization errors:** `401` unauthenticated; `403` admin role.

**Routing note:** Register `/me` before `/:id` in both the route file and applicable ACL ordering.

## GET /api/bookings/:id

**Admin only.** Returns any booking by ID, regardless of booking status or customer account state.

```http
GET /api/bookings/1
```

**200 OK:** One booking object in the schema above.

| Status | Reason | Example message |
|---|---|---|
| 400 | Invalid booking ID | `Invalid booking ID.` |
| 401 | Not authenticated | Authentication middleware response |
| 403 | Not an admin | ACL middleware response |
| 404 | Booking does not exist | `Booking not found.` |

## POST /api/bookings

**Customer only.** Books a specific standalone workout using a selected punch card.

### Request

```http
POST /api/bookings
Content-Type: application/json
```

```json
{
  "workoutId": 5,
  "punchCardId": 2
}
```

| Property | Type | Required | Validation |
|---|---|---|---|
| `workoutId` | JSON number | Yes | Positive safe integer |
| `punchCardId` | JSON number | Yes | Positive safe integer |

**201 Created**

```json
{
  "message": "Workout booked successfully.",
  "bookingId": "1"
}
```

### Booking checks

The request is accepted only when:

1. The workout exists, is `scheduled`, and has not started.
2. Its active booking count is lower than its capacity. `booked` and `completed` occupy slots; cancelled statuses do not.
3. The customer has no existing active booking for the same workout.
4. The selected punch card belongs to the authenticated customer and has status `active`.
5. The workout's **Stockholm-local calendar date** is within the punch card's validity dates.
6. At least one credit remains.
7. The optional weekly limit has not been reached for that punch card.

**Temporary booking assumptions pending product-owner confirmation:** validity dates are inclusive; weekly limits count active and completed bookings **per punch card**, Monday–Sunday in `Europe/Stockholm`. The customer explicitly selects a card, so no automatic selection priority is implemented.

### Transaction and concurrency

Within one transaction, the route locks the workout row (`FOR UPDATE`), checks status/capacity/duplicate bookings, locks the selected punch card (`FOR UPDATE`), validates credits and weekly bookings, and then:

1. Inserts into `bookings` with status `booked`.
2. Decrements `user_punch_cards.remaining_credits` by 1.
3. Inserts a `credit_transactions` entry with `amount = -1`, `reason = 'booking'`, and `performed_by = request.user.id`.
4. Commits the transaction.

On error, the transaction is rolled back. All booking mutations must follow a compatible locking strategy to prevent overbooking and overspending.

### Error responses

| Status | Scenario | Message |
|---|---|---|
| 400 | Invalid workout ID | `Invalid workout ID.` |
| 400 | Invalid punch card ID | `Invalid punch card ID.` |
| 401 | No valid session | Authentication middleware response |
| 403 | Not a customer | ACL middleware response |
| 404 | Workout does not exist | `Workout not found.` |
| 404 | Card missing or owned by another customer | `Punch card not found.` |
| 409 | Workout not scheduled | `Workout is not available for booking.` |
| 409 | Workout started | `Workout has already started.` |
| 409 | Existing booking | `You have already booked this workout.` |
| 409 | No places available | `Workout is fully booked.` |
| 409 | Card revoked | `Punch card is revoked.` |
| 409 | Workout outside card validity | `Punch card is not valid for this workout.` |
| 409 | No remaining credits | `Punch card has no remaining credits.` |
| 409 | Weekly limit reached | `Weekly session limit reached.` |

Unexpected database errors are forwarded to centralized error handling.

## PATCH /api/bookings/:id/cancel

**Customer only.** Cancels a booking owned by the authenticated customer. No request body is needed.

```http
PATCH /api/bookings/1/cancel
```

**204 No Content** on successful cancellation. Returns `204` again for a booking already cancelled by the same customer, without a second refund.

### Cancellation rules

- The booking must belong to `request.user.id` and have status `booked`.
- Its workout must have status `scheduled`.
- Cancellation is permitted **at least six hours before** workout start; the time check uses PostgreSQL `clock_timestamp()`.
- The booking is changed to `cancelled_by_customer` and `cancelled_at` is set.
- One credit is restored to the **original** punch card, with a `credit_transactions` entry: `amount = 1`, `reason = 'cancellation'`, `performed_by = request.user.id`.
- Cancellation, credit refund and ledger entry are committed together or rolled back together.
- A refunded credit does not extend the original punch card's validity dates or change its revoked status.

The route first identifies the booking's workout and checks ownership. Inside the transaction it locks the workout, rechecks and locks the booking, and then updates the punch card. This matches the workout-first locking convention used in workout cancellation and booking creation.

### Error responses

| Status | Scenario | Message |
|---|---|---|
| 400 | Invalid booking ID | `Invalid booking ID.` |
| 401 | Not authenticated | Authentication middleware response |
| 403 | Not a customer | ACL middleware response |
| 404 | Booking does not exist or belongs to another customer | `Booking not found.` |
| 409 | Booking is not cancellable | `Booking cannot be cancelled.` |
| 409 | Workout is not scheduled | `Workout is not available for cancellation.` |
| 409 | Less than six hours remain | `Booking cannot be cancelled less than 6 hours before the workout.` |

The current implementation treats a repeat customer cancellation as idempotent. It does not let customers cancel a booking already cancelled by an administrator.

## Data integrity and credit history

The system stores current credit balances in `user_punch_cards.remaining_credits` and the event history in `credit_transactions`. These must remain consistent.

| Event | Amount | Reason | Effect |
|---|---:|---|---|
| Punch card assignment | Positive initial credits | `card_issued` | Initial balance |
| Workout booking | -1 | `booking` | Consumes a credit |
| Eligible customer cancellation | +1 | `cancellation` | Restores a credit |
| Administrator cancels a workout | +1 per booked customer | `cancellation` | Restores credits to original cards (provisional product rule) |

The partial unique index `ux_active_booking` prevents duplicate active bookings for one customer and workout. The partial unique index `ux_booking_credit_event` prevents duplicate `booking` or `cancellation` ledger entries for the same booking.

Balance reconciliation query:

```sql
SELECT
    upc.id,
    upc.remaining_credits,
    COALESCE(SUM(ct.amount), 0) AS transaction_balance
FROM user_punch_cards upc
LEFT JOIN credit_transactions ct
    ON ct.user_punch_card_id = upc.id
GROUP BY upc.id, upc.remaining_credits
HAVING upc.remaining_credits <> COALESCE(SUM(ct.amount), 0);
```

Expected result: zero rows for consistent cards.

## Postman and integration-test checklist

- Admin can list all bookings and retrieve a booking by ID; customers cannot.
- A customer can list only their own bookings; another customer's data must not be returned.
- A customer with a valid card can create a booking; the response includes a string `bookingId`.
- Invalid IDs, nonexistent resources, revoked/expired/empty cards, invalid workout status, duplicate bookings, weekly limits and full capacity are rejected correctly.
- Booking decrements credit once and records one negative ledger entry.
- Eligible cancellation changes booking status, restores one credit and adds one positive ledger entry.
- Repeating cancellation does not restore another credit.
- Late cancellation fails without changing booking or credits.
- Two customers racing for the final workout place cannot both succeed.
- The same customer's simultaneous bookings against their last credit cannot both succeed.
- Customer cancellation versus administrator workout cancellation is serialized and does not double-refund.
- Workout updates versus booking creation respect capacity and scheduling invariants.

Tests requiring existing bookings and concurrency should be run against a controlled development database. A `204` response has an empty body.

## Open product decisions / implementation notes

The following rules are **not finalized** and should be reviewed with the product owner before production:

- Whether punch card validity end dates are inclusive.
- Whether weekly limits apply per card or across all cards; treatment of moved workouts and week boundaries.
- Which card should be selected automatically when customers own multiple valid cards (current API requires explicit `punchCardId`).
- How moving a workout affects existing bookings, card validity, and weekly limits.
- Refund/compensation when an administrator cancels a workout and the original punch card is expired or revoked; administrator cancellation credit refunds are provisional.
- What happens to existing bookings when a customer account is deactivated.
- Whether administrators need a dedicated booking cancellation endpoint.
- Rules for revoking an assigned punch card and handling its outstanding bookings/credits.

**Implementation status:** This document reflects the endpoint implementations designed during development. Full integration and concurrency tests, especially for interactions with administrative workout cancellation, remain outstanding. Do not treat all the product rules above as approved.

## Source references

- [Booking routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/bookings.js)
- [Workout routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/workouts.js)
- [Punch card routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/punchCards.js)
- [ACL configuration](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/config/acl.json)
