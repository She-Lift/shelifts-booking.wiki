# Authentication

## Overview

Base path: `/api/auth`. Authentication uses a server-side session and a session cookie, not a JWT.

## Authentication and authorization

Login is public. Session verification and logout require an authenticated, active `admin` or `customer` account. The ACL enforces role access.

## Endpoint index

| Method | Path | Access | Success |
|---|---|---|---|
| POST | `/api/auth` | Public | `200 OK` |
| GET | `/api/auth` | Admin, Customer | `200 OK` |
| DELETE | `/api/auth` | Admin, Customer | `204 No Content` |

## API conventions

- Send JSON with `Content-Type: application/json` for login.
- Login and session lookup use camelCase `mustChangePassword`.
- The examples below use `BIGINT` IDs as JSON strings, consistent with the default `pg` parser. **Verify actual authentication response serialization against the running route**, which was not independently checked in this Wiki refactor.
- Route errors have a `message` property when handled explicitly; a `204` response has no body.

## Endpoints

## POST /api/auth — Log in

**Access:** Public.

### Request body

```json
{
  "username": "anna",
  "password": "ExamplePassword123!"
}
```

Both fields must be strings. The trimmed username must be at least 3 characters and the password at least 10 characters. The account must exist and be active, and the password must match the stored hash. Successful login regenerates the session ID and stores the user ID in the session.

### 200 OK

```json
{
  "message": "Successfully logged in.",
  "user": {
    "id": "5",
    "username": "anna",
    "role": "customer",
    "mustChangePassword": false
  }
}
```

A session cookie is returned. `role` is `admin` or `customer`.

| Status | Message / condition |
|---|---|
| 400 | Invalid request data. |
| 401 | Invalid username or password. (includes inactive accounts) |
| 500 | Unexpected error |

## GET /api/auth — Verify session

**Access:** Admin, Customer. No request body. Returns the authenticated user from `request.user`. Use on application startup to restore the signed-in user's state.

### 200 OK

```json
{
  "user": {
    "id": "5",
    "username": "anna",
    "role": "customer",
    "mustChangePassword": false
  }
}
```

| Status | Condition |
|---|---|
| 401 | Missing or invalid authentication |
| 403 | Role not allowed by ACL |
| 500 | Unexpected error |

## DELETE /api/auth — Log out

**Access:** Admin, Customer. No request body.

Destroys the current session in the session store and clears the `connect.sid` cookie. It does not log out other devices.

### 204 No Content

No response body.

| Status | Condition |
|---|---|
| 401 | Missing or invalid authentication |
| 403 | Role not allowed by ACL |
| 500 | Unexpected error, including session destruction failure |

## Database and data model

User records reside in `users`. The server stores the authenticated user ID in the session; the session record is maintained through Express session and PostgreSQL.

## Security and implementation notes

Inactive accounts are rejected during login and protected requests. Customer deactivation deletes stored sessions; reactivation permits new login with valid credentials but does not restore deleted sessions. Session versioning remains deferred to address concurrent session recreation. See [Users](Users).


The login handler currently calls `username.trim()` before checking its type and assumes a request body exists. Some malformed requests may therefore return a server error rather than 400. Input validation hardening is pending. The `mustChangePassword` flag is returned to the client; the flag alone does not enforce a password-change-only access policy.


## Testing checklist

- Log in as an active customer and an administrator; confirm session persistence and the response shape.
- Reject incorrect passwords and inactive accounts without disclosing account existence.
- Verify `GET /api/auth` restores the correct user and responds with `401` without a valid session.
- Verify logout clears the session and subsequent protected requests fail.
- Verify the JSON type of `user.id` against the deployed backend before treating the example as a strict contract.
- Test malformed/absent login bodies; harden validation where they currently produce unexpected errors.

## Pending decisions and verification

Session-versioning, password-change-only enforcement, rate limiting, and CSRF protection remain hardening items. Verify session ID serialization and the deployed route implementation separately; this page does not imply those controls are complete.

## Source references

- [Authentication routes](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/routes/auth.js)
- [ACL configuration](https://github.com/She-Lift/shelifts-booking/blob/dev/server/src/config/acl.json)
- [Users](Users)
