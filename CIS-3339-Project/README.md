# Data Platform Project

Full-stack (MEVN) app for nonprofit organizations and their Community Health Workers:
clients, events, services, event registration and a dashboard.

This iteration builds on work by earlier CIS 4339 students (Jeremy Griffith and Edwin Charly, Spring 2023;
Elliot Farmer Garcia, Agatha Molski and Chris Blanco, Fall 2022).

## How the system is deployed

The app has three parts. Each one runs in its own place:

| Part | Technology | Where it runs | Address |
| --- | --- | --- | --- |
| Database | MongoDB | **MongoDB Atlas** (free M0 cloud cluster) | the `MONGO_URL` connection string |
| Backend API | Node.js + Express (`backend/`) | Node.js on the grader's or presenter's computer (or a host such as Render) | `http://localhost:3000` |
| Frontend | Vue 3 + Vite (`frontend/`) | A **production build** (`frontend/dist`) served as static files | `http://localhost:4173` (or `5173` in dev mode) |

```text
Browser ──> Frontend (Vue build) ──HTTP/JSON──> Backend API (Express) ──> MongoDB Atlas (cloud)
```

The database is already set up and filled with the demo accounts and sample data, so a grader
only needs the two `.env` files, Node.js, and the steps below.

## Demo accounts

| Account | Username | Password | Role | Can |
| --- | --- | --- | --- | --- |
| 1 | `admin` | `admin` | editor | view, create, edit, delete, register clients for events |
| 2 | `user` | `user` | viewer | view everything, change nothing |

## Prerequisites

- **Node.js 18 or newer** (includes npm). Check with `node -v`.
- The two `.env` files submitted on **Canvas** (`backend.env` and `frontend.env`).
- Internet access (the database is in the cloud).

All commands below work in macOS Terminal and Windows PowerShell. Run them from the repository
root (the folder that contains `CIS-3339-Project`).

## Step 1: Add the `.env` files

The real database connection string is **not stored on GitHub**, because this repository is public.
It is submitted on Canvas instead.

1. Save `backend.env` from Canvas as `CIS-3339-Project/backend/.env`
2. Save `frontend.env` from Canvas as `CIS-3339-Project/frontend/.env`

The file names must be exactly `.env`, with no `.txt` at the end.
On macOS, press **Cmd+Shift+.** in Finder to show files that start with a dot.

## Step 2: Start the backend

```bash
cd CIS-3339-Project/backend
npm install
npm start
```

You should see:

```text
Database connection Success!
Server listening on port 3000
```

Check that it works by opening <http://localhost:3000/health>. You should see
`{"status":"ok","db":"connected"}`.

Leave this terminal open.

## Step 3: Build and serve the frontend

Open a **second** terminal:

```bash
cd CIS-3339-Project/frontend
npm install
npm run build      # creates the production build in frontend/dist
npm run preview    # serves frontend/dist at http://localhost:4173
```

Open <http://localhost:4173>, click **Login**, and sign in as `admin` / `admin` or `user` / `user`.

