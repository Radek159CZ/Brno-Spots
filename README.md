# Brno Spots

An interactive map of my favourite places in Brno and the surrounding area –
with photos, my rating and personal tips (*what to order, what to skip*).

> 🚧 Work in progress – stage 1 (MVP) is being built.

## Tech stack

| Layer    | Technology                                  |
| -------- | ------------------------------------------- |
| Frontend | React (Vite), react-leaflet, Mapy.com tiles |
| Backend  | Python, FastAPI, SQLModel                   |
| Database | SQLite (PostgreSQL later)                   |
| DevOps   | Docker, Docker Compose, nginx               |

## Repository structure

```
.
├── frontend/             # React single-page app (map UI)
├── backend/              # FastAPI REST API + database
├── docker-compose.yaml   # runs the whole app with one command
├── .env.example          # template for your local .env
└── README.md
```

## Getting started

### Quick start with Docker

Requirements: Docker Desktop (or Docker Engine with Compose)

```bash
cp .env.example .env   # optional: put your Mapy.com API key into .env
docker compose up --build
```

Open http://localhost:8080. Stop it with `Ctrl+C`; `docker compose down`
removes the containers (the database is kept in the `db-data` volume,
`docker compose down -v` deletes it too).

### Local development

Run the backend and the frontend, each in its own terminal.

#### Backend

Requirements: Python 3.11+

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate       # Windows (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API runs on http://localhost:8000 (interactive docs at
http://localhost:8000/docs). On the first start it creates the SQLite database
`backend/brno_spots.db` and fills it with sample places. Delete the file to
start again from the sample data.

Tests: `pytest` (inside `backend/`, with the virtual environment active).

#### Frontend

Requirements: Node.js 20+

```bash
cd frontend
npm install
cp .env.example .env   # then put your Mapy.com API key into .env
npm run dev
```

Open http://localhost:5173. The dev server forwards `/api/...` requests to the
backend.

Without an API key, the map falls back to OpenStreetMap tiles, so the app
works out of the box.

> **Windows / PowerShell:** if `npm` says *running scripts is disabled*, use
> `npm.cmd run dev`, or allow scripts for your user once:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## Architecture

```
browser ──► nginx (frontend container, :8080)
              ├── /        → built React app (static files)
              └── /api/... → FastAPI (backend container, :8000) → SQLite (volume)
```

- **Frontend** – React + Vite. In Docker it is built in a Node.js stage and
  then served by nginx, which also forwards `/api` requests to the backend.
  In development the Vite dev server does the same via its proxy.
- **Backend** – FastAPI with SQLModel. On startup it creates the tables and
  fills an empty database with sample places. Only nginx can reach it; it has
  no port open to the outside.
- **Database** – a SQLite file, stored in a Docker volume so it survives
  rebuilds.

## Credits

Sample photos are from Wikimedia Commons under CC BY-SA licences – see
[frontend/public/photos/CREDITS.md](frontend/public/photos/CREDITS.md).

## Roadmap

- [x] Map of Brno with sample pins
- [x] List / map views, category filter, search, sorting
- [x] Place detail (description, photo, rating, tips)
- [x] "Navigate" button → Mapy.com route
- [x] Czech / English UI
- [x] REST API + database for places (read-only)
- [x] Docker Compose setup (frontend + backend)
- [ ] Create / edit / delete places (single owner)
- [ ] Events / opening hours from external sources
- [ ] Stage 2: menu items with prices and "last updated" date
- [ ] Stage 3: public transport info, multiple users
