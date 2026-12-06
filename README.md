# Kittygram Final

Kittygram is a web app for sharing photos and achievements of cats. This
repository runs the React frontend, Django REST API, PostgreSQL, and Nginx in
Docker containers. GitHub Actions checks the backend and frontend, publishes
three Docker Hub images, deploys them to a server, and sends a Telegram notice.

## Run locally

Requirements: Docker Desktop with Docker Compose.

```bash
cp .env.example .env
```

Change `SECRET_KEY`, `POSTGRES_PASSWORD`, `ALLOWED_HOSTS`, and
`CSRF_TRUSTED_ORIGINS` in `.env`, then start the services:

```bash
docker compose up --build
```

Open the app at `http://localhost:9000/`. The API is under `/api/` and the
admin page is under `/admin/`. Create an administrator with:

```bash
docker compose exec backend python manage.py createsuperuser
```

Stop the containers with `docker compose down`. Persistent database, static,
and media data are stored in named Docker volumes.

## CI/CD setup

Create a Docker Hub access token and add these repository secrets in GitHub
under **Settings → Secrets and variables → Actions**:

| Secret | Value |
| --- | --- |
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `SERVER_HOST` | Server IP address or hostname |
| `SERVER_USER` | SSH username |
| `SERVER_SSH_KEY` | Private SSH key for that server |
| `SERVER_DEPLOY_PATH` | Absolute server directory for Kittygram |
| `TELEGRAM_TO` | Telegram chat ID for notifications |
| `TELEGRAM_TOKEN` | Token of your Telegram bot |

Create public Docker Hub repositories named `kittygram_backend`,
`kittygram_frontend`, and `kittygram_gateway` under your Docker Hub account.
The server needs Docker Compose and an `.env` file in `SERVER_DEPLOY_PATH`.
The existing public Nginx reverse proxy must route the Kittygram domain to
port `9000`; Taski must also be available through that same server. Configure
`ALLOWED_HOSTS` and `CSRF_TRUSTED_ORIGINS` in the server `.env` for the
Kittygram domain. Do not commit `.env` or private credentials.

Pushing to `main` runs backend Ruff and Django tests plus frontend tests. On
success, the workflow publishes `kittygram_backend`, `kittygram_frontend`,
and `kittygram_gateway` to Docker Hub, updates the server, and sends a
Telegram notification.

## Run the project checklist tests

Create `tests.yml` in the repository root with your own public deployment
addresses and Docker Hub username:

```yaml
repo_owner: e1zer
kittygram_domain: https://your-kittygram-domain.example
taski_domain: https://your-taski-domain.example
dockerhub_username: your_dockerhub_username
```

After the workflow is in place, keep a copy at the repository root as
`kittygram_workflow.yml`, as expected by the Practicum checker. Install
`backend/requirements.txt` and run `pytest` from the repository root after
both applications are available at their HTTPS addresses.