For development with hot reload, use `npm run dev` instead (opens <http://localhost:5173>).

## Step 4: Verify the deployment

| Check | How | Expected |
| --- | --- | --- |
| API is up | Open <http://localhost:3000/health> | `{"status":"ok","db":"connected"}` |
| Editor login | Log in as `admin` / `admin` | Dashboard, plus Client Intake Form, Create Event and Create Service in the menu |
| Viewer login | Log in as `user` / `user` | Dashboard; edit buttons are disabled |
| Data loads | Click **Find Client** | 16 sample clients across 2 pages |
| Refresh works | Open a client's details and refresh the page | Page reloads, still logged in |
| Viewer is blocked | As `user`, go to `localhost:4173/clientform` | Sent back to the Dashboard |

## Configuration (`.env` files)

**`backend/.env`**

| Variable | Purpose |
| --- | --- |
| `MONGO_URL` | MongoDB Atlas connection string (includes the database name `dataplatform`) |
| `PORT` | API port (`3000`) |
| `ORG_ID` | The organization this backend serves; every query is limited to it |
| `ORG_NAME` | Organization name used when the database is initialized |
| `JWT_SECRET` | Secret used to sign login tokens |
| `JWT_EXPIRES_IN` | How long a login lasts (`8h`) |
| `CORS_ORIGIN` | Frontend addresses allowed to call the API, comma-separated (`http://localhost:5173,http://localhost:4173`) |
| `SEED_VIEWER_USERNAME` / `SEED_VIEWER_PASSWORD` | Viewer account created by `db:init` (`user` / `user`) |
| `SEED_EDITOR_USERNAME` / `SEED_EDITOR_PASSWORD` | Editor account created by `db:init` (`admin` / `admin`) |

**`frontend/.env`**

| Variable | Purpose |
| --- | --- |
| `VITE_ROOT_API` | Address of the backend API (`http://localhost:3000`). Vite builds it into the app, so run `npm run build` again after changing it. |

## How we set up the database (MongoDB Atlas)

A grader does **not** need to do this; it has already been done. It is documented so the
setup can be reproduced.

1. Create a free **M0** cluster in MongoDB Atlas (AWS, US region).
2. **Database Access:** create a database user used only for this project.
3. **Network Access:** allow access from anywhere (`0.0.0.0/0`) so graders and teammates can connect.
4. **Connect → Drivers:** copy the connection string, put the password in it, and add the
   database name before the `?`:
   `mongodb+srv://<user>:<password>@<cluster>.mongodb.net/dataplatform?retryWrites=true&w=majority`
5. Put that string in `backend/.env` as `MONGO_URL`.
6. Create the organization, the two accounts and the sample data:

```bash
cd CIS-3339-Project/backend
npm install
npm run db:init
```

`db:init` checks the configuration first and stops with a clear message if anything is missing.
It hashes both passwords with bcrypt, creates the indexes, and adds 16 clients, 16 services and
16 events with sample registrations. It also creates a separate **Isolation Test Org**, used to
show that one organization can never see another's data. Running it again creates no duplicates
and deletes nothing.

```bash
npm run db:reset   # DESTRUCTIVE: deletes this organization's clients, events and services, then adds the samples again
```

## Deploying online (optional)

The same build can be hosted on the internet without code changes:

**Backend on Render**

1. New → Web Service → this repository.
2. Root directory `CIS-3339-Project/backend`, build command `npm install`, start command `npm start`.
3. Add every variable from `backend/.env` as an environment variable, plus `NODE_VERSION=20`.
   Use a new `JWT_SECRET` for the hosted version.
4. After the frontend is deployed, set `CORS_ORIGIN` to its address (no trailing slash).
5. Check `https://<backend-address>/health`.

**Frontend on Netlify**

1. Import this repository.
2. Base directory `CIS-3339-Project/frontend`, build command `npm run build`, publish directory `dist`.
3. Environment variable `VITE_ROOT_API` = the Render backend address (no trailing slash).
4. **SPA fallback:** `frontend/public/_redirects` contains `/*  /index.html  200`, so refreshing
   a page such as `/clientdetails/<id>` loads the app instead of a 404. Other static hosts need an
   equivalent "rewrite every path to `/index.html`" rule.

## Security

- Every client, event and service route requires a valid login (`401` otherwise).
- Creating, editing, deleting and registering also require the `editor` role (`403` otherwise).
- Every database query is limited to the logged-in user's organization; other organizations'
  records return `404`.
- CORS only allows the addresses in `CORS_ORIGIN`.
- A failed login always says "Invalid username or password".
- Errors are always returned as `{ "error": "..." }`, without stack traces.
- The real `.env` values are shared through Canvas, not GitHub. The Atlas user and `JWT_SECRET`
  will be changed after grading.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Missing required environment variable(s)` | `backend/.env` is missing or misnamed. It must be exactly `.env`. |
| `Mongo Connection Error` or `bad auth` | The password in `MONGO_URL` is wrong, or still has `<` `>` around it. |
| Connection times out | Atlas Network Access does not allow your network, or the Wi-Fi blocks it. Try another network. |
| Website says "Unable to reach the server" | The backend is not running. Start it with `npm start` in `backend`. |
| Login fails in the browser with a CORS error in the console | The frontend's address is not in `CORS_ORIGIN`. Add it and restart the backend. |
| "Port 4173 is in use" | Another preview is running. Close it, or add the new port to `CORS_ORIGIN`. |

## Project structure

```text
CIS-3339-Project/
  backend/
    app.js                 Express setup, CORS, /health, central error handler
    auth/                  requireAuth and requireRole middleware
    models/                Mongoose schemas
    routes/                clients, events, services, org, users
    scripts/dbInit.js      npm run db:init / db:reset
    utils/withOrg.js       limits every query to the user's organization
  frontend/
    src/api/api.js         Axios client and the single error interceptor
    src/composables/       useApi (loading / error / data)
    src/components/        DataTable and charts
    src/store/             Pinia login session (restored on refresh)
    src/router/            routes and the editor-only guard
    src/views/             pages
    public/_redirects      SPA fallback for static hosting
```

## Known limitations

- The login token is stored in the browser's `localStorage`; an httpOnly cookie would be safer.
- Role checks in the frontend are only for the user's convenience; the backend enforces the real rules.
- Sorting and pagination happen in the browser, which suits hundreds of records but not very large organizations.
- Render's free plan sleeps when idle, so the first request after a pause can take about a minute.
- There is no automated test suite yet.
