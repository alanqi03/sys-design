---
title: Cheatsheet
description: An interview-ready guide to choosing and explaining common components on a system-design whiteboard.
---

# Cheatsheet

Use this as a menu of common boxes for a system-design whiteboard. Draw a
component only when it solves a stated requirement, label important data flows,
and explain the trade-off it introduces. A diagram with fewer justified boxes
is stronger than one filled with technology names.

## A Typical Interview Flow

Start with the shortest path that satisfies the functional requirements, then
add supporting components when a scale, latency, durability, or workflow
requirement justifies them.

```{mermaid}
flowchart LR
  client[Client] --> gateway[Load balancer or API gateway]
  gateway --> service[Application services]
  service <--> cache[(Cache)]
  service --> database[(Database)]
  service --> objects[(Object storage)]
  service --> queue[[Queue]]
  queue --> workers[Worker pool]
  service --> stream[(Event stream)]
  stream --> processor[Stream processor]
  processor --> search[(Search or read model)]
```

This is a prompt, not a required architecture. Begin with the client,
application service, and source of truth. Add a load balancer or gateway when
there are multiple services or instances, then add each remaining box only when
you can state the problem it solves.

## Core Components

These are the first components to consider for an ordinary request-response
system.

### Client

- **Examples:** Web browser, iOS or Android app, another backend service, or an
  IoT device.
- **When to use it:** Every design has a caller. Identify it first because its
  network, trust level, update cycle, and interaction pattern shape the API.
- **Pros:** Can cache data, validate input, retry safe requests, and perform work
  near the user.
- **Cons:** It is untrusted, versions update slowly, networks disconnect, and
  retries can duplicate non-idempotent operations.
- **Important features to know:** Authentication tokens, request IDs,
  idempotency keys, pagination, exponential backoff with jitter, and local or
  HTTP caching.

### Load Balancer

- **Examples:** AWS ALB or NLB, NGINX, HAProxy, and Envoy.
- **When to use it:** Add one when traffic must be spread across multiple
  interchangeable service instances or failed instances must be removed from
  rotation.
- **Pros:** Enables horizontal scaling, health-based routing, failover, and
  rolling deployments.
- **Cons:** Adds a network hop and configuration surface; sticky sessions can
  create uneven load and make failover harder.
- **Important features to know:** L4 versus L7 routing, health checks,
  round-robin or least-connections algorithms, TLS termination, connection
  draining, and optional session affinity.

### API Gateway

- **Examples:** AWS API Gateway, Kong, Apigee, and Envoy Gateway.
- **When to use it:** Add one when many APIs need a shared public entry point
  for authentication, validation, quotas, routing, or protocol translation.
- **Pros:** Centralizes cross-cutting edge policies and hides the internal
  service layout from clients.
- **Cons:** Can become a bottleneck or shared blast radius, adds latency, and
  may accumulate business logic or vendor-specific configuration.
- **Important features to know:** Request validation, middleware, routing,
  protocol translation, response transformation, caching, rate limiting, and
  authentication.

### Application Service

- **Examples:** Amazon ECS on Fargate (AWS-managed) or Kubernetes (open-source).
  Both run your application service; they are deployment platforms, not the
  business-logic service itself.
- **When to use it:** Use a service to own business logic and APIs. Split it
  into additional services only when ownership, scaling, deployment, or failure
  boundaries justify the extra network calls.
- **Pros:** Encapsulates business logic and scales horizontally when instances
  are interchangeable and request state lives elsewhere.
- **Cons:** More instances do not fix a shared database bottleneck, and every
  extra service call adds latency and another failure mode.
- **Important features to know:** REST, gRPC, or GraphQL APIs; connection pools;
  deadlines; idempotency; graceful shutdown; health checks; and autoscaling.

### Database

- **Examples:** PostgreSQL or MySQL for relational data, DynamoDB for managed
  key-value access, Cassandra for distributed writes, and MongoDB for documents.
