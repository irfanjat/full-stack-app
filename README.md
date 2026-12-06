# Full-Stack Todo App

A small todo application with a React frontend, an Express API, and a SQLite database, packaged with Docker Compose.

## Overview

The application demonstrates a three-tier containerized setup:

- A React single-page app built with Vite and served by nginx.
- An Express API that uses `better-sqlite3` for persistence.
- A named Docker volume that keeps the SQLite database across container restarts.

The frontend proxies `/api/` requests to the backend, so the browser only needs to reach the frontend container.

## Architecture

```mermaid
flowchart LR
    B[Browser] -->|HTTP :9090| FE[Frontend container<br/>nginx + React build]
    FE -->|/api/* proxy| BE[Backend container<br/>Express :4000]
    BE --> DB[(SQLite<br/>/app/data/todos.db)]
    DB --- VOL[(Docker volume<br/>todo-data)]

    CI[GitHub Actions<br/>push to main] --> IMG[Build and push<br/>DockerHub images]
    IMG -.-> FE
    IMG -.-> BE
```

## Tech Stack

- React 19, Vite 6, nginx 1.27
- Node.js 22, Express 4, `better-sqlite3` 11
- Docker multi-stage builds and Docker Compose
- GitHub Actions with Docker Buildx

## Prerequisites

- Docker Engine with Docker Compose v2
- Ports `9090` and `4000` available on the host
- Optional for local source development: Node.js 22 and npm

## Quick Start

```bash
# Build and start both containers
docker compose up --build

# Or run detached
docker compose up -d --build
```

Open:

- Frontend: <http://localhost:9090>
- API: <http://localhost:4000/api/todos>

Stop the stack:

```bash
docker compose down          # keep the SQLite volume
docker compose down -v       # also remove the todo-data volume
```

## Usage

- Enter a todo title and submit the form to create a todo.
- Click a todo's title to toggle completion.
- Click the `x` button to delete it.
- Todos are stored in the `todo-data` volume and survive `docker compose down` / `up`.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/todos` | List all todos, newest first. |
| `POST` | `/api/todos` | Create a todo. Body: `{"title": "..."}`. |
| `PATCH` | `/api/todos/:id` | Toggle completion. Body: `{"completed": true}`. |
| `DELETE` | `/api/todos/:id` | Delete a todo. Returns `204`. |

Example:

```bash
curl http://localhost:4000/api/todos
curl -X POST http://localhost:4000/api/todos \
  -H 'Content-Type: application/json' \
  -d '{"title":"Review the README"}'
```

The API also accepts requests through the frontend proxy at `http://localhost:9090/api/todos`.

## Project Structure

```text
.
├── backend/
│   ├── src/
│   │   ├── db.js          # Opens SQLite and creates the todos table
│   │   └── index.js       # Express routes
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── nginx.conf         # Serves the SPA and proxies /api to backend
│   ├── vite.config.js
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml
├── .github/workflows/deploy.yml
└── README.md
```

## Configuration

The application does not require secrets to run locally. The backend reads an optional `PORT` environment variable (default `4000`); Compose sets it to `4000`.

GitHub Actions requires these repository secrets to push images to DockerHub:

| Secret | Purpose |
|--------|---------|
| `DOCKER_USERNAME` | DockerHub username used in image tags and login. |
| `DOCKER_PASSWORD` | DockerHub password or access token. |

No credentials are stored in the repository.

## CI/CD

On every push to `main`, `.github/workflows/deploy.yml`:

1. Logs in to DockerHub using `DOCKER_USERNAME` and `DOCKER_PASSWORD`.
2. Builds and pushes `${DOCKER_USERNAME}/todo-backend:latest`.
3. Builds and pushes `${DOCKER_USERNAME}/todo-frontend:latest`.

The workflow builds images only; it does not deploy them to a server.

## Verification and Testing

There is no automated test suite in the repository. Lightweight checks:

```bash
# Validate the Compose file
docker compose config

# Confirm both services are running
docker compose ps

# Exercise the API
curl -s http://localhost:4000/api/todos

# Check the frontend responds
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:9090/
```

The CI workflow verifies that both Docker images build successfully on push to `main`.

## Limitations

- SQLite is a single-file database intended for a single backend instance; there is no replication or horizontal scaling.
- There is no authentication or authorization; todos are shared by anyone who can reach the API.
- CORS is enabled for all origins and the API has no rate limiting.
- The schema is created at startup with `CREATE TABLE IF NOT EXISTS`; there are no migrations.
- The frontend Vite dev proxy points at `http://backend:4000`, which resolves only inside Compose. Use the Docker Compose workflow for the supported setup.

## Author

Irfan Ali - [github.com/irfanjat](https://github.com/irfanjat)
