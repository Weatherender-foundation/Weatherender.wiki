<p align="center">
  <img src="https://avatars.githubusercontent.com/u/323290598?s=100&v=4" width="100" alt="Weatherender Foundation">
</p>

<h1 align="center">Weatherender</h1>

<p align="center">
  Weather insights for the mountains — with a special focus on snow conditions.
</p>

<p align="center">
  <a href="https://weather-7icc.onrender.com/">Live demo</a> ·
  <a href="https://github.com/Weatherender-foundation/Weatherender">Source code</a> ·
  <a href="https://pypi.org/project/weatherender/">PyPI package</a>
</p>

## Explore Weatherender

Weatherender combines a web dashboard, a command-line tool, and two JSON API generations in one Python project. It retrieves weather forecasts, estimates snow-surface conditions, caches provider responses, and stores request records in PostgreSQL.

Start here:

- **New to the project?** Follow [[Quick Start & Installation|Quick-Start-and-Installation]] to launch the stack with Docker Compose or install the CLI.
- **Want the big picture?** See [[Architecture & Tech Stack|Architecture-and-Tech-Stack]] for the service layout and how Flask and FastAPI fit together.
- **Building an integration?** Use the [[API Reference|API-Reference]] for endpoints, request parameters, and response behavior.
- **Curious about snow labels?** Read [[SSCI Snow Algorithm|SSCI-Algorithm]] to learn how weather inputs map to snow-condition categories.

## Try the live demo

- [Weather dashboard](https://weather-7icc.onrender.com/)
- [FastAPI v2 — Swagger UI](https://weather-7icc.onrender.com/v2/docs) · [ReDoc](https://weather-7icc.onrender.com/v2/redoc)
- [Flask API v1 — Swagger UI](https://weather-7icc.onrender.com/apidocs)

The demo runs on free-tier services, so its first response can be delayed by a cold start. Availability and database state may also vary; see [[Troubleshooting & FAQ|Troubleshooting-and-FAQ]] before reporting a local setup issue.

## Inside the project

| Topic | What you'll find |
| --- | --- |
| [Architecture & Tech Stack](https://github.com/Weatherender-foundation/Weatherender/wiki/Architecture-and-Tech-Stack) | Flask web and v1 API, FastAPI v2, shared services, PostgreSQL, Redis, and deployment layout |
| [API Reference](https://github.com/Weatherender-foundation/Weatherender/wiki/API-Reference) | Endpoint reference, validation, caching, rate limits, and error responses |
| [Deployment & Operations](https://github.com/Weatherender-foundation/Weatherender/wiki/Deployment-and-Operations) | Production topology, configuration, migrations, and operational notes |
| [SSCI Snow Algorithm](https://github.com/Weatherender-foundation/Weatherender/wiki/SSCI-Algorithm) | Snow-condition inputs, categories, and algorithm overview |
| [Performance & Benchmarks](https://github.com/Weatherender-foundation/Weatherender/wiki/Performance-and-Benchmarks) | k6 test strategy, environments, and recorded results |
| [Engineering Post-Mortems](https://github.com/Weatherender-foundation/Weatherender/wiki/Engineering-Post-Mortems) | Engineering incidents, fixes, and lessons learned |
| [Troubleshooting & FAQ](https://github.com/Weatherender-foundation/Weatherender/wiki/Troubleshooting-and-FAQ) | Common local-development and demo questions |
| [Contributing & Releases](https://github.com/Weatherender-foundation/Weatherender/wiki/Contributing-and-Releases) | Contribution workflow, quality checks, and release process |

## Project links

- [GitHub repository](https://github.com/Weatherender-foundation/Weatherender)
- [Open an issue](https://github.com/Weatherender-foundation/Weatherender/issues)
- [PyPI: `weatherender`](https://pypi.org/project/weatherender/)
- [GitHub Container Registry image](https://github.com/Weatherender-foundation/Weatherender/pkgs/container/weatherender-api)
- [License: GNU AGPL v3.0](https://github.com/Weatherender-foundation/Weatherender/blob/main/LICENSE)

Weatherender is maintained by [Alexey Lyapin](https://github.com/LyapinAlexey). If you find the project useful, consider starring the repository.
