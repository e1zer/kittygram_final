# Kittygram Final

Kittygram is a web app for sharing photos and achievements of cats. This
repository runs the React frontend, Django REST API, PostgreSQL, and Nginx in
Docker containers. GitHub Actions checks the backend and frontend, publishes
three Docker Hub images, and sends a Telegram notice.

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

Create public Docker Hub repositories named `kittygram_backend`,
`kittygram_frontend`, and `kittygram_gateway` under your Docker Hub account.
Create a Docker Hub access token and add these repository secrets in GitHub
under **Settings → Secrets and variables → Actions**:

| Secret | Value |
| --- | --- |
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `TELEGRAM_TO` | Telegram chat ID for notifications |
| `TELEGRAM_TOKEN` | Token of your Telegram bot |

Pushing to `main` runs backend Ruff and Django tests plus frontend tests. On
success, the workflow publishes `kittygram_backend`, `kittygram_frontend`,
and `kittygram_gateway` to Docker Hub, then sends a Telegram notification.
It does not deploy to a public server.

## Full Practicum integration tests

The provided integration tests check that Kittygram and Taski are accessible
over HTTPS on the same server and that the Docker Hub images are public. For
those tests, create `tests.yml` in the repository root with real addresses:

```yaml
repo_owner: e1zer
kittygram_domain: https://your-kittygram-domain.example
taski_domain: https://your-taski-domain.example
dockerhub_username: your_dockerhub_username
```

Without a public server, the local Docker setup and the CI image publishing
steps can still be completed, but those public URL integration tests cannot
pass. Keep a copy of the workflow at the repository root as
`kittygram_workflow.yml`, as expected by the Practicum checker.
