# Event Ticket Booking Service — Project Plan

A backend where organizers create events with ticket types, users search and book tickets, and the system guarantees a seat is never sold twice.

**Goal:** Learn by doing — Java, Spring Boot, SOLID, LLD, HLD, Databases, CI/CD — and end with a project that answers common interview questions.

**Time budget:** 2 hrs on weekdays, 4 hrs on weekends (~18 hrs/week), about 10 weeks.

## Stack

Java 17, Spring Boot, PostgreSQL 16, Spring Data JPA, Flyway, Elasticsearch, Redis (optional), Spring Security + JWT, JUnit + Mockito + Testcontainers, Docker, GitHub Actions.

## Core Flow

Search events -> select tickets -> book (payment simulation) -> confirmation -> booking history.

## Concepts This Project Covers

| Area | What you will practice |
|---|---|
| Java | OOP, records, Collections, Streams, Optional, exceptions, concurrency (`ExecutorService`, `CompletableFuture`, `@Scheduled`, `@Async`) |
| Spring Boot | IoC/DI, REST design, validation, `@ControllerAdvice`, profiles, config |
| SOLID | Layered classes, Strategy for payments, interfaces and dependency inversion |
| LLD | Strategy, Factory, Builder, Observer/events; class diagrams; package structure |
| HLD | Caching, Postgres + Elasticsearch sync, traffic spikes, idempotent APIs, scaling story |
| Database | Schema design, indexes, `EXPLAIN ANALYZE`, transactions, isolation levels, optimistic vs pessimistic locking, N+1, pagination, Flyway |
| CI/CD | Dockerfile, docker-compose, GitHub Actions, Testcontainers, secrets handling |

## Setup Done

- [x] Docker Desktop running
- [x] `docker-compose.yml` with Postgres 16 (`booking-db`, port 5432)
- [x] Container started and verified with `docker ps`

Local dev credentials (never commit real ones; move to env variables before pushing to GitHub):
- DB: `booking`, user: `booking_user`

## Steps

### Phase 1 — Foundation (Weeks 1-2)
- [ ] Create Spring Boot project (Web, Data JPA, PostgreSQL Driver, Validation, Lombok, Flyway)
- [ ] Configure `application.yml` (`ddl-auto: validate`)
- [ ] Verify DB connection: `docker exec -it booking-db psql -U booking_user -d booking`, then `\conninfo`
- [ ] Sketch schema on paper: `users`, `venues`, `events`, `ticket_types`, `bookings` (columns, PKs, FKs)
- [ ] Review schema, then write Flyway migration `V1__init_schema.sql`
- [ ] Create JPA entities
- [ ] Build CRUD APIs for events, venues, users (Controller -> Service -> Repository)
- [ ] Use DTOs and validation; add a global exception handler
- [ ] Add indexes for common queries

### Phase 2 — Booking and Concurrency (Weeks 3-4)
- [ ] Build the booking flow inside a `@Transactional` service
- [ ] Reproduce double booking with parallel requests (e.g. a test with many threads)
- [ ] Fix with optimistic locking (`@Version`)
- [ ] Fix with pessimistic locking (`SELECT ... FOR UPDATE`) and compare the two
- [ ] Learn isolation levels and note which one you rely on
- [ ] Add booking history with pagination
- [ ] Reproduce the N+1 problem, then fix it (fetch join / entity graph)
- [ ] Use `EXPLAIN ANALYZE` to make one slow query fast; write down before/after
- [ ] Apply SOLID: `PaymentGateway` interface with Strategy implementations

### Phase 3 — Search (Weeks 5-6)
- [ ] Run Elasticsearch locally
- [ ] Index events from Postgres
- [ ] Search API: by name, city, date range
- [ ] Decide and document how Postgres and Elasticsearch stay in sync
- [ ] (Optional) Cache popular events with Redis
- [ ] Add events for "booking confirmed" -> notification (Observer pattern)

### Phase 4 — CI/CD (Week 7)
- [ ] Learn Docker basics: image, container, volume, Dockerfile
- [ ] Write a Dockerfile for the Spring Boot app
- [ ] docker-compose: app + Postgres + Elasticsearch
- [ ] Integration tests with Testcontainers
- [ ] GitHub Actions: build -> test -> build image on every push
- [ ] Move secrets to environment variables

### Phase 5 — Polish and Interview Prep (Weeks 8-10)
- [ ] Spring Security with JWT
- [ ] Unit tests (JUnit, Mockito) with solid coverage on the booking logic
- [ ] Swagger/OpenAPI docs
- [ ] README with architecture diagram, setup steps, and design decisions
- [ ] Draw HLD diagram; write a "how this scales" section
- [ ] Prepare answers: concurrent bookings, query optimization, Elasticsearch vs DB search, CI/CD pipeline
- [ ] Update resume; start applying (begin around week 6-7)

## Interview Stories to Be Able to Tell

1. How did you prevent double booking? (locking, isolation levels, trade-offs)
2. How did you find and fix a slow query? (indexes, `EXPLAIN ANALYZE`)
3. What was the N+1 problem and how did you solve it?
4. Why Elasticsearch for search, and how is it kept in sync?
5. Walk me through your CI/CD pipeline.
6. How would this system handle 100x traffic?

## Useful Commands

```powershell
docker compose up -d        # start services
docker ps                   # list running containers
docker compose stop         # stop, keep data
docker compose down         # remove containers, keep volume data
docker compose down -v      # also deletes data (careful)
docker exec -it booking-db psql -U booking_user -d booking
```

## Progress Log

| Date | What I did | Notes / blockers |
|---|---|---|
| 2026-12-18 | Docker + Postgres running | Virtualization issue fixed |
