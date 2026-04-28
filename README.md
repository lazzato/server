# Lazzato Server

Backend API for the Lazzato restaurant management platform. Written in Go using the [Gin](https://github.com/gin-gonic/gin) web framework, [GORM](https://gorm.io) for ORM, and PostgreSQL as the data store. Authentication is handled via Google OAuth 2.0 with JWT-based session management delivered through HttpOnly cookies.

## Features

- Google OAuth 2.0 sign-in flow with redirect support
- JWT access tokens (short-lived) and refresh tokens (30 days) stored as HttpOnly, Secure, cross-subdomain cookies
- Refresh-token endpoint for silent re-authentication
- Logout endpoint that clears auth cookies
- Auth middleware that protects `/api/*` routes
- GORM auto-migration for `User` and `Restaurant` models
- CORS configured for `https://dashboard.thebkht.com`

## Project structure

```
.
├── config/
│   ├── middleware.go        # JWT auth middleware (reads access_token cookie)
│   └── oauth.go             # Google OAuth 2.0 client config
├── controllers/
│   └── userController.go    # Auth + user endpoints
├── initializers/
│   ├── connectToDatabase.go # GORM Postgres connection
│   └── loadEnvVariable.go   # godotenv loader
├── migrate/
│   └── migrate.go           # AutoMigrate entrypoint
├── models/
│   ├── Restaurant.go
│   └── User.go
├── utils/
│   └── jwt.go               # Access / refresh token generation
├── go.mod
├── go.sum
└── main.go
```

## Requirements

- Go 1.24+
- PostgreSQL 13+
- A Google Cloud OAuth 2.0 client (Client ID + Client Secret)

## Configuration

Create a `.env` file in the project root with the following variables:

```env
DB_URL=postgres://user:password@host:5432/dbname?sslmode=disable
JWT_SECRET=your-strong-random-secret
GOOGLE_CLIENT_ID=your-google-oauth-client-id
GOOGLE_CLIENT_SECRET=your-google-oauth-client-secret
GOOGLE_REDIRECT_URL=https://your-api-domain/auth/google/callback
PORT=8080
```

`PORT` is consumed by Gin's default `r.Run()` behavior.

## Getting started

```bash
# 1. Install dependencies
go mod download

# 2. Run database migrations
go run ./migrate

# 3. Start the API server
go run .
```

The server listens on `:8080` by default (or whatever `PORT` is set to).

## API endpoints

### Public

| Method | Path                    | Description                                               |
| ------ | ----------------------- | --------------------------------------------------------- |
| GET    | `/`                     | Health check (`{"message":"Hello, World!"}`)              |
| GET    | `/auth/google/login`    | Begin Google OAuth flow. Optional `?redirect=<url>` query |
| GET    | `/auth/google/callback` | OAuth callback. Sets cookies and redirects to frontend    |
| POST   | `/auth/refresh`         | Issue a new `access_token` from a valid `refresh_token`   |
| POST   | `/auth/logout`          | Clear `access_token` and `refresh_token` cookies          |

### Protected (`/api`, requires valid `access_token` cookie)

| Method | Path       | Description                                       |
| ------ | ---------- | ------------------------------------------------- |
| GET    | `/api/me`  | Returns the authenticated user's profile          |

## Authentication flow

1. The frontend redirects the user to `/auth/google/login` (optionally with `?redirect=<post-login-url>`).
2. Google authenticates the user and calls back to `/auth/google/callback`.
3. The server exchanges the code for Google tokens, fetches the user's profile, and upserts the `User` record (new users get the `owner` role).
4. Access (1 minute) and refresh (30 days) JWTs are issued and stored as HttpOnly cookies on the `.thebkht.com` domain.
5. Subsequent requests to `/api/*` are authenticated via the `access_token` cookie.
6. When the access token expires, the frontend calls `POST /auth/refresh` to obtain a new one.

## Data model

- **User** — Owners and employees. Linked to a restaurant via `RestaurantID` (nullable for owners). Includes salary/employment fields and a unique `GoogleID` for OAuth users.
- **Restaurant** — Owned by a `User`. Tracks trial period and contract status.

## Notes

- The hard-coded CORS origin and cookie domain (`.thebkht.com`) should be moved to environment variables before deploying to a different host.
- The access-token lifetime is intentionally short (1 minute in the current configuration); the frontend is expected to refresh on demand.
