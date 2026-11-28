# Distributed Ticketing System

A solo engineering project exploring how to reserve scarce seats under concurrent requests. The application combines short-lived Redis holds with PostgreSQL confirmation transactions, then sends notification work to RabbitMQ.

The customer interface supports event browsing, seat selection, grouped reservations, and **simulated payment confirmation**. There is no real payment provider or theatre integration. The previous AWS EC2 deployment is intentionally stopped; use the local Docker setup below.

## Start with the engineering evidence

- [Booking request handlers](services/booking-service/src/routes/bookings.ts): reservation, confirmation, compensation, and repeated-confirmation behavior.
- [Redis Lua operations](services/booking-service/src/db/redis.ts): all-or-nothing group acquisition and owner-checked release.
- [Database invariant](services/booking-service/prisma/migrations/20260930000100_unique_confirmed_seat/migration.sql): at most one confirmed booking per event/seat.
- [22 integration test cases](services/booking-service/tests/booking-concurrency.test.ts): contention, expiry, authorization, group atomicity, and confirmation retries.
- [Existing CI run for `7e4291a`](https://github.com/Karan-Brar-01/distributed-ticketing-system/actions/runs/42647530980): booking concurrency job and five build jobs succeeded on November 9, 2026. This is historical CI evidence, not a new local benchmark.

## Architecture

```mermaid
flowchart LR
    Browser[Customer UI and System Lab] --> Nginx[Nginx gateway]
    Nginx --> Frontend[React and Vite frontend]
    Nginx --> Users[User service]
    Nginx --> Events[Event service: two replicas]
    Nginx --> Bookings[Booking service]
    Nginx --> NotifyHealth[Notification health endpoint]
    Users --> UsersDB[(Users PostgreSQL)]
    Events --> EventsDB[(Events PostgreSQL)]
    Events --> Redis[(Redis: catalog cache and seat holds)]
    Bookings --> Redis
    Bookings --> BookingsDB[(Bookings PostgreSQL)]
    Bookings -->|catalog validation: replica 1| Events
    Bookings -->|booking.confirmed after commit| MQ[RabbitMQ]
    MQ --> Worker[Notification worker]
    Worker --> Tickets[Simulated ticket files and email logs]
    NotifyHealth --- Worker
```

The [Compose file](docker-compose.yml) currently defines **12 containers**: three PostgreSQL databases, Redis, RabbitMQ, one user service, two event replicas, one booking service, one notification service, a frontend, and Nginx. A historical deployment reported 10 containers; that count does not describe this checkout.

- **User service:** registration/login and JWT authentication, with its own user database.
- **Event service:** catalog reads, administrator-only event creation, theatre seat metadata, and Redis caching.
- **Booking service:** validates catalog/seat input, acquires holds, stores booking groups, and confirms them transactionally.
- **Notification service:** consumes events and writes text stand-ins for PDF tickets plus simulated email logs. It does not deliver email or generate production PDF tickets.
- **Nginx:** forwards API prefixes and serves the frontend through its upstream. Only the event API has two configured replicas; this is not a multi-host deployment.

## Reservation and request lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Booking service
    participant E as Event service
    participant R as Redis
    participant P as PostgreSQL
    participant Q as RabbitMQ
    C->>B: POST /api/bookings/reserve
    B->>E: Validate event, range, blocked rows, pricing
    B->>P: Check already-confirmed seats
    B->>R: Lua: acquire every seat with token and TTL
    alt A seat is already held
        B-->>C: 409; no new partial group
    else All holds acquired
        B->>P: Transaction: expire stale holds and insert group
        alt Database transaction fails
            B->>R: Release only keys owned by this token
            B-->>C: Error
        else Group persisted
            B-->>C: 201: reservation, hold_token, TTL
            C->>B: POST /api/bookings/confirm
            B->>R: Verify ownership of every hold
            B->>P: FOR UPDATE; validate and confirm entire group
            B->>R: Owner-checked release after commit
            B->>Q: Publish one event per confirmed seat
            B-->>C: Simulated payment success
        end
    end
```

Public API routes used by the UI:

- `POST /api/auth/register`, `POST /api/auth/login`: issue credentials for authenticated requests.
- `GET /api/events`, `GET /api/events/:id`: cached catalog reads.
- `POST /api/events`: create an event; administrator JWT required.
- `GET /api/bookings/events/:eventId/seats`: current `available`, `held`, `booked`, or `blocked` state, with optional ownership information from a JWT.
- `POST /api/bookings/reserve`: bearer JWT; body contains `event_id` and exactly one of `seat_number` or `seat_numbers`.
- `POST /api/bookings/confirm`: bearer JWT; body contains `hold_token` and exactly one of `booking_id` or `reservation_id`.
- `GET /api/bookings/mine`: authenticated user's booking history.

Example request shapes, using identifiers returned by the application:

```json
{"event_id":"<event-id>","seat_numbers":[1,2,3]}
```

```json
{"reservation_id":"<reservation-id>","hold_token":"<returned-hold-token>"}
```

The server owns seat prices, VIP row classification, and blocked-row rules. A reservation returns booking IDs, seat metadata, a common hold token, and a countdown. The default hold lasts **600 seconds**, configurable through `SEAT_HOLD_TTL_SECONDS`.

## How concurrency is controlled

```mermaid
flowchart TD
    Input[Validated seat group] --> Check[Reject already-confirmed seats]
    Check --> Lua{Lua: are all keys absent?}
    Lua -->|No| Reject[409 conflict]
    Lua -->|Yes| Holds[Set all keys with one ownership token and TTL]
    Holds --> Rows[Create held rows in PostgreSQL transaction]
    Rows --> Confirm[Confirm: verify JWT owner and every Redis token]
    Confirm --> Lock[SELECT FOR UPDATE ordered by seat number]
    Lock --> Update[Validate group and update all rows to confirmed]
    Update --> Unique[Partial unique index on confirmed event and seat]
    Unique --> Commit[Commit]
    Commit --> Release[Release owned Redis holds]
    Release --> Publish[Publish notification events]
```

Redis acquisition checks every key and writes every hold in **one Lua evaluation**. If any key exists, the script writes nothing. Release compares the stored token before deleting; an old caller cannot delete a replacement owner's hold. The current design assumes one Redis instance; its multi-key layout is not prepared for Redis Cluster hash-slot constraints.

PostgreSQL stores a row per seat and groups rows with `reservation_id`. Confirmation locks relevant held/confirmed rows in seat order, rejects a competing confirmed booking, and updates the complete group in one transaction. The partial unique index is the final invariant even if an application-side check races. Historical expired/cancelled/held rows may coexist with a confirmed row.

**Idempotency is scoped to a completed confirmation.** A subsequent request by the owner returns the already-confirmed reservation without publishing again. The integration suite covers sequential repeated single-seat and group confirmations. Simultaneous duplicate confirmation requests can still receive a conflict; there is no general idempotency-key service and no exactly-once message-delivery guarantee.

## Messaging, cache, and load balancing

The [publisher](services/booking-service/src/db/rabbitmq.ts) emits persistent messages to the durable topic exchange `booking_events`, routing key `booking.confirmed`. The [consumer](services/notification-service/src/consumer.ts) acknowledges successful processing and uses a retry queue with a default **5-second TTL**. Failed deliveries return through the exchange; `x-death` counts bound retries at **3**, after which the consumer publishes to a dead-letter queue. Queue/exchange names and retry settings are configurable.

These are ordinary AMQP channels, without publisher confirms. The database commit, Redis release, and publish are separate operations: a failure after commit can leave a confirmed booking without a notification. Retrying an already-confirmed booking does not repair that missing event. Consumer side effects are not fully deduplicated; dead-letter republishing also lacks publisher confirmation.

Event catalog reads use a **60-second Redis cache** and expose `X-Cache`. Event creation invalidates relevant cache entries. Nginx round-robins external event requests between two replicas and exposes routing/instance headers. Booking catalog validation targets `event-service-1` directly, so it does not benefit from the event upstream's balancing. Catalog `available_seats` is not transactionally decremented by booking confirmation; use the booking seat-map endpoint for live seat state.

## Run locally

Prerequisites: Docker Engine/Desktop with Compose. Node.js 20+ is needed only for running service checks directly.

```bash
cp .env.example .env
# Set local credentials and a JWT secret in .env; do not commit the file.
docker compose up --build -d
docker compose ps
```

Open `http://localhost` for the customer flow and `http://localhost/lab` for cache, replica, and seat-contention experiments. SQL initialization lives in `init-sql`; the booking container applies Prisma migrations on startup. Register a local user through the UI. The seed SQL defines local demo accounts; do not reuse those credentials in a public deployment.

Configuration is documented by [.env.example](.env.example) and Compose. Key names include `JWT_SECRET`, `JWT_EXPIRES_IN`, `USERS_DB_NAME`, `USERS_DB_USER`, `USERS_DB_PASSWORD`, corresponding `EVENTS_DB_*` and `BOOKINGS_DB_*` settings, `REDIS_URL`, `SEAT_HOLD_TTL_SECONDS`, `RABBITMQ_URL`, `RABBITMQ_EXCHANGE`, `RABBITMQ_ROUTING_KEY`, `RABBITMQ_QUEUE`, and `RABBITMQ_RETRY_*` / `RABBITMQ_DEAD_LETTER_*` settings. The booking code consumes the seconds setting, not the legacy `SEAT_HOLD_TTL_MS` entry.

Compose publishes local database, Redis, and RabbitMQ ports as well as HTTP port 80. This is a development topology, not a hardened public deployment recipe. Stop it with `docker compose down` when finished; named volumes retain data.

## Tests and experiments

The Vitest/Supertest suite uses **real PostgreSQL and Redis**, with an injected catalog reader and mocked notification publisher. It is not an end-to-end RabbitMQ test. Before each test it deletes booking rows and flushes the selected Redis database: use disposable, dedicated test services only.

After installing dependencies with `npm ci` in `services/booking-service`, configure `DATABASE_URL` and `TEST_DATABASE_URL` to the same disposable booking database, and `TEST_REDIS_URL` to a disposable Redis instance. Then run:

```bash
cd services/booking-service
npm run prisma:generate
npm run prisma:migrate:deploy
npm test
```

The [CI workflow](.github/workflows/ci.yml) provides a complete example with disposable service containers. Tests cover a **20-user race for one seat with exactly one successful hold**, concurrent different-seat requests, overlapping groups, database-failure compensation, expired/wrong tokens, ownership, repeated confirmation, and the unique confirmed-seat constraint. The browser System Lab is an interactive experiment; it is not a substitute for a recorded benchmark.

On November 28, 2026, the existing successful CI run was verified. Local concurrency tests and k6 benchmarks were **not rerun**: Docker's daemon was unavailable and no k6 installation or tracked k6 workload was found.

## Historical performance: scope and missing evidence

The project author supplied these historical EC2 measurements:

- **803 requests/second**, **10.99 ms p95 latency**, **0% errors**, **100 concurrent users**.
- k6 ran on the **same host** as the deployed application.
- The deployment was reported as **10 Docker containers**.
- A separate contention experiment reported one successful reservation from 20 users competing for one seat.

The inspected tracked files and available repository history do not contain a k6 script or raw result artifact identifying the benchmark endpoint, read/write mix, duration, warm-up, EC2 instance type, CPU/RAM, dataset size, or benchmarked commit. Those details remain **unknown**. The 20-user assertion also exists in the integration tests, but that does not independently reproduce the throughput benchmark.

These figures must not be presented as booking throughput, payment throughput, internet-facing latency, or independently reproduced results. Sharing the load-generator host with the application limits interpretation. The current 12-container topology must not be substituted for the historical configuration.

## Limitations and next steps

This is a single-host portfolio system with single instances of Redis, RabbitMQ, booking service, and each database. It has no demonstrated failover, distributed tracing, real payments, theatre inventory synchronization, or production-scale load evidence. Redis ownership checks and PostgreSQL transactions are separate; hold TTLs are not fencing tokens for database writes. Expired holds are reconciled when seats are reserved again, rather than by a global expiry worker.

Future work includes a **transactional outbox**, publisher confirms, idempotent notification consumption, stronger failure/expiry tests, production access controls and TLS, and a checked-in k6 workload with raw results and hardware metadata. The outbox is **not implemented** and was not added in this documentation review.
