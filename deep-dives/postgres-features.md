---
title: "PostgreSQL with Python: Features Worth Knowing"
description: Indexes, JSONB, upserts, connection pools, timeouts, LISTEN/NOTIFY, bulk loading, async, and SQLAlchemy.
---

# PostgreSQL with Python: Features Worth Knowing

**What you'll learn:** the PostgreSQL features you'll reach for most often,
each with a short example. Read the sections you need. They don't depend on
each other.

**Running example:** the store from [Getting Started](postgres-python.md).

## Indexes

Without an index, finding `WHERE user_id = 42` means Postgres reads **every
row** in the table to check it. An index works like the index at the back of a
book: it jumps straight to the right rows.

```sql
-- Basic: find orders by user quickly
CREATE INDEX orders_user_id_idx ON orders (user_id);

-- Two columns: "this user's orders, newest first"
CREATE INDEX orders_user_created_idx ON orders (user_id, created_at DESC);

-- Only some rows: index just the pending orders
CREATE INDEX orders_pending_idx ON orders (created_at) WHERE status = 'pending';

-- On a formula: emails unique regardless of upper/lower case
CREATE UNIQUE INDEX users_email_lower_idx ON users (lower(email));

-- Inside JSON: search product attributes (GIN is the index type for this)
CREATE INDEX products_attributes_idx ON products USING GIN (attributes);
```

**Column order matters in a two-column index.** `(user_id, created_at)` helps
`WHERE user_id = 42 ORDER BY created_at DESC`, and also `WHERE user_id = 42`
alone. It does **not** help `WHERE created_at > ...` alone. Think of a phone
book sorted by last name, then first name: you can't use it to find everyone
named "Ana."

**Indexes aren't free.** Each one takes disk space, and every insert or update
must also update it. Add indexes for queries you actually run, not "just in
case."

On a table that's already in use, use `CREATE INDEX CONCURRENTLY` so writes aren't blocked. See
[Changing tables without freezing the app](postgres-transactions-locking.md#changing-tables-without-freezing-the-app).

## JSONB: flexible fields

A `JSONB` column holds a JSON object that you can still search and index. It's
useful for details that differ from row to row. A lamp has watts, a shirt has a
size:

```python
from psycopg.types.json import Jsonb

conn.execute(
    "INSERT INTO products (name, price, stock, attributes) VALUES (%s, %s, %s, %s)",
    ("Desk lamp", Decimal("39.00"), 50, Jsonb({"color": "black", "watts": 8})),
)

# attributes->>'color'  reads the "color" field
# attributes @> {...}    means "contains these fields"
lamps = conn.execute(
    "SELECT name, attributes->>'color' AS color FROM products WHERE attributes @> %s",
    (Jsonb({"color": "black"}),),
).fetchall()
```

psycopg hands `JSONB` values back as Python dicts. Keep important fields that
you filter or join on, like `price`, as normal columns. Use JSONB for the
extras.

## Upsert: insert or update

An **upsert** means "insert this row, but if it already exists, update it (or
skip it) instead." `ON CONFLICT` does that in one statement, so two requests at
the same moment can't both insert. These examples assume a `cart_items` table with
`UNIQUE (user_id, product_id)` and a `processed_events` table whose primary key
is `event_id`:

```python
# Add to cart, or increase the quantity if it's already there
conn.execute(
    """
    INSERT INTO cart_items (user_id, product_id, quantity)
    VALUES (%s, %s, %s)
    ON CONFLICT (user_id, product_id)
    DO UPDATE SET quantity = cart_items.quantity + EXCLUDED.quantity
    """,
    (42, 7, 1),
)

# Insert only if new (for example, an idempotency key)
cur = conn.execute(
    "INSERT INTO processed_events (event_id) VALUES (%s) ON CONFLICT DO NOTHING",
    (event_id,),
)
already_seen = cur.rowcount == 0
```

- `ON CONFLICT (user_id, product_id)` means "if a row with this user and
  product already exists." Those columns need a `UNIQUE` constraint.
- `EXCLUDED` is the row you tried to insert, so `EXCLUDED.quantity` is the `1`.
- `DO NOTHING` skips the insert. `rowcount == 0` tells you it was already
  there.

