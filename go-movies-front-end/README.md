# Go Movies Frontend

React single-page application for browsing and managing movies.

## Tech Stack

- React `18`
- React Router `6`
- Create React App (`react-scripts`)
- SweetAlert2
- Bootstrap 5 CSS (CDN in `public/index.html`)

## Directory Layout

```text
go-movies-front-end/
├── public/
│   └── index.html              # Bootstrap CDN + root HTML shell
├── src/
│   ├── App.js                  # Main layout, nav, token lifecycle
│   ├── index.js                # Route configuration
│   ├── components/
│   │   ├── Home.js
│   │   ├── Movies.js
│   │   ├── Movie.js
│   │   ├── Genres.js
│   │   ├── OneGenre.js
│   │   ├── Login.js
│   │   ├── ManageCatalogue.js
│   │   ├── EditMovie.js
│   │   ├── GraphQL.js
│   │   └── form/               # Reusable input components
│   └── images/
└── .env / .env.local           # Backend endpoint configuration
```

## Run Locally

```bash
npm install
npm start
```

App runs on `http://localhost:3000`.

## Environment Variables

- `REACT_APP_BACKEND` (required): backend base URL

Examples in repo:

- `.env.local`: `REACT_APP_BACKEND=http://localhost:8080`
- `.env`: `REACT_APP_BACKEND=https://api.learn-code.ca`

## Routing

Defined in `src/index.js` using nested routes under `App`:

- `/` home
- `/movies` list
- `/movies/:id` details
- `/genres` list
- `/genres/:id` movies by genre
- `/graphql` GraphQL search/list view
- `/login` login form
- `/admin/movie/0` add movie
- `/admin/movie/:id` edit movie
- `/manage-catalogue` admin table

## Request Flows

### Public browsing

- `Movies.js` -> `GET /movies`
- `Movie.js` -> `GET /movies/{id}`
- `Genres.js` -> `GET /genres`
- `OneGenre.js` -> `GET /movies/genres/{id}`

### Login + token lifecycle

- `Login.js` posts credentials to `POST /authenticate` with `credentials: include`
- Access token is stored in `App.js` state
- Refresh token is cookie-based; `App.js` requests `GET /refresh` to renew token
- Logout triggers `GET /logout` and clears local token state

### Admin movie management

- `ManageCatalogue.js` requests `GET /admin/movies` with bearer token
- `EditMovie.js`:
- Create flow: `PUT /admin/movies/0`
- Edit flow: `GET /admin/movies/{id}` then `PATCH /admin/movies/{id}`
- Delete flow: `DELETE /admin/movies/{id}` with SweetAlert2 confirmation

### GraphQL view

`GraphQL.js` posts query bodies to `POST /graph`:

- Initial list query (`list`)
- Search query (`search(titleContains: "...")`)

## Important Components

- `App.js`: shared shell, nav, alert container, auth state, refresh timer
- `Login.js`: authentication form and login error handling
- `EditMovie.js`: form validation, genre selection, CRUD calls
- `GraphQL.js`: raw GraphQL payload queries and table rendering
- `components/form/*`: reusable input/select/textarea/checkbox/alert controls

## Scripts

- `npm start` start dev server
- `npm test` run tests
- `npm run build` create production build
- `npm run eject` eject CRA config

## Backend Contract Assumptions

- Backend supports cookie-based refresh (`credentials: include`)
- Backend expects bearer JWT for `/admin/*` routes
- Movie payload fields include:
- `title`, `release_date`, `runtime`, `mpaa_rating`, `description`, `genres_array`
