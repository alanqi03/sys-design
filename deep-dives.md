---
title: Deep Dives
description: Hands-on, code-level guides to specific technologies.
---

# Deep Dives

The rest of this book explains **what** each technology is for and **when** to
pick it. The deep dives show **how** to use it from code, with examples you can
run.

## PostgreSQL with Python

A hands-on guide using [psycopg](https://www.psycopg.org/psycopg3/), the
standard PostgreSQL driver for Python. It's split into four parts:

1. [Getting Started: Tables, Constraints, and Queries](./deep-dives/postgres-python.md):
   connect, create tables, add constraints, and read and write rows safely.
2. [Transactions and Locking](./deep-dives/postgres-transactions-locking.md):
   `COMMIT`, `ROLLBACK`, isolation levels, `SELECT ... FOR UPDATE`, deadlocks,
   and other locks.
3. [Features Worth Knowing](./deep-dives/postgres-features.md): indexes,
   JSONB, upserts, connection pools, timeouts, and SQLAlchemy.
4. [Common Patterns in Practice](./deep-dives/postgres-patterns.md): turning
   real requirements into tables and queries, such as holds that expire, no
   double booking, idempotency keys, scheduled jobs, pagination, and ledgers.

For the system design view (when to choose PostgreSQL, how it scales), see
[PostgreSQL](./database/postgresql.md) in the Database section.
