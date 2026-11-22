# Users

## Overview

Base path: `/api/users`. Customer administration is restricted to admins. Authenticated admins and customers can change their own passwords. Password hashes are not included in successful API responses.

## Authentication and authorization

All routes require a valid, active authenticated session. Customer administration requires `admin`; changing one's own password allows both `admin` and `customer`.

## Endpoint index

| Method | Path | Access | Success |
|---|---|---|---|
| POST | `/api/users` | Admin | `201 Created` |
| GET | `/api/users` | Admin | `200 OK` |
| GET | `/api/users/:id` | Admin | `200 OK` |
| PATCH | `/api/users/me/password` | Admin, Customer | `204 No Content` |
| PATCH | `/api/users/:id/password` | Admin | `204 No Content` |
| PATCH | `/api/users/:id/deactivate` | Admin | `204 No Content` |
| PATCH | `/api/users/:id/activate` | Admin | `204 No Content` |

## API conventions

- Request bodies use camelCase; list/detail read responses use snake_case.
- Path ID validation currently uses positive JavaScript safe integers; PostgreSQL stores IDs as `BIGINT`.
- The list/detail examples below use JSON strings for `BIGINT` IDs, which is the default `pg` behavior. **Verify actual response ID serialization against the running server before treating these examples as definitive.**
- Successful `204` responses contain no body; handled errors return a `message` property.

## Endpoints

## POST /api/users — Create customer

**Access:** Admin.

### Request body

```json
{
  "username": "anna",
  "password": "ExamplePassword123!"
}
```

Both fields must be strings. The trimmed username must be at least 3 characters and the password at least 10 characters. The password is hashed before insertion. The role and other omitted fields rely on database defaults.

### 201 Created

```json
{
  "message": "User created successfully."
}
```

| Status | Condition |
|---|---|
| 400 | Invalid username or password. |
| 401 | Authentication required |
| 403 | Admin role required |
| 500 | Server error (including duplicate usernames in the current handler) |

The handler currently trims the username before type validation and assumes a body exists; malformed input can result in 500. A dedicated 409 response for duplicate usernames is not implemented.

## GET /api/users — List customers

**Access:** Admin. No request body.

Returns active and inactive customers, sorted by username ascending. Admin accounts are excluded. An empty list is returned as `[]`.

### 200 OK

```json
[
  {
    "id": "5",
    "username": "anna",
    "role": "customer",
    "is_active": true,
    "must_change_password": false,
    "created_at": "2026-11-21T10:00:00.000Z"
  }
]
```

Errors: `401` (not authenticated), `403` (not admin), `500` (unexpected error).

## GET /api/users/:id — Retrieve customer

**Access:** Admin. No request body.

Path parameter `id`: positive decimal integer, within JavaScript's safe integer range. The database column's range also applies.

### Example request

```http
GET /api/users/5
```

### 200 OK

```json
{
  "id": "5",
  "username": "anna",
  "role": "customer",
  "is_active": true,
  "must_change_password": false,
  "created_at": "2026-11-21T10:00:00.000Z"
}
```

| Status | Condition |
|---|---|
| 400 | Invalid user ID. |
| 401 | Authentication required |
| 403 | Admin role required |
| 404 | Customer not found. (includes admin IDs) |
| 500 | Unexpected error |

## PATCH /api/users/me/password — Change own password

**Access:** Admin, Customer.

### Request body

```json
{
  "currentPassword": "ExamplePassword123!",
  "newPassword": "NewExamplePassword456!"
}
```

Both fields must be strings. The current password must be nonempty and at most 128 UTF-8 bytes. The new password must be at least 10 JavaScript string units and at most 128 UTF-8 bytes. The passwords must differ. The current password is verified against the database. The new password is hashed, and `must_change_password` is set to `false`. The update checks that the previous hash has not changed concurrently.

### 204 No Content

No response body. Existing sessions are not revoked by this endpoint in the current implementation.

| Status | Condition |
|---|---|
| 400 | Invalid password data or new password equals current password |
| 401 | Missing authentication or account no longer active |
| 403 | Current password is incorrect, or access denied |
| 409 | Account has changed. Please try again. |
| 500 | Unexpected error |

