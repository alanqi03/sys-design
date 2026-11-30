---
title: "PostgreSQL with Python: Transactions and Locking"
description: A plain-language guide to COMMIT, ROLLBACK, SELECT FOR UPDATE, deadlocks, isolation levels, and other locks, with psycopg examples.
---

# PostgreSQL with Python: Transactions and Locking

**What you'll learn:**

- How to make several changes succeed or fail together (`COMMIT` and
  `ROLLBACK`).
- How to stop two customers from buying the same last item (`FOR UPDATE` and
  friends).
- How to avoid deadlocks, and how to change tables without freezing your app.

**Running example:** the store from [Getting Started](postgres-python.md).
Placing an order takes three steps:

1. Lower the product's `stock`.
2. Add a row to `orders`.
3. Add rows to `order_items`.

If the app crashes after step 1, the stock goes down but there's no order. We
need all three steps to happen, or none of them.

## Transactions: all or nothing

A **transaction** groups several changes into one. Think of editing a document:
nothing is saved until you press **Save**, and you can always **discard all
changes** instead.

- **`BEGIN`** starts the transaction.
- **`COMMIT`** is "Save": every change becomes permanent at once.
- **`ROLLBACK`** is "Discard": every change is thrown away.

```sql
BEGIN;
UPDATE products SET stock = stock - 1 WHERE id = 7;
INSERT INTO orders (user_id, total) VALUES (42, 89.00);
COMMIT;      -- or ROLLBACK; to undo both
```

Two useful facts:

- Until you commit, **nobody else sees** your changes.
- If the app or database crashes before `COMMIT`, Postgres **throws the changes
  away** automatically. You never end up with half an order.

### Transactions in Python

**Use this pattern.** Open the connection with `autocommit=True`, and wrap
changes that belong together in a `with conn.transaction():` block:

```python
conn = psycopg.connect(DSN, row_factory=dict_row, autocommit=True)

with conn.transaction():
    conn.execute("UPDATE products SET stock = stock - 1 WHERE id = %s", (7,))
    conn.execute("INSERT INTO orders (user_id, total) VALUES (%s, %s)", (42, 89))
# Reached the end without an error: both changes are saved (COMMIT)
```

- If the block **finishes normally**, psycopg commits.
- If **any exception** is raised inside it, psycopg rolls back, so neither
  change is saved.
- A single statement **outside** a block is saved right away.

**You'll also see this older style** in other code. Without `autocommit=True`,
psycopg quietly starts a transaction at your first statement, and you must end
it yourself:

```python
conn = psycopg.connect(DSN, row_factory=dict_row)
try:
    conn.execute("UPDATE products SET stock = stock - 1 WHERE id = %s", (7,))
    conn.execute("INSERT INTO orders (user_id, total) VALUES (%s, %s)", (42, 89))
    conn.commit()        # Save
except Exception:
    conn.rollback()      # Discard
    raise
```

It works, but it's easy to forget `commit()`. Then your changes are lost, and
the unfinished transaction keeps holding its locks. The `with` block can't be
forgotten.

### When a statement fails

Once any statement in a transaction fails, Postgres refuses to run anything
else in it ("current transaction is aborted") until you roll back. The `with`
block does that for you.

To let **one step** fail without undoing everything else, put that step in its
own inner block. Only the inner block is undone (Postgres calls this a
**savepoint**):

```python
with conn.transaction():
    order_id = create_order(conn, user_id=42)
    try:
        with conn.transaction():              # inner block
            apply_coupon(conn, order_id, "SAVE10")
    except errors.CheckViolation:
        pass                                   # only the coupon is undone
# the order is still saved
```

### Keep transactions short

While a transaction is open, the rows it changed stay **locked**, and other
requests that want those rows have to wait. So **never call a slow outside
service inside a transaction**:

```python
# ❌ The product stays locked for the whole payment call, possibly seconds
with conn.transaction():
    reserve_stock(conn, product_id)
    charge_card(card, amount)        # HTTP call to the payment provider
    create_order(conn, ...)
```

