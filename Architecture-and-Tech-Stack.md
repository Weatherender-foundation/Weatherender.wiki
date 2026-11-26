<p align="center">
  <img src="https://avatars.githubusercontent.com/u/323290598?s=100&v=4" width="82" alt="Weatherender Foundation">
</p>

<h1 align="center">Architecture &amp; Tech Stack</h1>

<p align="center">
  One Python project. Two API stacks. A shared weather domain.
</p>

<p align="center">
  <a href="https://github.com/Weatherender-foundation/Weatherender">Repository</a> ·
  <a href="https://weather-7icc.onrender.com/v2/docs">API v2 docs</a> ·
  <a href="https://weather-7icc.onrender.com/apidocs">API v1 docs</a>
</p>

Weatherender combines a Flask web application, a synchronous JSON API, an asynchronous FastAPI API, and a CLI. PostgreSQL stores request history, Redis caches upstream weather responses, and a shared Python domain layer connects the interfaces.

> **The key deployment detail:** local Compose runs Flask on `:5001` and the combined FastAPI + Flask service on `:8001`. Production uses the combined service: Uvicorn serves FastAPI directly and mounts Flask through `a2wsgi.WSGIMiddleware`.

## At a glance

| Interface | Runtime | Main responsibility |
| --- | --- | --- |
| Web dashboard + API v1 | Flask · synchronous | HTML UI and `/api/weather` |
| API v2 | FastAPI · asynchronous | `/api/v2/weather` and async readiness |
| CLI | Python console script | Prompt for a city and display a forecast |
| Shared services | Python · SQLAlchemy | Weather provider, SSCI, Redis cache, request history |

<p align="center">
  <img src="https://raw.githubusercontent.com/Weatherender-foundation/Weatherender/main/docs/architecture.svg" alt="Weatherender architecture diagram" width="900">
</p>

## Service topology

| Where | Service | Process | Routes |
| --- | --- | --- | --- |
| Local Compose · `:5001` | `web` | Gunicorn + Flask (`gevent`) | Dashboard, v1, `/health`, `/metrics`, `/apidocs`, `/api/ping` |
| Local Compose · `:8001` | `api` | Uvicorn + FastAPI; Flask mounted via WSGI | Everything on `:5001`, plus v2 and `/v2/docs` |
| Production · Render `$PORT` | Combined API image | Uvicorn · 4 workers | Same combined route set as local `:8001` |

The local Flask-only process is useful for developing and testing v1 independently. The combined API process is the production-shaped configuration and the image published to GHCR.

## Request lifecycle

### Weather API v1 · Flask

`GET /api/weather?city=Berlin`

1. Flask validates `city` with Marshmallow (1–100 characters).
2. `WeatherService` checks Redis and, on a cache miss, requests WeatherAPI.
3. Weatherender classifies the conditions with the SSCI algorithm.
4. The handler records the request outcome in PostgreSQL and returns JSON.

The v1 handler also records validation failures. Requests rejected by rate limiting do not reach the handler.

### Weather API v2 · FastAPI

`GET /api/v2/weather?city=Berlin`

1. FastAPI validates and trims `city` with Pydantic v2.
2. `AsyncWeatherService` checks Redis and, on a cache miss, requests WeatherAPI with `httpx`.
3. Weatherender classifies current conditions and forecast days with SSCI.
4. The handler records a successful response or upstream error using an async SQLAlchemy session and returns the response.

Requests rejected during FastAPI validation or rate limiting do not reach the handler or create a request-history row.

Both versions request a three-day WeatherAPI forecast. Transient network and upstream server errors are retried with exponential backoff; when Redis is unavailable, the request proceeds to the upstream provider instead.

### Web dashboard and CLI

- **Dashboard:** Flask uses the same synchronous service and cache as API v1. Interactive weather lookups are recorded; lightweight monitor requests and early returns that do not perform a lookup are not.
- **CLI:** The `weatherender` console command prompts for a city and uses the shared weather service. Running it requires a WeatherAPI key and a reachable PostgreSQL database for request logging.

## Components