## PATCH /api/users/:id/password — Reset customer password

**Access:** Admin.

Path parameter `id`: positive decimal integer within JavaScript's safe integer range. The admin cannot reset their own password or another administrator's password through this endpoint.

### Request body

```json
{
  "newPassword": "TemporaryPassword123!"
}
```

The new password must be a string with at least 10 JavaScript string units and at most 128 UTF-8 bytes. No current password is required. The server hashes the new password and sets `must_change_password` to `true`. Existing stored sessions for the customer are deleted in the same database transaction as the password update.

### 204 No Content

No response body.

| Status | Condition |
|---|---|
| 400 | Invalid user ID or password |
| 401 | Authentication required |
| 403 | Admin role required, or admin attempts to reset own password |
| 404 | Customer not found. (includes other admin IDs) |
| 500 | Unexpected error |

## PATCH /api/users/:id/deactivate — Deactivate customer

**Access:** Admin. No request body.

Path parameter `id`: positive decimal integer within JavaScript's safe integer range. The database column's range also applies.

### Example request

```http
PATCH /api/users/5/deactivate
```

Sets `is_active` to `false` for the specified customer and deletes their stored sessions in the same database transaction. Only customer accounts can be modified. The account, password, punch cards and booking history are retained. Inactive customers cannot log in or access protected endpoints. Repeated deactivation requests are idempotent.

Existing future bookings are not modified by the current implementation. Manual cancellation by the administrator is the proposed policy, pending product owner approval. No credits are automatically refunded by this endpoint.

### 204 No Content

No response body. Also returned when the customer is already inactive.

| Status | Condition |
|---|---|
| 400 | Invalid user ID. |
| 401 | Authentication required |
| 403 | Admin role required |
| 404 | Customer not found. (includes admin IDs) |
| 500 | Unexpected error |

## PATCH /api/users/:id/activate — Reactivate customer

**Access:** Admin. No request body.

Path parameter `id`: positive decimal integer within JavaScript's safe integer range. The database column's range also applies.

### Example request

```http
PATCH /api/users/5/activate
```

Sets `is_active` to `true` for the specified customer. Only customer accounts can be modified. The existing password, password-change flag, punch cards and bookings remain unchanged. The customer can log in again with valid credentials. Deleted sessions are not restored. Repeated activation requests are idempotent.

### 204 No Content

No response body. Also returned when the customer is already active.

| Status | Condition |
|---|---|
| 400 | Invalid user ID. |
| 401 | Authentication required |
| 403 | Admin role required |
| 404 | Customer not found. (includes admin IDs) |
| 500 | Unexpected error |

## Database and data model

User administration writes to the `users` table. Customer list and detail operations exclude administrators and do not return password hashes. Session invalidation for administrative password resets and customer deactivation uses the PostgreSQL-backed session store.

## Security and implementation notes

- Keep the specific `/me/password` route and ACL rule ahead of `/:id/password`.
- Session deletion on admin reset and customer deactivation does not fully address concurrent login/session recreation; session versioning is deferred. Old sessions recreated by a race may become valid again after reactivation.
- Enforcing mandatory password changes, rate limiting and CSRF protection are remaining security tasks to verify before production.
- Authentication responses use `mustChangePassword`, whereas customer list/detail responses use `must_change_password` and `is_active`.
- Example IDs and timestamps are illustrative; ID serialization depends on the database column type.


## Testing checklist

- Verify admin-only customer create, list, detail, password reset, deactivation, and reactivation.
- Verify customer list/detail exclude administrator accounts and include inactive customers.
- Test own password change for admin and customer; verify incorrect current password, invalid input, and concurrent changes.
- Confirm reset/deactivation invalidate stored sessions; test reactivation does not restore deleted sessions.
- Test missing/invalid IDs, empty request bodies, duplicates, and all role restrictions.
- Verify the JSON type of `id` in live responses against this Wiki example.

## Pending decisions and verification

Handling future bookings on customer deactivation is awaiting product-owner approval. Mandatory password-change enforcement, concurrent session recreation protections, CSRF, and rate limiting are not documented as completed.

## Source references

- [User routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/users.js)
- [Authentication routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/auth.js)
- [ACL configuration](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/config/acl.json)