- **When to use it:** Use a relational database by default when transactions,
  relationships, and flexible queries matter. Choose a specialized NoSQL model
  when known access patterns or distributed scale justify its trade-offs.
- **Pros:** Makes state durable and queryable. Relational databases provide rich
  queries and ACID transactions; distributed NoSQL systems can scale specific
  access patterns horizontally.
- **Cons:** A relational primary can become a write bottleneck, while NoSQL
  systems often trade away joins, flexible queries, or strong multi-record
  transactions. Poor indexes or partition keys hurt either model.
- **Important features to know:** Schema and access patterns, indexes, ACID
  transactions, isolation levels, replication, consistency choices, backups,
  partition keys, read replicas, and sharding.

## Supporting Components

Add these in roughly this order of consideration: first improve the main read
and write paths, then introduce specialized asynchronous or operational
components. Each pair below is an interview-friendly choice between an
AWS-managed service and a self-managed open-source option; they are not always
feature-for-feature equivalents.

### Cache

- **Examples:** Amazon ElastiCache (AWS-managed) or Redis 8 (open-source).
- **When to use it:** Add a cache when repeated reads or expensive computations
  dominate latency or database load and the product can define acceptable
  staleness and invalidation behavior.
- **Pros:** Provides very fast reads, protects the source of truth, and absorbs
  repeated access to hot data.
- **Cons:** Invalidation and staleness are hard; misses, stampedes, evictions,
  and hot keys can overload the database or one cache node.
- **Important features to know:** Cache-aside, write-through, write-behind,
  TTLs, eviction policies, replication, sharding, request coalescing, and an
  explicit consistency expectation.

### Queue

- **Examples:** Amazon SQS (AWS-managed) or RabbitMQ (open-source).
- **When to use it:** Use a durable queue to move slow or expensive tasks—such
  as precomputing feeds, generating reports, or processing media—out of the
  request path. It also fits bursty traffic, retryable work, and cases where
  producers and workers must scale independently.
- **Pros:** Buffers bursts, isolates failures, and lets slow or retryable work
  complete outside the request path.
- **Cons:** Completion becomes eventual, backlogs need monitoring, and
  at-least-once delivery means a task may run more than once.
- **Important features to know:** Competing consumers, acknowledgement or
  visibility timeout, bounded retries, dead-letter queues, backpressure,
  idempotent workers, and ordering scope.

### Worker Pool

- **Examples:** Amazon ECS on Fargate (AWS-managed) or Kubernetes
  Deployments/Jobs (open-source).
- **When to use it:** Add workers to execute queued tasks, CPU-heavy jobs, batch
  work, or slow external calls without tying up API request capacity. For an
  agent that writes files or runs code, give each job an isolated, disposable
  workspace instead of sharing the API server's filesystem.
- **Pros:** Moves slow work off the request path, processes jobs in parallel,
  and scales independently from API servers.
- **Cons:** Retries can repeat side effects, poison tasks can block progress,
  and excessive concurrency can overload downstream systems. Sandboxed jobs
  also cost more to start and operate than ordinary shared workers.
- **Important features to know:** Idempotent handlers, concurrency limits,
  leases or heartbeats, timeouts, retry backoff, dead-letter handling,
  autoscaling on queue age or depth, and graceful shutdown. For agentic work,
  distinguish a worker process from its execution environment: use a container
  with a temporary filesystem for trusted jobs, or a stronger VM/microVM
  sandbox for untrusted code; limit filesystem, network, and credentials, then
  persist needed outputs to object storage before destroying the workspace.

### Scheduler / Watcher

- **Examples:** Amazon EventBridge Scheduler (AWS-managed) or Kubernetes
  CronJob (open-source).
- **When to use it:** Use a scheduler for work that starts at a particular time
  or interval, such as daily digests, cleanup, and expiring records. Use a
  watcher or background process to continuously detect changes, poll an external
  system, or reconcile state that events may have missed.
- **Pros:** Keeps recurring and maintenance work out of the request path, and a
  reconciliation loop can repair drift or recover from missed events.