| Component | Location | Role |
| --- | --- | --- |
| Flask application | `src/weatherender/WEB/` | Dashboard, v1 routes, health checks, metrics, and Swagger UI |
| FastAPI application | `src/weatherender/API/` | Async v2 routes, schemas, cache, database, and WSGI mount |
| CLI | `src/weatherender/CLI/` | Installable `weatherender` command |
| Shared services | `src/weatherender/services.py` · `API/async_services.py` | Sync and async WeatherAPI clients with retries |
| Snow classification | `src/weatherender/snow.py` | Shared rule-based SSCI classifier |
| Persistence | `src/weatherender/models.py` · `API/async_db.py` | SQLAlchemy sync/async sessions and request history |
| Cache | `src/weatherender/cache.py` · `API/async_cache.py` | Redis sync/async clients and weather-response caching |
| Schema migrations | `alembic/` | PostgreSQL schema versioning |
| Tests and load tests | `tests/` · `load_tests/` | pytest coverage and k6 scenarios |

## Data and operations

### PostgreSQL

SQLAlchemy stores weather request history in the `weather_requests` table. Alembic manages schema migrations. Both sync and async engines are created lazily and use configured connection pools.

The scheduled cleanup removes request records older than 30 days and runs every seven days. An atomic lock file ensures that only one worker starts the scheduler in a container.

### Redis

Weather responses use a key based on the normalized city name and are cached for `REDIS_TTL` seconds (300 seconds by default). A Redis connection failure does not by itself fail the weather request: the service falls back to fetching fresh data from WeatherAPI.

### Rate limits

Flask-Limiter protects the dashboard and selected v1 routes; SlowAPI protects `/api/v2/weather`. Each limiter uses in-memory storage, so counters are per worker rather than globally shared. The configured weather endpoint limit is 25 requests per minute per IP per worker.

### Health and observability

| Route | Purpose |
| --- | --- |
| `/health` | Flask readiness check that verifies PostgreSQL connectivity |
| `/api/v2/health` | FastAPI readiness check that verifies async PostgreSQL connectivity |
| `/api/ping` | Lightweight liveness check; does not open a database session |
| `/metrics` | Prometheus metrics from the Flask application |

Application logs use structured JSON. Flask also applies security headers, limits request-body size, and checks for a `User-Agent` header (with health-route exceptions).

## Technology choices

| Area | Technologies |
| --- | --- |
| Language | Python 3.13+ |
| Web | Flask · FastAPI · Uvicorn · Gunicorn |
| Async I/O | `httpx` · `redis.asyncio` · `asyncpg` |
| Data | PostgreSQL · SQLAlchemy · Alembic |
| Validation and API docs | Marshmallow · Pydantic v2 · OpenAPI · Swagger UI |
| Resilience and protection | Tenacity · Flask-Limiter · SlowAPI · Flask-Talisman |
| Packaging and delivery | Docker · Docker Compose · PyPI · GHCR · GitHub Actions |
| Quality and performance | pytest · Ruff · Mypy · k6 |

Gunicorn's gevent bootstrap and `psycogreen` are used by the local Flask-only service. They are not the worker configuration for production: the combined production container runs Uvicorn, and its WSGI bridge uses standard thread-pool behavior.

## Repository map

```text
src/weatherender/
├── WEB/       Flask dashboard and synchronous API v1
├── API/       FastAPI v2, async services, and mounted Flask app
├── CLI/       Installable command-line entry point
├── services.py
├── cache.py
├── models.py
├── schemas.py
├── snow.py
└── config.py

alembic/       PostgreSQL migrations
tests/         pytest suite
load_tests/   k6 smoke, load, stress, and spike scripts
docs/          Project reference documentation and architecture diagram
```

## Related pages

- [[Quick Start & Installation|Quick-Start-and-Installation]] — run the services locally
- [[API Reference|API-Reference]] — endpoints, validation, and response formats
- [[SSCI Snow Algorithm|SSCI-Algorithm]] — snow-condition inputs and classification rules
- [[Deployment & Operations|Deployment-and-Operations]] — production services and deployment details
- [[Performance & Benchmarks|Performance-and-Benchmarks]] — k6 methodology and historical results
