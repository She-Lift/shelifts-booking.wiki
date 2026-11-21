# Users

Base path: `/api/users`. Customer administration is restricted to admins. Authenticated admins and customers can change their own passwords. Password hashes are not included in successful API responses.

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
    "id": 5,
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
  "id": 5,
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

## Implementation notes

- Keep the specific `/me/password` route and ACL rule ahead of `/:id/password`.
- Session deletion on admin reset does not fully address concurrent login/session recreation; session versioning is deferred.
- Enforcing mandatory password changes, rate limiting and CSRF protection are remaining security tasks to verify before production.
- Authentication responses use `mustChangePassword`, whereas customer list/detail responses use `must_change_password` and `is_active`.
- Example IDs and timestamps are illustrative; ID serialization depends on the database column type.
