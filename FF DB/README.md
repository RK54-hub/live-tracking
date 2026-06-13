# RK Live Tracking — Deployment

Overview
- Flask app (`server.py`) that serves the UI and REST APIs; uses local SQLite (`bus_tracking.db`).

Local run
- Install dependencies:

```bash
python -m pip install -r requirements.txt
```
- Start for development:

```bash
python server.py
```
- Production (gunicorn):

```bash
gunicorn server:app --workers 4 --bind 0.0.0.0:3000
```

Docker
- Build image:

```bash
docker build -t rk-live-tracking:latest .
```
- Run with a local persistent DB (Linux/macOS):

```bash
docker run -p 3000:3000 -v $(pwd)/bus_tracking.db:/app/bus_tracking.db rk-live-tracking:latest
```
- Run on Windows PowerShell:

```powershell
docker run -p 3000:3000 -v ${PWD}\\bus_tracking.db:/app/bus_tracking.db rk-live-tracking:latest
```

CI / Container Registry
- A GitHub Actions workflow (`.github/workflows/docker-image.yml`) builds and pushes the image to `ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}:latest` on push to `main`.

Render
- `render.yaml` is included so Render can auto-create a web service. Alternatively, in Render configure:
  - Build command: `pip install -r requirements.txt`
  - Start command: `gunicorn server:app --workers 4 --bind 0.0.0.0:$PORT`
- Note: enable persistent disk or migrate to Postgres for durable data; SQLite is local and may be ephemeral on many hosts.

Environment variables
- `ALLOWED_MOBILES` — comma-separated whitelist (default `*` allows all).
- `NGROK_AUTH_TOKEN` — optional; the app can start a pyngrok tunnel if set.
- `PORT` — provided by the host (Procfile and Docker image use `$PORT`).

Quick Git commands to push to GitHub

```bash
git init
git add .
git commit -m "Add deployment files"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo>.git
git push -u origin main
```

Notes
- `Procfile` is present for Render/Heroku style deploys.
- For production, prefer a managed DB (Postgres) and HTTPS termination at the PaaS.