Instead, reserve the stock and commit. Then charge the card. Then save the
result in a second transaction, and put the stock back if the payment failed.
For longer flows like this, see [Multi-step Processes](../multi-step-processes.md).

## Two customers, one last item

There's **one** keyboard left (`stock = 1`), and two customers click "Buy" at
the same moment. This code looks fine:

```python
# ❌ Read the stock, decide in Python, then write
with conn.transaction():
    stock = conn.execute("SELECT stock FROM products WHERE id = %s", (7,)).fetchone()["stock"]
    if stock >= 1:
        conn.execute("UPDATE products SET stock = %s WHERE id = %s", (stock - 1, 7))
        create_order(conn, ...)
```

But here's what can happen:

```{mermaid}
sequenceDiagram
  participant A as Customer A
  participant DB as Postgres
  participant B as Customer B
  A->>DB: SELECT stock (gets 1)
  B->>DB: SELECT stock (gets 1)
  A->>DB: UPDATE stock = 0, create order
  B->>DB: UPDATE stock = 0, create order
  Note over A,B: Two orders, but only one keyboard
```

Both customers read `1` before either one wrote anything, so both think there's
a keyboard left. A transaction alone doesn't stop this, because **reading a row
doesn't lock it**. This is called the **lost update** problem. Here are three
ways to fix it, from simplest to most involved.

### Conditional update: check and update in one statement

Let the database do the check and the change together:

```python
with conn.transaction():
    cur = conn.execute(
        "UPDATE products SET stock = stock - %s WHERE id = %s AND stock >= %s",
        (qty, product_id, qty),
    )
    if cur.rowcount == 0:
        raise OutOfStock()
    create_order(conn, ...)
```

How it plays out:

1. Customer A's `UPDATE` changes the row and **locks it**.
2. Customer B's `UPDATE` has to **wait** for A to finish.
3. A commits. Stock is now `0`.
4. B's `UPDATE` continues, checks `stock >= 1` again, finds `0`, and changes
   nothing. `rowcount` is `0`, so B gets "out of stock."

Use this whenever the rule fits in a `WHERE` clause, such as stock, account
balances, or seat counts. The `CHECK (stock >= 0)` constraint is a backup safety
net.

### Locking: lock the row while reading (`SELECT ... FOR UPDATE`)

Sometimes you need to read the row, run some Python logic, and then write.
Adding `FOR UPDATE` to the `SELECT` **locks the row as you read it**, so nobody
else can change it (or lock it) until your transaction ends:

```python
def place_order(conn, user_id, product_id, qty):
    with conn.transaction():
        product = conn.execute(
            "SELECT price, stock FROM products WHERE id = %s FOR UPDATE",
            (product_id,),
        ).fetchone()
        if product is None:
            raise ValueError("No such product")
        if product["stock"] < qty:
            raise OutOfStock()

        conn.execute(
            "UPDATE products SET stock = stock - %s WHERE id = %s", (qty, product_id)
        )
        order_id = conn.execute(
            "INSERT INTO orders (user_id, total) VALUES (%s, %s) RETURNING id",
            (user_id, product["price"] * qty),
        ).fetchone()["id"]
        conn.execute(
            "INSERT INTO order_items (order_id, product_id, quantity, unit_price)"
            " VALUES (%s, %s, %s, %s)",
            (order_id, product_id, qty, product["price"]),
        )
    return order_id
```

```{mermaid}
sequenceDiagram
  participant A as Customer A
  participant DB as Postgres
  participant B as Customer B
  A->>DB: SELECT ... FOR UPDATE (locks row, stock 1)
  B->>DB: SELECT ... FOR UPDATE
  Note over B,DB: B waits
  A->>DB: UPDATE stock = 0, COMMIT (lock released)
  DB-->>B: stock 0
  Note over B: Out of stock, no order
```

Good to know:

- The lock is released when the transaction **commits or rolls back**. There's
  no separate "unlock" command.
- Normal `SELECT`s (without `FOR UPDATE`) **don't wait**. They keep seeing the
  last saved value.
