### Usage (development)

```bash
# From solution root:
dotnet run --project ledger12.MigrateFromLedger11

# With custom paths:
dotnet run --project ledger12.MigrateFromLedger11 -- \
  --data-dir "./ledger11data" \
  --connection-string "Data Source=./ledger12.API/data/ledger12.API.db"
```

The default data directory is `/ledger11data`, or the value of `LEDGER11DATADIR` if set.

### Usage (Docker)

The migration tool is packaged as a Docker image but is not part of `docker-compose.yml`. See the root `README.md` for full deployment instructions.

```bash
# From the repository root
docker build -f backend/ledger12.MigrateFromLedger11/Dockerfile -t ledger12-migrate backend

# Run the migration container against a local Ledger11 data folder
docker run --rm \
  -v ledger12data:/data \
  -v "$PWD/ledger11data:/ledger11data" \
  -e ConnectionStrings__AppDbContextConnection="Data Source=/data/ledger12.db" \
  ledger12-migrate
```

> ⚠️ The migration drops and recreates the Ledger12 database.

### Connection string resolution order

1. `--connection-string` CLI argument
2. API project's `appsettings.json` (file lookup, for development)
3. `ConnectionStrings__AppDbContextConnection` environment variable (Docker convention)
4. Default: `Data Source=./data/ledger12.API.db`
