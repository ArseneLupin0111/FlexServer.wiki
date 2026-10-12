# Installation

[Start](Home) · [Configuration](Configuration) · [Usage](Usage)

## Run from source

Requirements: Git, **Node.js 22** and npm per the README. Go is only needed when building the host agent; Docker is not required for this approach.

```bash
git clone https://github.com/ArseneLupin0111/FlexServer.git
cd FlexServer
npm ci
npm run build
npm start
```

The default configuration is `APP_MODE=demo`, port `3000`, and JSON storage. If a `.env` file already exists, check the mode and keep `ENABLE_WEB_TERMINAL=false` before the trial run.

- Dashboard: <http://localhost:3000/vps>.
- Intro page: <http://localhost:3000>.
- Health API: <http://localhost:3000/api/health>.

The demo needs no dashboard password or real VPS. Simulated data is not real telemetry.

### Development

Run two terminals at the repository root:

```bash
npm run dev
```

```bash
npm run dev:web
```

Use the Vite address printed in the frontend terminal. `npm run build` builds the frontend and then the API; `npm start` runs the built API and serves the frontend from `public/`.

## Docker Compose

Requires Docker and Compose v2. Create a `.env` file at the repository root from `.env.example`, set a strong **`POSTGRES_PASSWORD`**, and keep `APP_MODE=demo` while experimenting. Do not commit `.env` to Git.

```bash
docker compose up --build -d
docker compose ps
docker compose logs --tail=100 api
```

Compose currently includes PostgreSQL/TimescaleDB, a migration service that runs before the API, and nginx serving the web UI.

| Address | Role |
| --- | --- |
| `http://localhost:3000/vps` | Dashboard via nginx |
| `http://127.0.0.1:3001/api/health` | API bound to loopback for development |

**Note:** the web UI is mapped as `3000:80`, with no loopback-only restriction in the current Compose setup. Run trial instances only on a trusted network or behind a firewall; do not expose the demo publicly or treat it as a hardened deployment. Local mode needs its own configuration and passwords, not just a change of `APP_MODE`.

```bash
docker compose down
```

The command above keeps named volumes. **`docker compose down -v` deletes volumes and data**; do not use it for normal restarts.

## Switch to local mode from source

Keep demo storage separate from real data. Example non-secret values in `.env`:

```dotenv
APP_MODE=local
ENABLE_WEB_TERMINAL=false
DATA_DIR=data-local
PRIVATE_DIR=private-local
STORAGE_DRIVER=json
```

Add a separate, random `DASHBOARD_SESSION_SECRET` at least 32 characters long; do not use a sample string. Create the admin password with the CLI under the same configuration/storage:

```bash
npm run set-dashboard-password
npm run build
npm start
```

With HTTPS/reverse proxy, configure origin, cookies, and proxy settings per [Configuration](Configuration), then read [Security and Operations](Security-and-Operations). Do not enable the terminal on the first deployment.

## Linux amd64 installer

An installer is available at [`scripts/install/install.sh`](https://github.com/ArseneLupin0111/FlexServer/blob/main/scripts/install/install.sh). Download and read the script before running it with `sudo`; verify the image/tag it will deploy. Do not pipe a network download directly into a root shell by default.

The installer uses different ports/directories than development Compose: by default `/opt/vps-manager`, web `38280`, API `38281`. The script has a default image of `:latest`, while CI publishes tags by commit SHA; verify that the image/tag exists and do not assume `latest` has been released. See [CI/CD](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/ci-cd.md) before using it on a real machine.

## Sources

- [README and Node requirements](https://github.com/ArseneLupin0111/FlexServer/blob/main/README.md)
- [npm scripts](https://github.com/ArseneLupin0111/FlexServer/blob/main/package.json)
- [Docker Compose](https://github.com/ArseneLupin0111/FlexServer/blob/main/docker-compose.yml)
- [Demo guide](https://github.com/ArseneLupin0111/FlexServer/blob/main/docs/demo.md)
