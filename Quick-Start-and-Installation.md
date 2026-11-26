# Quick Start & Installation

Get Weatherender running locally, use the published command-line tool, or pull the pre-built API image.

## Option 1: Run the full stack with Docker Compose

### Prerequisites

- Docker with the Compose plugin
- A free API key from [WeatherAPI](https://www.weatherapi.com/)

### 1. Clone the repository and create your environment file

```bash
git clone https://github.com/Weatherender-foundation/Weatherender.git
cd Weatherender
cp .env.example .env
```

Edit `.env`: set `WEATHER_API_KEY` and generate a unique `SECRET_KEY`:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

The template contains local database, Redis, test-database, and port settings. Adjust the placeholder credentials for your environment before using the stack.

### 2. Start the services

```bash
docker compose up -d
```

Compose starts PostgreSQL and Redis, runs the database migration service, and then starts the Flask and combined API services.

### 3. Open the application

| URL | Service | Includes |
| --- | --- | --- |
| [http://localhost:5001](http://localhost:5001) | Flask (`web`) | Dashboard, synchronous API v1, health check, and v1 Swagger UI |
| [http://localhost:8001](http://localhost:8001) | FastAPI + mounted Flask (`api`) | Async API v2 plus the Flask application; mirrors the production process |

Interactive API documentation:

- FastAPI v2: [Swagger UI](http://localhost:8001/v2/docs) · [ReDoc](http://localhost:8001/v2/redoc)
- Flask v1: [Swagger UI](http://localhost:8001/apidocs)

Other local ports: PostgreSQL `5432`, Redis `6379`, and the dedicated test PostgreSQL service `5433`.

To follow service startup or migration progress:

```bash
docker compose logs -f migration
docker compose ps
```

## Option 2: Install the CLI from PyPI

Weatherender requires Python 3.13 or later.

```bash
pip install weatherender
weatherender
```

The CLI prompts for a city and requests a forecast. Configure `.env` in the working environment with a WeatherAPI key, a `SECRET_KEY`, and a reachable PostgreSQL `DATABASE_URL`; the CLI records requests in the database.

## Option 3: Pull the API container image

```bash
docker pull ghcr.io/weatherender-foundation/weatherender-api:latest
```

The published image is the combined FastAPI + Flask service. To run it outside Compose, provide the required environment variables and a reachable PostgreSQL and Redis service. For production topology and configuration details, see [[Deployment & Operations|Deployment-and-Operations]].

## Running tests

Tests use a dedicated PostgreSQL database; do not point test runs at a production database. Start the Compose test database on port `5433`, configure the test database URL, apply the Alembic migrations, then run `pytest`. The main repository README includes the exact Docker-based test command and test setup.

## Next steps

- Browse the [[API Reference|API-Reference]].
- Learn how the application is assembled in [[Architecture & Tech Stack|Architecture-and-Tech-Stack]].
- Review common setup issues in [[Troubleshooting & FAQ|Troubleshooting-and-FAQ]].