- **Cons:** Polling adds delay and load; overlapping or duplicate runs can repeat
  side effects, while a stopped watcher can silently leave work undone.
- **Important features to know:** Idempotency, a distributed lock or lease when
  only one instance may run, overlap and concurrency controls, checkpoints or
  cursors, retry backoff with jitter, run history, time zones, and alerts for
  missed or failed runs.

### Object Storage

- **Examples:** Amazon S3 (AWS-managed) or Ceph Object Gateway (open-source).
- **When to use it:** Use object storage for images, video, documents, backups,
  exports, or other large immutable blobs that do not belong in database rows.
- **Pros:** Stores very large blobs cheaply with high durability and massive
  scale, without sending file bytes through application servers.
- **Cons:** Has higher per-operation latency than memory or local disk and is
  not designed for relational queries or frequent in-place updates.
- **Important features to know:** Presigned URLs, multipart upload, range
  requests, checksums, versioning, lifecycle and retention policies, event
  notifications, and CDN integration.

### CDN

- **Examples:** Amazon CloudFront (AWS-managed) or Varnish Cache (open-source
  caching proxy; you must deploy it at edge locations to approximate a CDN).
- **When to use it:** Add a CDN when static or cacheable content is requested by
  geographically distributed users or origin bandwidth and latency are high.
- **Pros:** Serves content near users, lowers latency, and removes bandwidth and
  read traffic from the origin.
- **Cons:** Invalidation is difficult, content can be stale, and personalized or
  private responses require careful cache keys and access controls.
- **Important features to know:** Edge locations, TTLs, cache keys, purge or
  invalidation, origin shielding, signed URLs, and stale-while-revalidate.

### Search Index

- **Examples:** Amazon OpenSearch Service (AWS-managed) or OpenSearch
  (open-source).
- **When to use it:** Add a dedicated index when users need relevance-ranked
  text search, autocomplete, faceting, or complex filtering that the primary
  database cannot serve efficiently.
- **Pros:** Supports fast full-text search, relevance ranking, filtering,
  autocomplete, and aggregations.
- **Cons:** Usually holds a derived, eventually consistent copy; reindexing is
  expensive, and mapping or shard mistakes can cause operational trouble.
- **Important features to know:** Inverted indexes, analyzers and tokenizers,
  mappings, relevance scoring, shards and replicas, refresh intervals, aliases,
  and a CDC or outbox indexing pipeline.

### Pub/Sub

- **Examples:** Amazon SNS (AWS-managed) or NATS (open-source).
- **When to use it:** Use pub/sub to refresh or invalidate caches and to push
  live updates such as chat messages, clicks, sensor readings, or stock prices
  to many listeners. Choose a durable stream when consumers also need history
  and replay.
- **Pros:** Decouples publishers from subscribers and makes adding new consumers
  easier.
- **Cons:** Delivery and durability vary by product. Ephemeral systems can lose
  messages while subscribers are disconnected, and slow subscribers need an
  explicit buffering strategy.
- **Important features to know:** Topics, subscriptions, fan-out, filtering,
  retention, replay, delivery guarantees, and whether each subscriber gets its
  own durable backlog. Pub/sub is a pattern, not automatically a durable queue.

### Streaming Platform

- **Examples:** Amazon Kinesis Data Streams (AWS-managed) or Apache Kafka
  (open-source).
- **When to use it:** Use a stream when events must be retained and replayed,
  several consumer groups need independent history, or high-throughput ordered
  processing is required.
- **Pros:** Retains an ordered event log that consumers can read independently,
  replay, and process at high throughput.
- **Cons:** Ordering is normally limited to a partition, consumers see data
  asynchronously, and partitioning, schema evolution, lag, and retention need
  active management.
- **Important features to know:** Topics, partitions, offsets, consumer groups,
  retention, replication, partition keys, schema registry, replay, and
  at-least-once versus exactly-once processing boundaries.

### Stream Processor

- **Examples:** Amazon Managed Service for Apache Flink (AWS-managed) or Apache
  Flink (open-source).
