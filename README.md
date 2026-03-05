# sfr-python-django

Minimal Python Django example with a `/health` endpoint.

## Build & Run

```bash
docker compose up --build
```

## Test

```bash
curl http://localhost:8000/health
# → {"status":"ok"}
```

## Stop

```bash
docker compose down
```
