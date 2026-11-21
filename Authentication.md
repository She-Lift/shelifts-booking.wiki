# Authentication

Base path: `/api/auth`. Authentication uses a server-side session and a session cookie, not a JWT.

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
    "id": 5,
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
    "id": 5,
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

## Implementation notes

Inactive accounts are rejected during login and protected requests. Customer deactivation deletes stored sessions; reactivation permits new login with valid credentials but does not restore deleted sessions. Session versioning remains deferred to address concurrent session recreation. See [Users](Users).


The login handler currently calls `username.trim()` before checking its type and assumes a request body exists. Some malformed requests may therefore return a server error rather than 400. Input validation hardening is pending. The `mustChangePassword` flag is returned to the client; the flag alone does not enforce a password-change-only access policy.
