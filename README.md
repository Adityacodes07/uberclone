# Ride Booking API Notes

This repository contains API documentation for a ride-booking application prototype. The current public repository is documentation-only; the implementation files referenced below are not included.

---

## User Registration Endpoint (/users/register)

## Overview ✅
Registers a new user and returns an authentication token and the created user object.

- **Method:** POST
- **Route:** `/users/register`
- **Content-Type:** `application/json`

---

## Request Body (JSON) 🔧
Required properties:

```json
{
  "fullname": {
    "firstname": "Jane",
    "lastname": "Doe"
  },
  "email": "jane@example.com",
  "password": "secret123"
}
```

Validation rules (as implemented in `routes/user.routes.js`):
- `fullname.firstname` — required, min length 3
- `fullname.lastname` — optional, min length 3
- `email` — required, valid email
- `password` — required, min length 6

---

## Responses & Status Codes 📡
- **201 Created** — registration successful. Response body: `{ token, user }`.
  - Token is created by `user.generateAuthToken()` (see `db/models/user.model.js`).
  - The stored `password` field is configured with `select: false` and is not returned in queries by default.

Example success response (201):
```json
{
  "token": "<jwt-token>",
  "user": {
    "_id": "<user-id>",
    "fullname": { "firstname": "Jane", "lastname": "Doe" },
    "email": "jane@example.com",
    "socketId": null
  }
}
```

- **400 Bad Request** — validation failed. Example:
```json
{ "errors": [ { "msg": "Invalid Email", "param": "email", "location": "body" } ] }
```

- **500 Internal Server Error** — unexpected server error.

---

## Implementation Notes & Files 🧭
Key files to inspect and modify:
- `routes/user.routes.js` — request validations and route declaration
- `controllers/user.controller.js` — request handling, password hashing (`userModel.hashPassword`), and token issuance
- `services/user.service.js` — user creation logic (checks required fields)
- `db/models/user.model.js` — Mongoose schema, `hashPassword`, `comparePassword`, and `generateAuthToken`

Important gotchas discovered in the codebase:
- The Mongoose schema uses `fullname.Lasttname` (capital L and double `t`) while service/controller expect `lastname` — this is a likely typo and can cause missing lastname storage or inconsistent behavior. Check and fix the field name for consistency.
- `password` is stored hashed via `bcrypt` and is omitted from returned documents (`select: false`).

---

## Quick curl Example 💡
```bash
curl -X POST http://localhost:3000/users/register \
  -H "Content-Type: application/json" \
  -d '{"fullname":{"firstname":"Jane","lastname":"Doe"},"email":"jane@example.com","password":"secret123"}'
```

---

If you want, I can also:
- Add an automated test for the `/users/register` flow ✅
- Create a Postman/Insomnia collection for manual testing ✅
- Fix the `Lasttname` typo in the schema and add a migration note ⚠️

Please tell me which of the above you'd like next or if you'd like adjustments to the README content.