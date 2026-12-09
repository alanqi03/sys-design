---
title: Deep Dives
description: System design interview deep dives on recovering from service failures.
---

# Deep Dives

## What happens if a service goes down?

The table goes from least to most complex. For simple workflows, the first
three strategies are usually enough. For complex workflows with three or more
steps that need to resume after a failure, use the fourth strategy with a
durable workflow engine such as Temporal. [Multi-step Processes](../multi-step-processes.md).

| Strategy | How it helps |
| --- | --- |
| **Database transactions** | Put related database writes in one transaction. If the service crashes before commit, the database rolls them back. If it crashes after commit, the changes survive. |
| **Idempotency keys** | Give each logical request a stable ID and reuse it on retries. Store the key and result atomically with the database change so a retry can return the existing result without creating a duplicate. Pass a stable key to the external API too if it supports one. |
| **Transactional outbox and retries** | Save the business change and a record of the pending API call or event in the same database transaction. A worker picks up pending work after a crash. If it crashes after making the call but before marking it complete, it may call again, so the receiver needs idempotency or deduplication. |
| **Durable workflow and reconciliation** | Persist progress through a multi-step operation. On recovery, resume from the last confirmed step. If an API call’s outcome is unclear, check the provider’s status before retrying. If the workflow can’t finish, compensate where possible, such as releasing a reservation. |

### How do transactional outbox and retries work?

Say the request creates order `123` and needs to charge the customer.

1. **The request handler** inserts the order as `pending` and an outbox row
   like `charge-order-123` in the same transaction. If the transaction commits,
   both records survive a crash.
2. **The background worker** finds the row, usually by polling the outbox
   table. It can call the payment API itself or publish a message that a
   payment consumer will pick up. In the queue version, the publisher waits
   for the broker to acknowledge the message before marking the outbox row as
   sent. The consumer tracks whether the payment succeeded separately.
3. **If the worker crashes after the call or publish but before recording
   success**, it may repeat that action on recovery. Use the same ID on each
   attempt so the payment API or message consumer can deduplicate it.

For a single service calling one API, the outbox table can serve as the durable
work queue. A separate broker is useful when other services need to consume the
message independently.
