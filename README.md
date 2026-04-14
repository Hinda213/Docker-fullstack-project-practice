# Docker Practice (Beginner)

This project contains a simple full-stack setup:

- `backend/` (Express API on port `5000`)
- `frontend/` (React app served on port `3000`)
- `docker-compose.yml` (runs both services together)

## Practice Goal

Learn Docker in small steps:

1. Build and run one container
2. Build and run another container
3. Run both together with Docker Compose
4. Inspect logs, containers, images, and networks

## Step-by-Step Practice

### 1) Backend only

Build:

```bash
docker build -t practice-backend ./backend
```

Run:

```bash
docker run --rm -p 5000:5000 practice-backend
```

Test in browser:

- `http://localhost:5000/api/hello`

Stop with `Ctrl + C`.

### 2) Frontend only

Build:

```bash
docker build -t practice-frontend ./frontend
```

Run:

```bash
docker run --rm -p 3000:3000 practice-frontend
```

Open:

- `http://localhost:3000`

Stop with `Ctrl + C`.

### 3) Both services with Compose

From project root:

```bash
docker compose up --build
```

Open:

- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:5000/api/hello`

Stop:

```bash
docker compose down
```

## Useful Commands to Practice

```bash
docker ps
docker images
docker compose ps
docker compose logs -f backend
docker compose logs -f frontend
docker network ls
```

## Notes

- Browser-side frontend calls backend at `http://localhost:5000/api/hello`.
- `.dockerignore` files are added in `backend/` and `frontend/` to avoid sending `node_modules` into build context.
