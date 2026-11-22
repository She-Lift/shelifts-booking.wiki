# Workouts

## Overview

Workout Management provides standalone training sessions for the SHE LIFTS Booking MVP. Administrators create, update and cancel workouts. Authenticated customers can browse workouts without owning a valid punch card.

The API uses `/api/workouts`, while the underlying database table remains `workout_sessions`. Each workout has its own identity, capacity, times and status. Future workout templates will generate independent workouts; changing a template will not change existing workouts. Template management is outside the current scope.

## Authentication and authorization

All endpoints require an authenticated, active account and a valid session cookie (`connect.sid`). The server-side ACL enforces the allowed roles. Customers may read workouts but cannot create, update or cancel them.

See [Authentication](Authentication) and [API Overview](API-Overview).

## Endpoint index

| Method | Path | Access | Success |
|---|---|---|---|
| POST | `/api/workouts` | Admin | 201 Created |
| GET | `/api/workouts` | Admin, Customer | 200 OK |
| GET | `/api/workouts/:id` | Admin, Customer | 200 OK |
| PATCH | `/api/workouts/:id` | Admin | 204 No Content |
| PATCH | `/api/workouts/:id/cancel` | Admin | 204 No Content |

## API conventions

- JSON request bodies use `Content-Type: application/json`.
- Request properties use camelCase; workout read responses use snake_case.
- PostgreSQL `BIGINT` identifiers are serialized as strings. Path IDs must be positive decimal integers within the signed BIGINT range (1–9223372036854775807), without leading zeros.
- Timestamps must include seconds and an explicit UTC offset or `Z`, with optional fractional seconds of one to three digits. Read responses use UTC ISO timestamps. The frontend should display times in `Europe/Stockholm`.
- Errors from the route handlers contain a `message` property. Successful `204` responses have no body.
- Protected endpoints return `401` for missing or invalid authentication and `403` for insufficient permissions.

## POST /api/workouts

Create a standalone workout. Admin only.

### Request body

| Property | Type | Required | Validation |
|---|---|---|---|
| `title` | string | Yes | Trimmed, 1–150 characters |
| `description` | string or null | No | Trimmed when supplied; defaults to null |
| `startsAt` | string | Yes | Timestamp with explicit offset; future instant |
| `endsAt` | string | Yes | Timestamp with explicit offset; after start |
| `capacity` | integer | Yes | 1–2147483647 |

```json
{
  "title": "Full Body Strength",
  "description": "A full body strength workout.",
  "startsAt": "2026-12-01T18:00:00+01:00",
  "endsAt": "2026-12-01T19:00:00+01:00",
  "capacity": 12
}
```

Use future dates when testing. The server supplies the generated ID, `scheduled` status and creation/update timestamps. `schedule_id` is null. No explicit transaction is necessary for the single INSERT.

### 201 Created

```json
{
  "message": "Workout created successfully.",
  "workoutId": "1"
}
```

| Status | Condition |
|---|---|
| 400 | Invalid title, description, capacity, timestamps or time ordering; start is not in the future |
| 401 | Authentication required |
| 403 | Admin role required |
| 500 | Unexpected server error |

Overlapping and identical workouts are currently allowed. No business-specific maximum duration or capacity is imposed beyond the database and input constraints.

## GET /api/workouts

Retrieve all workouts, including past, cancelled and explicitly completed workouts. No request body is required. Both roles are allowed, regardless of punch card ownership. Results are sorted by `starts_at ASC, id ASC`. No pagination or filtering is implemented in this endpoint.

### 200 OK

```json
[
  {
    "id": "1",
    "schedule_id": null,
    "title": "Full Body Strength",
    "description": "A full body strength workout.",
    "starts_at": "2026-12-01T17:00:00.000Z",
    "ends_at": "2026-12-01T18:00:00.000Z",
    "capacity": 12,
    "status": "scheduled",
    "created_at": "2026-11-22T00:00:00.000Z",
    "updated_at": "2026-11-22T00:00:00.000Z",
    "booked_slots": 0,
    "available_slots": 12
  }
]
```

An empty result is `200 OK` with `[]`. Other possible statuses: `401`, `403`, `500`.

## GET /api/workouts/:id

Retrieve one workout by ID. Both roles are allowed. No request body is required. The response is a single object with the same properties as an item in the list response, not an array. Cancelled and past workouts remain accessible.

### Errors

| Status | Message or condition |
|---|---|
| 400 | `Invalid workout ID.` |
| 404 | `Workout not found.` |
| 401 / 403 | Authentication or authorization failure |
| 500 | Unexpected server error |

## PATCH /api/workouts/:id

Update a scheduled workout that has not started. Admin only. The request accepts the same editable properties as POST, but all are optional individually. At least one recognized property must be supplied. Omitted fields retain their existing values. `description: null` clears the description.

```json
{
  "title": "Advanced Strength Training",
  "capacity": 15
}
```

### Business rules

- Validate the resulting start and end times, combining supplied fields with stored values.
- Start must remain in the future; end must be after start.
- Capacity cannot be reduced below the number of `booked` or `completed` bookings.
- Existing bookings remain linked to the same workout ID when its dates change. No automatic refunds or cancellations occur on update.
- `updated_at` is set by the UPDATE statement; status and schedule reference are not editable through this endpoint.

The operation locks the underlying workout row using `SELECT ... FOR UPDATE`, checks the current state and capacity, then updates the requested fields within a transaction. Rollback prevents partial changes.

### Responses

