# Ledger12

A personal financial ledger application — the next generation after Ledger11.

## Docker deployment

### Prerequisites

- Docker and Docker Compose v2
- A `.env` file based on `.env.example`
- The external Docker volume `ledger12data` (created once with `docker volume create ledger12data`)

### Environment variables

Copy `.env.example` to `.env` and set the values:

| Variable | Required | Purpose |
|---|---|---|
| `L12_TUNNEL_TOKEN` | For the Cloudflare tunnel | Token used by the `cloudflaretunnel` service |
| `L12_ALLOWED_HOSTS` | Yes in production | Semicolon-separated public hostname(s) the API answers for; passed to ASP.NET Core `AllowedHosts` |
| `L12_ALLOWED_ORIGIN` | No | Cross-origin frontend origin (e.g. `https://app.example.com`); leave empty for same-origin only |

### Start the stack

```bash
cp .env.example .env
# edit .env with your values
docker volume create ledger12data
docker compose up -d
```

The app is available at http://localhost:8080. The frontend serves the SPA and reverse-proxies `/api/` to the backend.

This starts:

| Service | Description |
|---|---|
| `web` | nginx serving the built frontend, published on host port `8080`; proxies `/api/` to `webapi:5000` |
| `webapi` | ASP.NET Core backend with SQLite, listening on internal port `5000` (not published to the host) |
| `cloudflaretunnel` | Cloudflare tunnel connector (`cloudflared`), requires `L12_TUNNEL_TOKEN` |

### Volumes

| Volume | Purpose |
|---|---|
| `ledger12data` | External named volume mounted at `/data` in `webapi`; holds the SQLite database at `/data/ledger12.db` |

### Migrating from Ledger11

The migration tool is not part of `docker-compose.yml`; it is built and run separately. It expects a Ledger11 data folder containing `appdata.db` and `space-*.db` files, and it **drops and recreates** the Ledger12 database.

```bash
# Build the migration image
docker build -f backend/ledger12.MigrateFromLedger11/Dockerfile -t ledger12-migrate backend

# Stop the stack so the database is not in use
docker compose down

# Run the migration (from the repository root)
docker run --rm \
  -v ledger12data:/data \
  -v "$PWD/ledger11data:/ledger11data" \
  -e ConnectionStrings__AppDbContextConnection="Data Source=/data/ledger12.db" \
  ledger12-migrate

# Start the stack again
docker compose up -d
```

See `backend/ledger12.MigrateFromLedger11/README.md` for CLI options and connection-string resolution.

### Local development

```bash
npm install
npm ci --prefix frontend
npm run dev
```

`npm run dev` starts the API on http://localhost:5088 and the frontend dev server with `/api` proxied to it.

```bash
npm test
npm run build
```

### Troubleshooting

- **"external volume ... not found"**: Create the volume with `docker volume create ledger12data` before running `docker compose up -d`.
- **Requests rejected or host errors from the API**: Ensure `L12_ALLOWED_HOSTS` matches the public hostname(s) served through the tunnel. Production fails fast if `AllowedHosts` is empty or `*`.
- **`cloudflaretunnel` exits or does not connect**: Check that `L12_TUNNEL_TOKEN` is set in `.env`.
- **"Data directory not found"** (migration): Ensure the Ledger11 data folder (`./ledger11data` in the example above, or the path passed via `--data-dir`) exists.
- **"appdata.db not found"** (migration): The Ledger11 data folder must have `appdata.db` at its root, along with the `space-*.db` files.
