---
title: Queues
---

# Queues

A queue holds tasks until workers are ready to perform them. It moves slow,
failure-prone, or bursty work out of the request path and lets a worker pool
process that work at a controlled rate.

```{mermaid}
flowchart LR
  producer[Producer] --> urgent[[High-priority queue]]
  producer --> standard[[Standard queue]]
  urgent --> worker1[High-priority worker]
  standard --> worker2[Standard worker 1]
  standard --> worker3[Standard worker 2]
  redis[("Redis Cache<br/>Shared token bucket")]
  worker1 -.->|Draw token| redis
  worker2 -.->|Draw token| redis
  worker3 -.->|Draw token| redis
  worker1 --> provider[Notification provider]
  worker2 --> provider
  worker3 --> provider
```

One task is normally handled by one worker. Delivery may happen more than once,
so the queue supplies acknowledgement and retry mechanics while the worker must
make repeated processing safe.

## Sharing a provider limit across worker pools

Separate queues and worker pools are common when the same job serves different
workloads. A critical notification should go out promptly, while a campaign
can send thousands of notifications in the background. Both pools call the
same provider and share its request limit.

Every worker takes one token from Redis before each provider call. For a
provider that allows **1,000 requests per one-second window**, refill the
shared token bucket at the start of each window with two separate allocations:

1. **High priority** gets 100 reserved tokens for critical notifications.
2. **Standard** gets the remaining 900 tokens for campaign sends. It cannot
   use the reserved 100, even if the high-priority queue is empty and the
   campaign queue is backed up.

Redis checks and deducts each token in one atomic operation, so two workers
cannot spend the same token. When a tier runs out, its workers defer those
jobs until they can take a token. This example resets the budget at fixed
one-second boundaries. If the provider measures a rolling second, match that
policy to avoid bursts at the boundary.
[Redis rate-limiting patterns](https://redis.io/learn/howtos/ratelimiting/).

## In this section

- [Queue Fundamentals](./queues/queue-fundamentals.md) covers worker lifecycle,
  acknowledgements, visibility timeouts, retries, dead-letter queues,
  idempotency, ordering, and scaling.
- [Worker Pool](./queues/worker-pool.md) covers serverless containers and how
  to scale workers independently of the API.
- [Amazon SQS](./queues/sqs.md) explains a managed pull-based queue with
  Standard and FIFO modes.
- [RabbitMQ](./queues/rabbitmq.md) explains exchanges, bindings, queues,
  acknowledgements, routing, and quorum queues.

## Queue versus stream

- A **queue message** is usually an instruction with one owner:
  `GenerateInvoicePDF`.
- A **stream event** is usually a reusable fact for independent consumers:
  `OrderPlaced`.

See [Streaming](./streaming.md) when ordered history, replay, multiple consumer
groups, or stateful processing is the main requirement.
