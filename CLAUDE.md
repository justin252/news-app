# news-app

News aggregator by Justin Hsu & Annabel Lin. Uses NewsAPI + Firebase.

## Stack

- Frontend: React 17 + TypeScript, Material-UI v4
- Backend: Express + TypeScript, Firebase Admin SDK
- Auth/DB: Firebase (Auth + Firestore)
- Monorepo: Yarn workspaces (`backend/`, `frontend/`)

## Run

```bash
yarn install                                    # root — installs both workspaces
yarn workspace backend build && yarn workspace backend start  # backend on :8080
yarn workspace frontend start                   # frontend on :3000, proxies to backend
```

## Credentials (gitignored)

- `backend/service-account.json` — Firebase service account key
- `backend/apikey.json` — `{ "key": "<NewsAPI key>" }`

## Architecture

- Frontend proxies API calls to backend via `"proxy": "http://localhost:8080"` in `frontend/package.json`
- Backend fetches from NewsAPI, caches articles in Firestore by country
- Auth: Firebase Auth (Google sign-in), backend verifies ID tokens via `firebase-admin`

## API

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | `/newsToday?country=us` | No | Get cached articles |
| POST | `/refreshNews?country=us` | No | Fetch fresh articles from NewsAPI |
| GET | `/UserPref/:email` | Yes | Get user preferences |
| POST | `/UserPref/:email` | Yes | Create/update user preferences |

## Deployment

Was on Heroku (`news-stop.herokuapp.com`) — now dead. Reviving incrementally.

## Bugs

See [BUGS.md](BUGS.md).
