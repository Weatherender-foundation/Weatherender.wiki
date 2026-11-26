# Engineering Post-Mortems

Weatherender documents operational surprises as engineering lessons: reproduce the behavior, identify the mechanism, add a focused fix, and protect it with tests where practical. The repository's closed issues and changelog contain the full history; the cases below summarize several instructive examples.

## 1. Health checks should not create database writes

**Incident.** Automated `HEAD` probes were being handled through Flask's route behavior in a way that could execute work intended for a normal page request, creating unnecessary database activity.

**Resolution.** The application added explicit `HEAD` handling and an early empty response for probes, and `/api/ping` supports `GET` and `HEAD` without opening a database session. See [Issue #9](https://github.com/Weatherender-foundation/Weatherender/issues/9).

**Lesson.** Health and liveness endpoints should be deliberately lightweight, with their side effects and dependencies made explicit.

## 2. Rate-limit exemptions and blueprint endpoints

**Incident.** A blueprint-level rate-limit configuration did not behave as expected for `/api/ping`; exempting the route did not prevent the monitor from receiving `429` responses.

**Resolution.** The limiter instance was moved into a shared extensions module to avoid circular imports, initialized by the application, and limits were applied explicitly to the routes that need them. `/api/ping` remains unthrottled. See [Issue #10](https://github.com/Weatherender-foundation/Weatherender/issues/10).

**Lesson.** Verify framework-generated endpoint names and test rate-limit behavior through the actual registered routes, not only through decorator-level assumptions.

## 3. Gevent, SSL initialization, and WSGI bridge threads

**Incident.** Combining Gunicorn's gevent workers with the FastAPI application's WSGI bridge exposed worker crashes and compatibility problems in SSL initialization and thread-queue behavior.

**Resolution.** Gevent's SSL patching was moved into the Gunicorn bootstrap so it runs before application imports. The Flask application no longer patches gevent during import, allowing the WSGI bridge to retain standard Python thread behavior.

**Lesson.** Monkey-patching is process-wide: its timing and interaction with libraries that create threads matter. Keep runtime bootstrap explicit and cover integration paths, not just individual handlers.

## 4. Async connection pools and benchmark interpretation

**Incident.** Early local stress and spike runs showed high tail latency in the FastAPI path. An initial comparison also counted rate-limit responses as failures, making the results harder to interpret.

**Resolution.** The async SQLAlchemy pool was sized explicitly to match the synchronous pool's configured capacity. The k6 stress and spike scripts were also updated to accept both `200` and `429` as expected outcomes when traffic exceeds a configured limit.

**Lesson.** A benchmark must distinguish application errors from intentional back-pressure. See [[Performance & Benchmarks|Performance-and-Benchmarks]] for the methodology, caveats, and recorded results.

## Further reading

- [Closed project issues](https://github.com/Weatherender-foundation/Weatherender/issues?q=is%3Aissue+is%3Aclosed)
- [Changelog](https://github.com/Weatherender-foundation/Weatherender/blob/main/CHANGELOG.md)
- [[Architecture & Tech Stack|Architecture-and-Tech-Stack]]
- [[Performance & Benchmarks|Performance-and-Benchmarks]]
