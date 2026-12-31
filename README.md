# Ledger12

A personal financial ledger application — the next generation after Ledger11.

## Docker deployment

### Prerequisites

- Docker and Docker Compose v2.5+
- A `.env` file or environment variables for secrets (if any)

### Start the stack

```bash
docker compose up -d
```

This starts:
- **nginx** on port 3000 (reverse proxy to the API)
- **webapi** on port 5000 (ASP.NET Core backend with SQLite)

### Volumes

| Volume | Purpose |
|---|---|
| `ledger12data` | SQLite database file (`/data/ledger12.db`), shared between migration-job and webapi |
| `./ledger12data` (bind mount) | Ledger12 data folder, mounted at `/ledger12data` in the migration container only |

### Troubleshooting

- **"Data directory not found"**: Ensure `./ledger12data` exists and contains `appdata.db`.
- **"appdata.db not found"**: The ledger12data folder must have the main database file at its root.