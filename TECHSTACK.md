# Tech stack

What PharmReach runs on. The original Next.js and SQLite plan was dropped during the hackathon.

## Front end (`frontend/`)
- React 19, TypeScript and Vite, built as a multi-page site
- Plain CSS, with `lucide-react` icons
- Leaflet 1.9.4 for maps, with OpenStreetMap data

## Back end (`backend/`)
- Python standard library only (`serve.py`): serves the built front end and `/api`
- JSON snapshots in `backend/data/` for products, stores, prices and stock (no database)
- Gemini over REST for the medication helper (`chat.py`); the key stays on the server

## Routing
- OpenTripPlanner in Docker, with OpenStreetMap streets and NJ TRANSIT GTFS feeds (`backend/otp/`, `backend/njt/`)
- Falls back to distance-based estimates when OpenTripPlanner isn't running

## Hosting
- `static-site` branch: browser-only build on GitHub Pages, live at pharmreach.tech
- `main` branch: a Linux server with systemd units and a Cloudflare Tunnel (`infra/`)
