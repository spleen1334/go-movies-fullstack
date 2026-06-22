# Go Movies Backend

Backend API for the Go Movies app. It provides:

- REST endpoints for movies/genres/auth/admin operations
- GraphQL endpoint for movie listing/searching
- JWT authentication with refresh-token cookie
- PostgreSQL persistence through a repository abstraction

## Tech Stack

- Go `1.20`
- Chi router (`github.com/go-chi/chi/v5`)
- JWT (`github.com/golang-jwt/jwt/v4`)
- PostgreSQL driver (`github.com/jackc/pgx/v4`)
- GraphQL (`github.com/graphql-go/graphql`)
- Bcrypt (`golang.org/x/crypto/bcrypt`)

## Directory Layout

```text
go-movies-back-end/
├── cmd/api/
│   ├── main.go         # App config, dependency wiring, HTTP startup
│   ├── routes.go       # Routing map
│   ├── handlers.go     # REST + GraphQL handlers
│   ├── auth.go         # JWT/token/cookie logic
│   ├── middleware.go   # CORS and auth middleware
│   ├── db.go           # DB connection setup
│   └── utils.go        # JSON read/write/error helpers
├── internal/
│   ├── models/         # Movie/User/Genre models
│   ├── repository/     # DatabaseRepo interface
│   ├── repository/dbrepo/
│   │   └── postgres_dbrepo.go
│   └── graph/
│       └── graphql.go  # GraphQL schema + query execution
├── sql/create_tables.sql
└── docker-compose.yml
```

## Running Locally

### 1) Start PostgreSQL

```bash
docker compose up -d
```

This launches `postgres:14.5` and initializes schema/data from `sql/create_tables.sql`.

### 2) Run API

```bash
go run ./cmd/api
```

By default, server listens on `:8080`.

## Runtime Config (CLI flags)

Set on startup via `go run ./cmd/api --flag=value`:

- `-dsn`: PostgreSQL DSN
- `-jwt-secret`: access/refresh signing secret
- `-jwt-issuer`: JWT issuer claim
- `-jwt-audience`: JWT audience claim
- `-cookie-domain`: refresh cookie domain
- `-domain`: app domain metadata
- `-api-key`: TMDB API key for poster lookup during insert

Example:

```bash
go run ./cmd/api \
  -dsn="host=localhost port=5432 user=postgres password=postgres dbname=movies sslmode=disable timezone=utc connect_timeout=5" \
  -jwt-secret="pass1234" \
  -cookie-domain="localhost" \
  -api-key="<tmdb_api_key>"
```

## API Surface

### Public REST

- `GET /` health/info payload
- `GET /movies` all movies
- `GET /movies/{id}` one movie with genres
- `GET /genres` all genres
- `GET /movies/genres/{id}` movies for one genre
- `POST /authenticate` login, returns token pair + sets refresh cookie
- `GET /refresh` exchange refresh cookie for new token pair
- `GET /logout` expire refresh cookie

### GraphQL

- `POST /graph`

Supported query fields:

- `list`: all movies
- `search(titleContains: String)`: case-insensitive title search
- `get(id: Int)`: get by id

### Protected REST (`Authorization: Bearer <jwt>`)

- `GET /admin/movies`
- `GET /admin/movies/{id}` (movie + all genres for edit form)
- `PUT /admin/movies/0` create movie
- `PATCH /admin/movies/{id}` update movie
- `DELETE /admin/movies/{id}` delete movie

## Authentication Flow

1. `/authenticate` validates user (`users` table + bcrypt).
2. Backend returns:
- access token in JSON (`access_token`)
- refresh token in JSON (`refresh_token`)
- refresh cookie (`__Host-refresh-token`) in HTTP-only cookie
3. Protected routes use bearer access token.
4. `/refresh` reads cookie and issues new tokens.
5. `/logout` expires refresh cookie.

## Data Layer

Repository abstraction is defined in `internal/repository/repository.go` and implemented by PostgreSQL in `internal/repository/dbrepo/postgres_dbrepo.go`.

Key responsibilities:

- Movie listing and filtering by genre
- Movie detail and edit payload composition
- Genre listing
- Movie CRUD
- Movie-genre relationship updates
- User lookup by email/id

## Database Schema

`sql/create_tables.sql` defines and seeds:

- `movies`
- `genres`
- `movies_genres`
- `users`

Seed data includes initial genres, sample movies, and one admin user:

- Email: `admin@example.com`
- Password hash stored in DB (bcrypt)

## External Integrations

When creating a movie, backend calls TMDB search API to populate poster path (`movie.image`) based on title.

## CORS

CORS middleware currently allows:

- Origin: `http://localhost:3000`
- Credentials: enabled
- Methods: `GET,POST,PUT,PATCH,DELETE,OPTIONS`

## Notes

- A prebuilt binary `gomovies` exists in repo; use `go run ./cmd/api` or rebuild for your platform as needed.
- `Caddyfile` is included for HTTP/security header setup patterns.
