<p align="center">
  <img src="https://avatars.githubusercontent.com/u/323290598?s=60&v=4" width="140" alt="Weatherender Foundation">
</p>

## 🌦 Welcome to Weatherender

1. **Try the live deployment**
   * Open the web dashboard at **[Weatherender](https://weather-7icc.onrender.com/)**.
   * Explore the interactive API docs: **[FastAPI v2 Swagger](https://weather-7icc.onrender.com/v2/docs)** or **[Flask v1 Swagger](https://weather-7icc.onrender.com/apidocs)**.
2. **Run it locally or install the CLI**
   * Check the **[[Quick Start & Installation|Quick-Start-and-Installation]]** guide for Docker Compose and `pip install weatherender`.
3. **Understand the snow algorithm**
   * Read how **[[SSCI Snow Algorithm|SSCI-Algorithm]]** classifies snow quality (*Dry champagne powder!*, *Ice crust*, *Spring slush*, *Wind slab*).

If you find this project useful, consider starring the repository or sponsoring **[@LyapinAlexey](https://github.com/LyapinAlexey)** ❤️.

## 🛠 Architecture & API

Weatherender runs a dual-stack Python backend (Flask v1 + FastAPI v2 mounted via `WSGIMiddleware`) backed by PostgreSQL and Redis:

1. **[[Architecture & Tech Stack|Architecture-and-Tech-Stack]]** — system components, request lifecycles, and single-image production layout.
2. **[[API Reference|API-Reference]]** — `/api/v2/weather` & `/api/weather` specs, Pydantic v2 / Marshmallow schemas, and `25 req/min` rate limits.
3. **[[Deployment & Operations|Deployment-and-Operations]]** — Render + Supabase + Upstash setup, manual Alembic migrations, and cold-start mitigation.

## 🚀 Engineering & Benchmarks

1. **[[Performance & Benchmarks|Performance-and-Benchmarks]]** — `k6` load, stress, and spike testing results across sync `gevent` and async FastAPI stacks.
2. **[[Engineering Post-Mortems|Engineering-Post-Mortems]]** — root-cause analyses of real production incidents (`HEAD` DB pollution, `flask-limiter` blueprint mismatch, PyPI `2.0.0` packaging).
3. **[[Troubleshooting & FAQ|Troubleshooting-and-FAQ]]** — fixes for common Docker, Alembic, Redis, and free-tier demo issues.

## 🤝 Contributing

Check the rest of the wiki in the sidebar or see **[[Contributing & Releases|Contributing-and-Releases]]** for branch workflows, Conventional Commits, and release automation.