- `FOR UPDATE` only helps **inside a `with conn.transaction():` block**.
  Outside one, the statement is its own tiny transaction, so the lock is
  released immediately.

### Optimistic locking: detect the conflict with a version number

Instead of locking, keep a `version` number on each row and bump it on every
change. When you save, only update the row if the version is **still the one
you read**:

```python
product = conn.execute(
    "SELECT price, version FROM products WHERE id = %s", (product_id,)
).fetchone()

# ... an admin edits the price in a form for a minute ...

cur = conn.execute(
    "UPDATE products SET price = %s, version = version + 1"
    " WHERE id = %s AND version = %s",
    (new_price, product_id, product["version"]),
)
if cur.rowcount == 0:
    raise Conflict("Someone else changed this product. Reload and try again.")
```

If someone else saved in the meantime, the version changed, nothing is updated,
and you show "please reload." Use this when a person takes a while between
reading and saving, like editing a form. You can't keep a row locked for a
minute while someone types. It's called **optimistic** because it assumes
conflicts are rare and only checks at the end, while `FOR UPDATE` locks up front
just in case (**pessimistic** locking).

### Which one should I use?

| Situation | Use |
| --- | --- |
| The rule fits in a `WHERE` clause (stock, balance, counters) | Conditional update |
| Read, run some logic, then write, all within a quick request | Locking with `FOR UPDATE` |
| A person takes a while between reading and saving | Optimistic locking (version number) |

## Other ways to lock rows

### `NOWAIT`: don't wait, fail right away

```python
try:
    with conn.transaction():
        conn.execute("SELECT * FROM products WHERE id = %s FOR UPDATE NOWAIT", (7,))
        ...
except errors.LockNotAvailable:
    return "Someone else is editing this product, try again"
```

### `SKIP LOCKED`: a simple job queue

Several workers take jobs from a `jobs` table (`id`, `payload`, `status`).
`SKIP LOCKED` means "skip rows another worker has already locked," so each
worker gets a **different** job:

```python
def work_one_job(conn):
    with conn.transaction():
        job = conn.execute(
            """
            SELECT id, payload FROM jobs
            WHERE status = 'queued'
            ORDER BY id
            LIMIT 1
            FOR UPDATE SKIP LOCKED
            """
        ).fetchone()
        if job is None:
            return False                      # nothing to do
        process(job["payload"])
        conn.execute("UPDATE jobs SET status = 'done' WHERE id = %s", (job["id"],))
    return True
```

If a worker crashes halfway, its transaction is rolled back, the job is
unlocked, and another worker picks it up. For small and medium workloads, this
can replace a separate [queue](../queues/queue-fundamentals.md).

### `FOR SHARE`: "don't change this while I'm using it"

`FOR SHARE` is a softer lock. Others can still read the row, and even take their
own `FOR SHARE` lock, but nobody can **change** it until you're done. For
example, lock a user row with `FOR SHARE` while creating their order, so the
user can't be deleted halfway through.

**Normal reads never wait for any of these locks.** While a row is being
changed, Postgres keeps the old version around for readers. Readers don't
block writers, and writers don't block readers.

## Deadlocks

A **deadlock** is when two transactions each hold a lock the other one needs,
so both wait forever. It's like two people in a hallway, each waiting for the
other to step aside.

```{mermaid}
sequenceDiagram
  participant T1 as Transaction 1
  participant DB as Postgres
  participant T2 as Transaction 2
  T1->>DB: lock product 7
  T2->>DB: lock product 9
  T1->>DB: lock product 9 (waits for T2)
  T2->>DB: lock product 7 (waits for T1)
  Note over DB: Deadlock! Postgres cancels one after about 1 s
```

Postgres notices after about a second and cancels one of them with
`errors.DeadlockDetected`. The other one continues normally.

**Prevent it** by always locking rows **in the same order**. If an order has
several products, lock them sorted by ID. Then two orders can never grab them in
opposite orders:

```python
conn.execute(
    "SELECT id, stock FROM products WHERE id = ANY(%s) ORDER BY id FOR UPDATE",
    (product_ids,),
)
```

