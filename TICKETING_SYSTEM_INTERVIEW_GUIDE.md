# Distributed Ticketing System — Interview Notes

Use these notes with the [README](README.md) and source code. Describe implementation evidence separately from historical measurements. This is a solo portfolio project with simulated payments and notifications; the EC2 deployment is intentionally stopped.

## What problem does it solve?

Many users can request the same scarce seat. A successful reservation needs temporary ownership, and confirmation needs a durable rule preventing two confirmed bookings for one event/seat. The design separates short-lived contention control in Redis from a PostgreSQL uniqueness invariant.

## How does a reservation work?

The booking handler validates event metadata and seats, checks for an existing confirmed booking, and invokes one Lua script for the entire requested group. That script checks every key before writing any key. One random token owns the whole group for a configurable TTL. PostgreSQL then expires stale held rows and creates the new group transactionally. A failed database write triggers an owner-checked Redis release; a process crash may leave holds until expiry.

Evidence: [booking handlers](services/booking-service/src/routes/bookings.ts), [Lua scripts](services/booking-service/src/db/redis.ts).

## What does PostgreSQL guarantee?

Confirmation locks relevant booking rows with `FOR UPDATE`, in seat order, validates the group, and updates all group rows in a transaction. A partial unique index on `(event_id, seat_number)` for `status = 'confirmed'` rejects a second confirmed row. This database invariant does not guarantee availability or timely notification delivery.

Redis ownership verification and the PostgreSQL transaction are separate operations. TTL expiry is not database fencing. Discuss this failure boundary explicitly rather than claiming a cross-system atomic transaction.

## What is idempotent?

After a confirmation has completed, an owner retry sees all rows confirmed and returns the existing result without publishing again. The tests cover sequential repeat requests. Concurrent duplicate confirmations can still conflict, and a retry does not repair a message lost after database commit. There is no general client idempotency-key store.

## How do notifications retry?

A durable topic exchange routes persistent booking events to the consumer. Failed handling is dead-lettered to a TTL retry queue, which routes back to the booking exchange. The default is a 5-second delay and three retries, followed by a dead-letter queue. Ticket files and email delivery are simulated. Ordinary AMQP channels are used, without publisher confirms or complete side-effect deduplication.

Database commit, Redis release, and publish are separate. A transactional outbox is future work, not an implemented feature. An outbox would not by itself provide exactly-once external effects; consumers still need appropriate idempotency.

## What is load-balanced and cached?

Nginx round-robins external event requests across two event-service replicas. Booking's catalog lookup targets replica 1 directly. Event list/detail responses use a 60-second Redis cache. Do not quote cache-hit/miss latency figures without a recorded experiment. Catalog `available_seats` is not the transactional booking inventory; the seat-map endpoint reads confirmed bookings and Redis holds.

## What is actually deployed in Compose?

The current file defines 12 containers: three PostgreSQL databases, Redis, RabbitMQ, user service, two event replicas, booking service, notification service, frontend, and Nginx. These are not 12 microservices. Nginx listens on HTTP port 80; TLS termination is not configured in the checked-in file.

The author's historical EC2 deployment count was 10. Keep that historical count distinct from the current topology.

## What evidence supports the concurrency claims?

The suite uses Vitest and Supertest with real PostgreSQL/Redis, an injected event catalog, and a mocked publisher. It includes a 20-user single-seat race, overlapping groups, compensation, expiry, authorization, repeated confirmation, and unique-index enforcement. Its setup deletes booking data and flushes Redis, so it must run against disposable test services.

The [November 9 CI run](https://github.com/Karan-Brar-01/distributed-ticketing-system/actions/runs/42647530980) passed the concurrency and build jobs. It was inspected on November 28; this documentation review did not rerun the local integration suite because Docker was unavailable.

## How should the benchmark be discussed?

The author reports 803 requests/second, 10.99 ms p95 latency, 0% errors, and 100 concurrent users, with k6 on the same EC2 host as the application. No tracked workload/raw result establishes the endpoint, duration, hardware specification, dataset, or benchmarked commit. Do not call this confirmed-booking throughput or an independently reproduced result.

## What would improve the system next?

Capture a versioned workload and raw measurements first. Then evaluate an outbox and publisher confirms, duplicate-safe notification handling, crash/expiry tests, access controls, TLS, and operational visibility. Redis Cluster would require deliberate multi-key slot design; changing to a cluster or adding a distributed-lock algorithm is not a drop-in guarantee of correctness.
