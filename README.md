# Go Movies — React + Go Learning Project

This repository contains a personal full-stack learning project for a movie catalog app split into two modules. It is not production software.

## Learning Goals

- Build a Go API consumed by a React single-page app.
- Practice REST, GraphQL, JWT auth, refresh-token cookies, and protected admin routes.
- Use PostgreSQL through a repository abstraction.
- Learn how frontend state and backend token lifecycle fit together.
- Document a full-stack learning project clearly enough to revisit later.

## Tech Stack

- Go / Golang `1.20`
- Chi router
- PostgreSQL and Docker Compose
- JWT access/refresh tokens
- GraphQL via `github.com/graphql-go/graphql`
- React `18`, React Router `6`, Create React App
- SweetAlert2 and Bootstrap

## Application Domain

The app models a movie catalog with public browsing and admin management:

- `go-movies-back-end`: Go REST + GraphQL API with PostgreSQL and JWT auth.
- `go-movies-front-end`: React SPA that consumes the API.

## Architecture Overview

- Frontend (React, port `3000`) renders public and admin pages.
- Backend (Go/Chi, port `8080`) exposes REST and GraphQL endpoints.
- PostgreSQL (Docker Compose, port `5432`) stores movies, genres, users, and movie-genre relations.
- TMDB API is used by backend on movie creation to fetch poster path.

## Repository Structure

```text
.
├── go-movies-back-end/
│   ├── cmd/api/                 # HTTP server, handlers, middleware, auth
│   ├── internal/models/         # Domain models
│   ├── internal/repository/     # Repository interface + PostgreSQL implementation
│   ├── internal/graph/          # GraphQL schema + query execution
│   ├── sql/create_tables.sql    # Schema + seed data
│   └── docker-compose.yml       # PostgreSQL service
└── go-movies-front-end/
    ├── src/components/          # Pages/forms
    ├── src/App.js               # Main layout + auth token lifecycle
    ├── src/index.js             # Router setup
    └── .env(.local)             # Backend base URL
```

## Main Request Flows

### 1) Public movie browsing (REST)

1. User opens `/movies`, `/movies/:id`, `/genres`, or `/genres/:id` in frontend.
2. React issues `GET` calls to backend (`/movies`, `/movies/{id}`, `/genres`, `/movies/genres/{id}`).
3. Backend handlers call repository methods.
4. Repository queries PostgreSQL and returns JSON.

### 2) Authentication and session refresh

1. User logs in from `/login` with email/password.
2. Frontend posts to `/authenticate`.
3. Backend verifies user credentials (bcrypt), issues access token + refresh token.
4. Refresh token is set in cookie; access token is returned in response body.
5. Frontend stores access token in state and periodically calls `/refresh` to renew token.
6. Admin requests include `Authorization: Bearer <jwt>`.

### 3) Admin movie management

1. Authenticated user opens admin pages.
2. Frontend calls protected endpoints under `/admin/movies`.
3. Middleware verifies JWT.
4. Backend performs create/update/delete and genre mapping.
5. On insert, backend optionally fetches poster path from TMDB.

### 4) GraphQL search flow

1. Frontend posts raw GraphQL query body to `/graph`.
2. Backend loads movies and executes schema with `list`, `search`, and `get` queries.
3. JSON GraphQL response is returned and rendered in table view.

## Important Packages and Libraries

### Backend

- `github.com/go-chi/chi/v5`: Router and middleware pipeline
- `github.com/golang-jwt/jwt/v4`: JWT creation and validation
- `github.com/jackc/pgx/v4` (+ stdlib): PostgreSQL driver
- `github.com/graphql-go/graphql`: GraphQL schema/resolver execution
- `golang.org/x/crypto/bcrypt`: Password hash verification

### Frontend

- `react` + `react-dom`: SPA UI layer
- `react-router-dom@6`: Routing and nested routes
- `sweetalert2`: Confirmation/error dialogs in admin UI
- `react-scripts` (Create React App): Build/dev/test tooling
- Bootstrap CSS via CDN in `public/index.html`

### Tools and Runtime

- Go `1.20`
- Node.js + npm
- Docker / Docker Compose (for PostgreSQL)
- PostgreSQL `14.5`

## Quick Start

### 1) Start database

```bash
cd go-movies-back-end
docker compose up -d
```

### 2) Start backend

```bash
cd go-movies-back-end
go run ./cmd/api
```

### 3) Start frontend

```bash
cd go-movies-front-end
npm install
npm start
```

The frontend expects `REACT_APP_BACKEND` (for local: `http://localhost:8080` in `.env.local`).

## Tests

- Backend: run `go test ./...` from `go-movies-back-end`.
- Frontend: run `npm test` from `go-movies-front-end`.
- Some behavior depends on local PostgreSQL and browser/React tooling.

## Configuration / Secrets

- Backend flags include DSN, JWT secret, cookie domain, and TMDB API key.
- Default backend values are local/demo placeholders only.
- Frontend `.env` files contain public `REACT_APP_*` build-time configuration, not private secrets.
- Keep local overrides in `.env.local`; publish safe examples only.

## Notes For Future Study

- Move backend demo secrets/API keys to environment variables or config files.
- Add more backend handler/repository tests.
- Compare REST and GraphQL ergonomics for the same movie data.
- Review cookie security settings for non-local deployment.
- Consider replacing Create React App if revisiting this project with newer tooling.

## Git / Remote Publishing

- Intended GitHub repository: `spleen1334/go-movies-fullstack`.
- Publish as a full-stack learning repo with frontend and backend modules.

## Suggested GitHub Topics

- go
- golang
- react
- full-stack
- learning-project
- rest-api
- graphql
- jwt
- postgresql
- docker-compose
- chi-router
- movie-catalog

## Status

- Personal learning project.
- Full-stack Go + React app.
- Not production-ready.

## Module Documentation

- Backend details: [`go-movies-back-end/README.md`](./go-movies-back-end/README.md)
- Frontend details: [`go-movies-front-end/README.md`](./go-movies-front-end/README.md)
