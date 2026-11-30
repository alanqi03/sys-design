---
title: "PostgreSQL with Python: Getting Started"
description: Connect to PostgreSQL from Python with psycopg, create tables with constraints, and read and write rows safely.
---

# PostgreSQL with Python: Getting Started

**What you'll learn:**

- How to connect to PostgreSQL from Python.
- How to create tables, and add rules (constraints) that keep bad data out.
- How to insert, read, update, and delete rows safely.

We'll use **psycopg** (version 3), the standard library that lets Python talk to
PostgreSQL.

**Running example:** a small online store with users, products, and orders. The
same example continues in [Transactions and Locking](postgres-transactions-locking.md)
and [Features Worth Knowing](postgres-features.md).

## Setup

```bash
pip install "psycopg[binary]" psycopg-pool
```

The first line installs psycopg. The second command runs PostgreSQL on your
machine using Docker, with the password `devpass`:

```bash
docker run --name shop-db -e POSTGRES_PASSWORD=devpass -p 5432:5432 -d postgres:17
```

## Connecting

```python
from decimal import Decimal

import psycopg
from psycopg import errors
from psycopg.rows import dict_row

DSN = "postgresql://postgres:devpass@localhost:5432/postgres"

with psycopg.connect(DSN, row_factory=dict_row) as conn:
    row = conn.execute("SELECT version()").fetchone()
    print(row["version"])
```

Line by line:

- **`DSN`** is the address of the database: `user:password@host:port/database`.
  In a real app, read it from an environment variable instead of writing the
  password in your code.
- **`row_factory=dict_row`** gives you each row as a dictionary, so you write
  `row["name"]` instead of remembering that the name is `row[1]`.
- **`conn.execute(...)`** runs one SQL statement. `.fetchone()` gets one row
  back.
- **The `with` block** saves your changes if everything worked, undoes them if
  there was an error, and closes the connection at the end.

**For the rest of this guide,** `conn` is a connection opened like this:

```python
conn = psycopg.connect(DSN, row_factory=dict_row, autocommit=True)
```

`autocommit=True` saves each statement right away. When several changes must be
saved together, we wrap them in `with conn.transaction():`, which saves them all
at the end of the block, or none if something fails. [Transactions and
Locking](postgres-transactions-locking.md) explains this in detail.