| Status | Message or condition |
|---|---|
| 204 | Updated successfully; empty body |
| 400 | Invalid ID, input, resulting times or no valid fields to update |
| 404 | `Workout not found.` |
| 409 | `Only scheduled workouts can be updated.` |
| 409 | `Workouts that have started cannot be updated.` |
| 409 | `Capacity cannot be lower than existing bookings.` |
| 401 / 403 | Authentication or authorization failure |
| 500 | Unexpected server error |

## PATCH /api/workouts/:id/cancel

Cancel a scheduled workout before its start time. Admin only. No request body is required.

### Business rules

- Set workout status to `cancelled` and update `updated_at`.
- Change remaining `booked` bookings to `cancelled_by_admin` and set `cancelled_at`.
- Refund one credit to the original punch card for each affected booking, including expired or revoked cards. This does not extend the card's validity or reactivate it.
- Create a `credit_transactions` entry with `amount = 1`, `reason = 'cancellation'`, the original booking and card IDs, and the administrator ID in `performed_by`.
- Already cancelled bookings are not modified. The customer's six-hour cancellation restriction does not apply to this administrative operation.
- Preserve workout and booking records for history.

The refund policy is provisional pending product-owner confirmation. Compensation when the original card is no longer usable also remains open.

### Transaction and concurrency

1. Begin a transaction and lock the workout row with `FOR UPDATE`.
2. Return success without further changes if already cancelled; otherwise validate status and start time.
3. Lock affected booked rows, ordered by punch card ID and booking ID.
4. Update the workout and each affected booking, refund the corresponding credit and insert its ledger entry.
5. Commit only if every operation succeeds; otherwise roll back.

Refunds are guarded against exceeding `total_credits`. The partial unique index `ux_booking_credit_event` provides additional protection against duplicate cancellation entries. Repeated cancellation requests do not refund credits twice.

### Responses

| Status | Message or condition |
|---|---|
| 204 | Cancelled successfully or already cancelled; empty body |
| 400 | `Invalid workout ID.` |
| 404 | `Workout not found.` |
| 409 | `Only scheduled workouts can be cancelled.` |
| 409 | `Workouts that have started cannot be cancelled.` |
| 401 / 403 | Authentication or authorization failure |
| 500 | Unexpected error, including failed credit refund; transaction rolled back |

## Workout lifecycle

The `status` column supports `scheduled`, `cancelled` and `completed`. The MVP does not provide a manual completion endpoint. An ended workout may therefore retain `scheduled` in the database. The application can derive its display state from status and timestamps:

| Display state | Condition (in precedence order) |
|---|---|
| Cancelled | Stored status is `cancelled` |
| Completed | Stored status is `completed` or a scheduled workout has reached its end time |
| Ongoing | Scheduled workout has started but not ended |
| Upcoming | Scheduled workout has not started |

No derived `effective_status` field is assumed to exist in the current API. Completion does not imply verified attendance. Attendance and no-show management are outside the MVP scope.

## Database and data model

The read endpoints share `vw_workouts`:

```sql
CREATE OR REPLACE VIEW vw_workouts AS
SELECT
    ws.id,
    ws.schedule_id,
    ws.title,
    ws.description,
    ws.starts_at,
    ws.ends_at,
    ws.capacity,
    ws.status,
    ws.created_at,
    ws.updated_at,
    COUNT(b.id)::integer AS booked_slots,
    (ws.capacity - COUNT(b.id))::integer AS available_slots
FROM workout_sessions ws
LEFT JOIN bookings b
    ON ws.id = b.workout_session_id
    AND b.status IN ('booked', 'completed')
GROUP BY ws.id;
```

The left join includes workouts without bookings. Cancelled bookings are excluded from the count. Ordinary views reflect underlying table changes without maintaining a separate copy. Apply view definitions to existing databases as well as initialization scripts.

`available_slots` is remaining numerical capacity, not a guarantee that a workout can be booked. A cancelled or ended workout may have available slots. The future booking endpoint must validate status, timing, availability and punch card eligibility inside its transaction.

Write operations use the underlying tables. Booking creation and cancellation must follow the common workout-first locking protocol; when applicable, lock booking rows before punch card rows and process multiple cards in ascending ID order. This is required for the capacity and refund guarantees to hold under concurrency.

## Testing checklist

Use Postman with the correct session cookie. Save `workoutId` from successful creation for subsequent requests.

| Area | Tests |
|---|---|
| Create | Valid request, optional description, invalid title/capacity/time, past start, invalid role |
| List | Both roles, customer without card, empty result, sorting, response shape |
| Details | Correct ID, invalid ID, missing workout, both roles |
| Update | Partial fields, clear description, invalid times, ended/cancelled state, insufficient capacity |
| Cancel | Future workout, repeated request, missing/invalid ID, started workout, cancelled status verified by GET |
| Authorization | Missing session returns 401; customer write attempts return 403 |
| Integration (pending) | Booking counts, capacity races, refunds to original cards, duplicate refund prevention, rollback on refund failure, unchanged cancelled bookings |

Verify that `booked_slots` and `available_slots` match database bookings. Run concurrent booking and workout operations, as well as normal sequential flows, before production. Confirm that each card's remaining credit balance matches the sum of its ledger events.

## Pending decisions and verification

- Final administrative refund policy and compensation for expired or revoked cards.
- Consequences of moving a booked workout for punch card validity, weekly limits and customer cancellation eligibility.
- Booking-management integration and concurrency testing remains to be completed.
- Workout templates for bulk generation, deferred until after booking management.
- Manual completion, attendance and recurring background generation are not part of the current MVP.

## Source references

- [Workout routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/workouts.js)
- [ACL](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/config/acl.json)
- [Punch Cards](Punch-Cards)
