# Cine-Nova

A movie and TV discovery app powered by TMDb, with personal watchlists,
favorites, recommendations, and community reviews.

**Live demo:** [cinenova-beta.vercel.app](https://cinenova-beta.vercel.app)

## Features

- Search movies, TV shows, and people by title, name, or keyword.
- Browse daily/weekly movie and TV trends, now-playing movies, and upcoming releases.
- View title details, trailers, cast, actor biographies, and filmographies.
- Filter by genre, year, and rating; sort by relevance, popularity, or rating.
- Sign up and sign in with email/password, Google, or phone through Firebase.
- Save movies and TV shows to your favorites and watchlist.
- Create, edit, and delete reviews and ratings; read TMDb reviews and load more in batches of 10.
- Browse catalog metadata in nine languages, including Hindi, and choose 20, 40, or 60 items per page.

Member data is stored per Firebase user. No TMDb account connection is required.

## How titles are selected

- **Trending movies and Trending TV shows** each show up to six titles in the order
  returned by TMDb's worldwide trending feed for that media type. Each list defaults
  to **This week**. Choose **Today** to see the daily ranking for that list.
  The language setting changes the catalog text when translations are available.
- **For you** uses up to ten titles from your favorites and watchlist to find related
  titles on TMDb. If either movies or TV shows have no direct matches, Cine-Nova
  looks for that type in the genres you saved. If no genre matches are available,
  it shows weekly trending picks labeled on the card. Favorites carry twice the weight of watchlist entries.
  The home page shows up to six picks, alternating movies and TV shows when both
  are available. Sign in and save a title to get started.

## Tech stack

- **Frontend:** HTML, CSS, JavaScript modules; optional Vite development server.
- **Backend:** Node.js and Express.
- **Authentication and database:** Firebase Authentication and Cloud Firestore.
- **Catalog data:** TMDb API.

## Getting started

Requirements: **Node.js 22+**, npm, and a TMDb read access token or API key.
Firebase is required for sign-in, saved collections, and community reviews.

### 1. Install dependencies

From the project root:

```sh
cd backend
npm ci
```

### 2. Configure the environment

Copy [backend/.env.example](backend/.env.example) to `backend/.env` if it does
not already exist. Set your TMDb credential:

```dotenv
PORT=5001
TMDB_READ_ACCESS_TOKEN=your_tmdb_read_access_token
```

You can use `TMDB_API_KEY` instead of a read access token.

For member features, fill in the `FIREBASE_*` values in the same file, enable the
authentication providers, and create the default Firestore database. Add your
Admin SDK credential as `backend/serviceAccountKey.json` or set
`GOOGLE_APPLICATION_CREDENTIALS`. Follow the
[Firebase setup guide](backend/docs/accounts.md#setup-and-startup) for provider
configuration and database rules/indexes.

Keep `.env` and service account credentials out of Git.

### 3. Start the app

Run from the project root (or from `backend`):

```sh
npm start
```

Open **[http://localhost:5001/app/](http://localhost:5001/app/)**.
The root URL (`/`) shows the API status. No separate frontend build is needed.
Stop the server with **Ctrl+C**.

## API quick reference

The web app is a client of this JSON API, which you can also call directly. Full
parameter lists are in the [documentation](#documentation).

| Endpoint | Purpose |
| --- | --- |
| `GET /` | API status and a list of endpoints |
| `GET /api/health` | Firestore connectivity check (`503` when Firebase is not configured) |
| `GET /api/search?query=avatar&page=1&year=2009` | Search movies by title |
| `GET /api/discover?genre=28\|12&year=2023&min_rating=7&sort=popularity` | Filter movies by genre, year and rating |
| `GET /api/genres` | Genre IDs and names for the filters |
| `GET /api/movies/trending?time_window=week` | Trending movies (`day` or `week`) |
| `GET /api/movies/popular?region=KR` | Popular movies in a region |
| `GET /api/tv/search?query=Dark` | Search TV shows |
| `GET /api/people/search?query=Tom%20Hanks` | Search people |
| `GET /api/reviews/movie/550` | Reviews for a title |
| `/api/auth`, `/api/account`, `/api/favorites` | Sign-in, library and favorites (Firebase ID token required) |

Example:

```sh
curl "http://localhost:5001/api/search?query=avatar&page=1"
```

```json
{
  "success": true,
  "page": 1,
  "total_pages": 5,
  "total_results": 90,
  "results": [
    {
      "id": 19995,
      "title": "Avatar",
      "overview": "In the 22nd century, a paraplegic Marine is dispatched to the moon Pandora...",
      "poster_path": "/gKY6q7SjCkAU6FqvqWybDYgUKIF.jpg",
      "poster_url": "https://image.tmdb.org/t/p/w500/gKY6q7SjCkAU6FqvqWybDYgUKIF.jpg",
      "release_date": "2009-12-16",
      "vote_average": 7.613,
      "vote_count": 35186,
      "popularity": 32.1349,
      "genre_ids": [878, 28, 12]
    }
  ]
}
```

Invalid input returns `400` with an error message, for example
`GET /api/search` without `query`. Missing TMDb credentials make `/api/search`
return clearly labeled demo data (`"demo_mode": true`) so the app still runs locally.

## Environment variables

Set these in `backend/.env` locally, or in your host's dashboard. See
[backend/.env.example](backend/.env.example).

| Variable | Required | Purpose |
| --- | --- | --- |
| `TMDB_READ_ACCESS_TOKEN` or `TMDB_API_KEY` | Yes | TMDb credential (the read access token takes precedence) |
| `PORT` | No | Server port, default `5001` (hosts like Render set it automatically) |
| `FIREBASE_PROJECT_ID` | For member features | Firebase project used by the Admin SDK and the web app |
| `FIREBASE_WEB_API_KEY`, `FIREBASE_APP_ID` | For sign-in | Public Firebase web app settings |
| `FIREBASE_AUTH_DOMAIN` | No | Defaults to `<project-id>.firebaseapp.com` |
| `GOOGLE_APPLICATION_CREDENTIALS` | For member features | Path to the service-account JSON (or use `backend/serviceAccountKey.json`) |

## Deploying to Render

The repository includes a [render.yaml](render.yaml) Blueprint that runs the API and
the web app as one free Render web service (Node.js 22+).

1. In Render, choose **New > Blueprint** and select this repository.
2. Enter your TMDb credential and Firebase web settings when prompted.
3. Under the service's **Environment > Secret Files**, add `serviceAccountKey.json`
   with the Firebase service-account JSON.
4. In Firebase Authentication, add the `onrender.com` hostname to **Authorized domains**.

The web app is then at `https://<your-service>.onrender.com/app/`. Free services
sleep when idle, so the first request after a while can take about a minute.

## Development

Run these commands from `backend`:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the server with automatic restart |
| `npm test` | Run the automated tests |

For the optional Vite workflow, React demo, build commands, or Docker setup, see
[frontend/README.md](frontend/README.md).

## Documentation

- [Accounts and Firebase setup](backend/docs/accounts.md)
- [Catalog, search, and recommendations](backend/docs/catalog.md)
- [Reviews and ratings](backend/docs/reviews.md)
- [Firestore data model](backend/docs/schema.md)

## Team

Cine-Nova was built as a group project by
[@Ahanashaikh99](https://github.com/Ahanashaikh99) (original repository:
[Ahanashaikh99/Cine-Nova](https://github.com/Ahanashaikh99/Cine-Nova)),
[@Vritika0703](https://github.com/Vritika0703),
[@simran1362](https://github.com/simran1362),
[@ka-suzuki-25](https://github.com/ka-suzuki-25), and
[@yeo-ba](https://github.com/yeo-ba).

Movie and TV data is provided by TMDb. This product uses the TMDB API but is not
endorsed or certified by TMDB.