## Isolation levels: how much do you see of others' changes?

While your transaction runs, other transactions keep committing changes. The
**isolation level** decides how much of that you see.

- **Read Committed** (the default): each statement sees everything saved before
  **that statement** started. If you run the same `SELECT` twice, the second can
  show new data. This is fine for most apps, combined with the fixes above.
- **Repeatable Read:** your whole transaction sees the data **as it was when it
  started**, like a photo. Useful for reports that run several queries and need
  them to agree.
- **Serializable:** the strictest. Postgres makes sure the result is the same as
  if transactions ran **one at a time**. If it can't, it cancels one with
  `errors.SerializationFailure`, and you **try again**.

Use Serializable when the rule is too complex to protect with the fixes above,
for example "at least one doctor must always be on call." Always pair it with a
retry:

```python
import time
from psycopg import errors

def run_serializable(conn, fn, attempts=3):
    conn.isolation_level = psycopg.IsolationLevel.SERIALIZABLE
    for attempt in range(attempts):
        try:
            with conn.transaction():
                return fn(conn)
        except (errors.SerializationFailure, errors.DeadlockDetected):
            if attempt == attempts - 1:
                raise
            time.sleep(0.05 * 2 ** attempt)       # wait a little, then retry
```

A retry runs the whole function again, so don't send emails or call other
services inside it.

## Advisory locks: lock a name, not a row

Sometimes there's no row to lock, for example "only one server should build the
nightly report." An **advisory lock** is a lock on any number you pick. Postgres
doesn't know what it means; your code decides.

```python
REPORT_LOCK = 1001        # our app's number for "nightly report"

with conn.transaction():
    got_it = conn.execute(
        "SELECT pg_try_advisory_xact_lock(%s) AS ok", (REPORT_LOCK,)
    ).fetchone()["ok"]
    if not got_it:
        return                     # another server is already doing it
    build_nightly_report(conn)
# the lock is released when the transaction ends
```

`pg_try_advisory_xact_lock` gives up right away if someone else holds the lock.
`pg_advisory_xact_lock` waits for it instead. It's like the [ZooKeeper
lock](../distributed-systems/zookeeper.md), without running another system.

## Changing tables without freezing the app

Changing a table's structure (`ALTER TABLE`, `DROP`, building some indexes)
briefly takes a lock that **blocks every read and write on that table**. Worse,
if it has to wait behind a slow query, every other request queues up behind
it, and the app appears frozen.

Two habits prevent that:

```python
with psycopg.connect(DSN, autocommit=True) as conn:
    # 1. Give up after 5 seconds instead of blocking everyone
    conn.execute("SET lock_timeout = '5s'")
    conn.execute("ALTER TABLE products ADD COLUMN sku TEXT")

    # 2. Build indexes without blocking writes
    #    (CONCURRENTLY can't run inside a transaction, hence autocommit=True)
    conn.execute("CREATE INDEX CONCURRENTLY products_sku_idx ON products (sku)")
```

### Finding stuck transactions

This query lists what's running right now, longest first:

```sql
SELECT pid, state, wait_event_type, now() - xact_start AS running_for, query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY running_for DESC;
```

Watch for the state **`idle in transaction`**. It means some code started a
transaction and never finished it, usually a missing `commit()`. It holds its
locks the whole time.

## Checklist

- Wrap changes that belong together in `with conn.transaction():`.
- Keep transactions short, with no calls to outside services inside.
- For "check, then change," prefer one `UPDATE ... WHERE`. Use `FOR UPDATE` when
  you need Python logic in between.
- Lock several rows in a consistent order (`ORDER BY id`).
- Retry when you get `SerializationFailure` or `DeadlockDetected`.
- When changing tables, set `lock_timeout` and use `CREATE INDEX CONCURRENTLY`.

## Further reading

- [psycopg: Transactions management](https://www.psycopg.org/psycopg3/docs/basic/transactions.html)
- [PostgreSQL: Explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL: Transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