A web server shouldn't open a new connection for every request, since each one
takes several milliseconds. It reuses a few from a **pool** instead. See
[Connection pools](postgres-features.md#connection-pools).

## Creating tables

```python
SCHEMA = """
CREATE TABLE IF NOT EXISTS users (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email       TEXT NOT NULL UNIQUE,
    name        TEXT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS products (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name        TEXT NOT NULL,
    price       NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
    stock       INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
    attributes  JSONB NOT NULL DEFAULT '{}'
);

CREATE TABLE IF NOT EXISTS orders (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id     BIGINT NOT NULL REFERENCES users (id),
    status      TEXT NOT NULL DEFAULT 'pending'
                CHECK (status IN ('pending', 'paid', 'cancelled')),
    total       NUMERIC(10, 2) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS order_items (
    order_id    BIGINT NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
    product_id  BIGINT NOT NULL REFERENCES products (id),
    quantity    INTEGER NOT NULL CHECK (quantity > 0),
    unit_price  NUMERIC(10, 2) NOT NULL,
    PRIMARY KEY (order_id, product_id)
);

CREATE INDEX IF NOT EXISTS orders_user_id_idx ON orders (user_id);
"""

with psycopg.connect(DSN) as conn:
    conn.execute(SCHEMA)
```

**Reading the SQL:**

- **`users`**, **`products`**, and **`orders`** are what they sound like.
  **`order_items`** lists which products are in each order, and how many.
- **`BIGINT GENERATED ALWAYS AS IDENTITY`**: Postgres picks the next ID number
  for you (1, 2, 3, ...).
- **`PRIMARY KEY`**: the column that identifies each row.
- **`NOT NULL`**: the column can't be left empty.
- **`DEFAULT now()`**: if you don't give a value, use the current time.
- **`REFERENCES users (id)`**: this column must hold the ID of a real user.
- **`CHECK (stock >= 0)`**: stock can never go negative.
- **`CREATE INDEX`**: makes looking up orders by `user_id` fast (see
  [Indexes](postgres-features.md#indexes)).
- **`IF NOT EXISTS`**: don't fail if the table is already there.

In a real project, use a migration tool like **Alembic** instead of running
`CREATE TABLE` from your app. It keeps a numbered history of every change to
your tables, so every environment ends up with the same structure.

### Data types to know

| Type | Use it for | Example |
| --- | --- | --- |
| `BIGINT GENERATED ALWAYS AS IDENTITY` | Auto-numbered IDs | `1, 2, 3, ...` |
| `TEXT` | Any string. No length limit needed | Names, emails |
| `NUMERIC(10, 2)` | **Money** and exact decimals | `19.99` |
| `INTEGER` / `BIGINT` | Whole numbers | Stock, counts |
| `BOOLEAN` | True or false | `is_active` |
| `TIMESTAMPTZ` | A point in time, stored in UTC | `created_at` |
| `JSONB` | Flexible extra fields | `{"color": "red"}` |
| `UUID` | IDs that are hard to guess or created by clients | `gen_random_uuid()` |

Avoid `FLOAT` for money: `0.1 + 0.2` is not exactly `0.3` in floating point.
psycopg returns `NUMERIC` as Python's `Decimal`, which is exact.

Use `TIMESTAMPTZ` rather than `TIMESTAMP`. It stores an exact moment, and
psycopg returns a timezone-aware `datetime`.

## Constraints: let the database enforce the rules

Constraints are rules the database checks on **every** write, no matter which
app, script, or person makes the change. Bugs in your code can't break them.

| Constraint | Rule | In the example |
| --- | --- | --- |
| `PRIMARY KEY` | Unique and not null. Identifies each row | `users.id` |
| `NOT NULL` | Must have a value | Every user has a `name` |
| `UNIQUE` | No two rows share this value | No duplicate `email` |
| `CHECK` | Must pass a condition | `stock >= 0`, valid `status` |
| `REFERENCES` (foreign key) | Must point to a row that exists | An order's `user_id` must be a real user |
| `DEFAULT` | Value used when none is given | `created_at` defaults to now |

**What happens on delete** is set on the foreign key:

- **Default (`NO ACTION`)**: you can't delete a user who still has orders.
- **`ON DELETE CASCADE`**: deleting an order also deletes its `order_items`.
- **`ON DELETE SET NULL`**: the reference is cleared, and the row is kept.

Postgres does **not** automatically index foreign key columns. Add an index
(like `orders_user_id_idx` above) for columns you join or filter on.

### Catching constraint errors in Python

Each broken constraint raises its own exception class:

```python
def create_user(conn, email, name):
    try:
        with conn.transaction():
            return conn.execute(
                "INSERT INTO users (email, name) VALUES (%s, %s) RETURNING id",
                (email, name),
            ).fetchone()["id"]
    except errors.UniqueViolation:
        raise ValueError(f"{email} is already registered")
```

| Exception | Raised when |
| --- | --- |
| `errors.UniqueViolation` | A duplicate value for a `UNIQUE` or primary key column |
| `errors.NotNullViolation` | A required column is missing |
| `errors.CheckViolation` | A `CHECK` fails, such as stock going below 0 |
| `errors.ForeignKeyViolation` | The referenced row doesn't exist, or is still referenced on delete |

Prefer the constraint over checking first in Python ("does this email
exist?" then insert). Two requests can both pass the check at the same moment,
but only one can pass the `UNIQUE` constraint.

## Reading and writing rows

### Always use parameters

```python
# ✅ Safe: psycopg sends the value separately from the SQL
conn.execute("SELECT * FROM users WHERE email = %s", (email,))

# ❌ Never do this: SQL injection
conn.execute(f"SELECT * FROM users WHERE email = '{email}'")
```

With the f-string, an "email" like `' OR '1'='1` changes the query itself.

- Use `%s` for every value, whatever its type (numbers, dates, too).
- A single parameter still needs a tuple: `(email,)`, with the comma.
- Named parameters also work: `WHERE email = %(email)s` with `{"email": email}`.

### Insert and get the new ID

```python
with conn.transaction():
    product_id = conn.execute(
        "INSERT INTO products (name, price, stock) VALUES (%s, %s, %s) RETURNING id",
        ("Mechanical keyboard", Decimal("89.00"), 25),
    ).fetchone()["id"]
```

`RETURNING` sends back columns from the new row, so you don't need a second
query.

### Insert many rows

```python
rows = [("Mouse", Decimal("25.00"), 100), ("Monitor", Decimal("199.00"), 10)]

with conn.transaction():
    with conn.cursor() as cur:
        cur.executemany(
            "INSERT INTO products (name, price, stock) VALUES (%s, %s, %s)", rows
        )
```

### Select

```python
# One row (or None)
user = conn.execute("SELECT * FROM users WHERE id = %s", (42,)).fetchone()

# All rows
orders = conn.execute(
    "SELECT id, total, status FROM orders WHERE user_id = %s ORDER BY created_at DESC LIMIT 20",
    (42,),
).fetchall()

# Join
items = conn.execute(
    """
    SELECT p.name, oi.quantity, oi.unit_price
    FROM order_items oi
    JOIN products p ON p.id = oi.product_id
    WHERE oi.order_id = %s
    """,
    (order_id,),
).fetchall()
```

For large results, loop over the cursor instead of calling `fetchall()`, so
rows aren't all loaded into memory at once.

### Update and delete

```python
with conn.transaction():
    cur = conn.execute(
        "UPDATE orders SET status = 'cancelled' WHERE id = %s AND status = 'pending'",
        (order_id,),
    )
    if cur.rowcount == 0:
        raise ValueError("Order not found or not pending")
```

`cur.rowcount` tells you how many rows changed. Checking it is a simple way to
detect "nothing matched."

### Dynamic table or column names

`%s` only works for **values**, not for table or column names. If a name has to
change at runtime, such as a "sort by" column, build the query with
`psycopg.sql`, which handles the quoting safely:

```python
from psycopg import sql

column = "price"   # e.g. from a "sort by" option you've validated
query = sql.SQL("SELECT * FROM products ORDER BY {} LIMIT 20").format(sql.Identifier(column))
conn.execute(query)
```

## Next

Writing several rows that must all succeed or all fail, like an order that also
reduces stock, needs transactions. Continue to
[Transactions and Locking](postgres-transactions-locking.md).

## Further reading

- [psycopg 3 documentation](https://www.psycopg.org/psycopg3/docs/)
- [PostgreSQL: Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL: Data types](https://www.postgresql.org/docs/current/datatype.html)
