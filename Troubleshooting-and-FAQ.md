# Troubleshooting & FAQ

Quick answers for local development and the public demo. For detailed setup steps, start with [[Quick Start & Installation|Quick-Start-and-Installation]]; for request and response details, see the [[API Reference|API-Reference]].

## Local setup

### Docker Compose fails to start

- Confirm Docker is running and the ports used by the stack are available: `5001`, `8001`, `5432`, `5433`, and `6379`.
- Check that `.env` exists, is based on `.env.example`, and contains valid WeatherAPI and secret-key values.
- Inspect the failing service with `docker compose ps` and `docker compose logs <service>`.

### The app cannot connect to PostgreSQL

Wait for the database health check and migration service to complete:

```bash
docker compose ps
docker compose logs migration
```

Check `DATABASE_URL` and the matching PostgreSQL credentials in `.env`. Use the separate test database on port `5433` for tests; do not run tests against production data.

### I get `ModuleNotFoundError: weatherender`

Run commands in the repository's Docker Compose context, or install the package in the active Python environment:

```bash
pip install -e .
```

### Redis is unavailable

The weather endpoints fall back to fetching fresh data from WeatherAPI when Redis cannot be reached. For the local stack, check the `cache` service:

```bash
docker compose logs cache
```

## API questions

### What is the difference between v1 and v2?

- `/api/weather` is the synchronous Flask API and uses Marshmallow validation.
- `/api/v2/weather` is the asynchronous FastAPI API and uses Pydantic v2.

The production process serves both. In Compose, use port `5001` for the Flask-only service or `8001` for the combined FastAPI + Flask service.

### Where are the API docs?

- v1: `/apidocs`
- v2: `/v2/docs` (Swagger UI) and `/v2/redoc` (ReDoc)

### Why did I receive `429 Too Many Requests`?

The weather endpoints have a limit of 25 requests per minute per IP per worker. Reduce request frequency and retry after the current minute. With multiple workers, counters are maintained per worker rather than as one global quota.

### How long is a weather response cached?

The default Redis TTL is 300 seconds (5 minutes). Set `REDIS_TTL` to change it. If Redis is unavailable, the request uses the upstream WeatherAPI directly.

## Live demo

### Why is the first request slow?

The demo runs on Render's free tier, where cold starts can cause delays. A scheduled ping helps keep the service warm but cannot guarantee that every request will be immediate.

### The database-backed health check returns an error

`/health` and `/api/v2/health` check database connectivity. A failure may indicate a database pause or an invalid/unavailable connection. The demo's free-tier Supabase database may pause after an extended period without database activity; availability is not guaranteed.

### Where should I ask for help?

Check the repository's [README](https://github.com/Weatherender-foundation/Weatherender/blob/main/README.md), search [existing issues](https://github.com/Weatherender-foundation/Weatherender/issues), or open an issue with the error message, steps to reproduce, and relevant environment details. **Never include API keys, passwords, or other secrets.**

For security vulnerabilities, use the private reporting instructions in the [Security Policy](https://github.com/Weatherender-foundation/Weatherender/blob/main/SECURITY.md), not a public issue.
