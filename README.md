# Netflix Clone

A Netflix-style streaming UI built with React while learning the framework.
Sign up / sign in with Firebase Auth, pick a profile, and browse a catalogue
of films and series stored in Firestore. A TMDB-powered row component with
YouTube trailer playback is also included (see Notes).

![Browse page](images/demo1.png)

![Profiles and details](images/demo2.png)

![Trailer player](images/demo3.png)

## Features

- Firebase Authentication — sign up, sign in, sign out, protected routes
- Profile selection screen with multiple users
- Marketing landing page — hero, jumbotron sections, FAQ accordion,
  email opt-in form
- Films and series catalogue loaded from Firestore (`useContent` hook),
  seeded from `src/seed.js`
- Fuzzy search across titles (Fuse.js)
- Compound components + styled-components throughout

## Tech stack

- React 17 (Create React App), React Router v5
- Firebase 8 — Auth + Firestore
- TMDB API via Axios
- styled-components, Fuse.js, react-youtube, movie-trailer

## Getting started

```bash
npm install
npm start
```

The app runs at http://localhost:3000.

### API keys

Add your own keys before running — the ones in the repo are placeholders:

1. **Firebase** — create a project at
   [console.firebase.google.com](https://console.firebase.google.com), then put
   your web app config in `src/lib/firebase.prod.js`.
2. **TMDB** — get a free API key at
   [themoviedb.org](https://www.themoviedb.org/settings/api) and replace
   `API_KEY` in `src/request.js`.

Seed the Firestore `films` and `series` collections once with
`seedDatabase(firebase)` in `src/lib/firebase.prod.js` (currently commented
out — running it twice duplicates the data).

## Notes

- Learning project, built from a tutorial base and extended with live TMDB
  data. Not affiliated with Netflix.
- `src/components/row.js` fetches live TMDB rows (Trending, Netflix
  Originals, Top Rated, genre rows) and plays trailers via YouTube, but it is
  not currently wired into any route — the browse page renders the
  Firestore catalogue instead (card grid in `src/containers/browse.js`,
  with a trailer player on each card).