The second pattern is how you **ignore duplicates**, such as a webhook the
sender retried, or a queue message delivered twice. See [Polling and Webhooks](../connection-protocols/polling.md#webhooks).

## Connection pools

Opening a database connection takes a few milliseconds, and each open
connection uses memory on the database server. Postgres handles a few hundred
at most. A **pool** keeps a handful of connections open and lends them out, like
a library lending books:

```python
from psycopg_pool import ConnectionPool

pool = ConnectionPool(DSN, min_size=2, max_size=10, open=True,
                      kwargs={"row_factory": dict_row, "autocommit": True})

def get_user(user_id):
    with pool.connection() as conn:          # borrow
        return conn.execute("SELECT * FROM users WHERE id = %s", (user_id,)).fetchone()
    # returned to the pool here
```

- Create **one pool when the app starts**, not one per request.
- Watch the total: 20 app servers × `max_size=10` = 200 connections. At that
  point, add **PgBouncer**, a small proxy that lets many app connections share a
  few real database connections.

## Timeouts: protect the database

Without timeouts, one bad query or one forgotten transaction can slow down
everyone. Set them when you connect:

```python
conn = psycopg.connect(
    DSN,
    connect_timeout=5,
    options="-c statement_timeout=5000 -c idle_in_transaction_session_timeout=30000",
)
```

| Setting | What it does |
| --- | --- |
| `connect_timeout=5` | Give up connecting after 5 s if the database is unreachable |
| `statement_timeout=5000` | Cancel any query that runs longer than 5 s |
| `idle_in_transaction_session_timeout=30000` | Close a connection that left a transaction open and did nothing for 30 s |
| `lock_timeout` | Stop waiting for a lock after a set time (useful for table changes) |

## LISTEN / NOTIFY: simple notifications

Postgres can send small messages between connections, for example to tell
workers "a new order arrived":

```python
# Worker
listener = psycopg.connect(DSN, autocommit=True)
listener.execute("LISTEN new_orders")
for note in listener.notifies():
    print("New order:", note.payload)

# App, after creating an order
conn.execute("SELECT pg_notify('new_orders', %s)", (str(order_id),))
```

Only workers listening **at that moment** get the message, and it's sent when the
transaction commits. It's handy for "wake up and check," but use a
real [queue](../queues/queue-fundamentals.md) if messages must never be lost.

## Bulk loading with COPY

Loading thousands or millions of rows, such as importing a CSV? `COPY` streams
them in one go, often 10 times faster or more than `executemany`:

```python
with conn.transaction():
    with conn.cursor() as cur:
        with cur.copy("COPY products (name, price, stock) FROM STDIN") as copy:
            for name, price, stock in rows:
                copy.write_row((name, price, stock))
```

## Async

If your app uses `async`/`await` (for example FastAPI), use psycopg's async
version. It works the same way, with `await` added:

```python
async with await psycopg.AsyncConnection.connect(DSN, row_factory=dict_row) as conn:
    async with conn.transaction():
        await conn.execute("UPDATE products SET stock = stock - 1 WHERE id = %s", (7,))
```

Use `AsyncConnectionPool` from `psycopg_pool` for pooling.

## SQLAlchemy

Many projects use **SQLAlchemy**, an **ORM** (Object-Relational Mapper). You
describe each table as a Python class, and it writes the SQL for you. It uses
psycopg underneath, so everything on these pages still applies. Here's the
`FOR UPDATE` order example in SQLAlchemy (assuming `Product` and `Order`
classes are defined):

```python
from sqlalchemy import create_engine, select
from sqlalchemy.orm import Session

engine = create_engine("postgresql+psycopg://postgres:devpass@localhost/postgres")

with Session(engine) as session, session.begin():          # one transaction
    product = session.execute(
        select(Product).where(Product.id == 7).with_for_update()   # FOR UPDATE
    ).scalar_one()
    if product.stock < 1:
        raise OutOfStock()
    product.stock -= 1
    session.add(Order(user_id=42, total=product.price))
# committed here, or rolled back on an exception
```

Plain psycopg shows you exactly what SQL runs, which is great for learning.
SQLAlchemy saves a lot of repetitive code in bigger apps. Either way, use **Alembic** for migrations.

## Checklist

- Index the columns you filter, join, and sort on.
- Use `ON CONFLICT` for upserts and deduplication.
- Use one connection pool per process, plus PgBouncer when connections add up.
- Set `statement_timeout` and `idle_in_transaction_session_timeout`.
- Use `COPY` for bulk loads, and JSONB for flexible extras, not core fields.

## Further reading

- [psycopg 3 documentation](https://www.psycopg.org/psycopg3/docs/)
- [PostgreSQL: Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [SQLAlchemy ORM quick start](https://docs.sqlalchemy.org/en/20/orm/quickstart.html)
