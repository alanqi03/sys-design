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