- **When to use it:** Add one when an event stream must continuously produce
  windows, joins, alerts, aggregates, or materialized read models.
- **Pros:** Builds derived results incrementally instead of recalculating them
  on every request.
- **Cons:** Late or out-of-order events, replay, state growth, and correctness
  during failures make processing more complex than a stateless consumer.
- **Important features to know:** Event time versus processing time, windows,
  watermarks, state and checkpoints, partitioning, delivery semantics, and
  backfills.

### Real-Time Connection Layer

- **Examples:** Amazon API Gateway WebSocket APIs (AWS-managed) or Socket.IO
  (open-source, self-hosted).
- **When to use it:** Use SSE for one-way server updates, WebSockets for
  bidirectional low-latency commands, and WebRTC for peer-to-peer audio, video,
  or data.
- **Pros:** Pushes updates immediately instead of making every client poll and
  can support interactive bidirectional communication.
- **Cons:** Long-lived connections consume resources, disconnect frequently,
  and require routing, backpressure, authentication refresh, and reconnection
  logic.
- **Important features to know:** Connection registry, heartbeats, reconnect and
  resume, per-connection buffers, presence, fan-out through pub/sub, and the
  differences among SSE, WebSockets, and WebRTC.

### Workflow Engine

- **Examples:** AWS Step Functions (AWS-managed) or Temporal (open-source).
- **When to use it:** Use a workflow engine for long-running, multi-step
  processes that must survive crashes, wait on timers or callbacks, and recover
  with retries or compensating actions.
- **Pros:** Durably tracks progress and provides retries, timeouts, waiting, and
  recovery without keeping one service process alive.
- **Cons:** Adds another platform and programming model, while workflow history,
  long retention, and high-volume tiny steps can increase cost.
- **Important features to know:** Durable execution, activity retries, timers,
  saga compensations, idempotent activities, workflow versioning, and human or
  external callbacks.

### Observability

- **Examples:** Amazon CloudWatch (AWS-managed) or the Prometheus/Grafana stack
  (open-source).
- **When to use it:** Instrument every production component; emphasize it on the
  whiteboard when availability, latency, incident detection, or capacity
  planning is an explicit requirement.
- **Pros:** Reveals bottlenecks and failures, supports alerting, and provides the
  evidence needed to evaluate latency and availability requirements.
- **Cons:** High-cardinality telemetry and long retention can be expensive;
  noisy alerts and unstructured logs hide important signals.
- **Important features to know:** Metrics, logs, distributed traces, correlation
  IDs, RED signals—rate, errors, duration—queue age, saturation, dashboards,
  SLOs, and actionable alerts.

## Examples

### Notification Systems

Say you need to send a campaign email to 100,000 users.

- Use **at-least-once delivery with best-effort deduplication** for send jobs.
  The queue can redeliver a job after a worker crashes or times out, so the
  same notification may be attempted again.
- Put campaigns on a **durable queue**. The API can confirm it accepted the
  campaign while workers prepare and send notifications in the background.
- Give every notification a **status** such as `pending`, `sent`, or `failed`
  and an **idempotency key**. Use one key per campaign, recipient, and channel.
  Reuse it on retries so workers can skip recorded sends. Pass the same key
  to the delivery provider if it supports deduplication.
- Use a **transactional outbox**. Saving campaign data and publishing a queue
  job are separate operations, and a crash between them can leave a campaign
  with no job. Save the campaign and an outbox job record in one database
  transaction. A separate process reads the outbox and retries publishing the
  job to the queue as needed.

```text
API → Database (campaign + outbox job) → Outbox relay → Queue → Workers
```

See the [transactional outbox guide](./database/change-data-capture-outbox.md)
for the database side of this flow.

## Final Whiteboard Check

- Can you explain which requirement justifies every box?
- Is the source of truth obvious?
- Are synchronous and asynchronous arrows distinguishable?
- Where can data be stale, duplicated, reordered, or lost?
- What happens when each dependency is slow or unavailable?
- Which component reaches its capacity limit first, and how does it scale?
