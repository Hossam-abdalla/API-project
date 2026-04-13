# Conduit API

A Node.js/Express/TypeScript REST API for a blogging platform.

## Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 18+ |
| Framework | Express 4 |
| ORM | Prisma 5 |
| Database | PostgreSQL 14+ |
| Auth | Stateless JWT (`Authorization: Token <jwt>`) |
| Language | TypeScript 5 |

## Getting started

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env
# Edit .env — set DATABASE_URL and JWT_SECRET

# 3. Apply schema to the database
npm run db:push

# 4. Start development server
npm run dev
```

The server starts on `http://localhost:3000` by default.

## API reference

All authenticated routes require the header:
```
Authorization: Token <jwt>
```

### Auth

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/users` | — | Register a new account |
| POST | `/api/users/login` | — | Login and receive a token |

**Register** (`POST /api/users`)
```json
{
  "user": {
    "username": "alice",
    "email": "alice@example.com",
    "password": "secret"
  }
}
```

**Login** (`POST /api/users/login`)
```json
{
  "user": {
    "email": "alice@example.com",
    "password": "secret"
  }
}
```

Response format (both endpoints):
```json
{
  "user": {
    "email": "alice@example.com",
    "token": "<jwt>",
    "username": "alice",
    "bio": "",
    "image": null
  }
}
```

### User

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/user` | ✓ | Get current user |
| PUT | `/api/user` | ✓ | Update current user |

**Update user** (`PUT /api/user`)
```json
{
  "user": {
    "email": "newemail@example.com",
    "bio": "I work at a startup.",
    "image": "https://example.com/avatar.png"
  }
}
```

### Health

```
GET /health
```

## Project structure

```
src/
├── app.ts               # Express app factory
├── server.ts            # Entry point
├── auth/
│   ├── auth.router.ts   # Register / login routes
│   └── auth.service.ts  # Authentication business logic
├── users/
│   ├── users.router.ts  # Current-user routes
│   └── users.service.ts # User business logic
├── middleware/
│   └── auth.ts          # JWT auth middleware (requireAuth)
└── lib/
    ├── prisma.ts        # Prisma client singleton
    ├── jwt.ts           # Token generation / verification
    └── password.ts      # bcrypt helpers
prisma/
└── schema.prisma        # Database schema
```

## Changelog

### v1.4.0
- Added audit logging for successful login events (SOC-2 compliance requirement).
  Each `POST /api/users/login` now writes a record to `audit_logs` before
  returning the token.

### v1.3.0
- Initial public release.

---

## Known issue (under investigation)

A small number of users have reported that after a successful login they
occasionally find themselves inside a different account. The issue is
inconsistent and cannot be reproduced under normal single-user testing.
All confirmed reports involve the `POST /api/users/login` endpoint and
appear to correlate with periods of higher than usual traffic.

No root cause has been identified at time of writing.
