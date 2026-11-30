---
title: "PostgreSQL with Python: Common Patterns in Practice"
description: How to model real requirements in SQL, such as expiring holds, no double booking, idempotency keys, scheduled jobs, pagination, soft deletes, ledgers, and counters.
---

# PostgreSQL with Python: Common Patterns in Practice

The other pages explain what each SQL feature does. This page shows how to turn
**everyday product requirements** into tables and queries. Each pattern has
the requirement, the table, the key query, and the usual mistake.

| Requirement | Pattern |
| --- | --- |
| "Hold this seat for 10 minutes" | [Holds that expire](#holds-that-expire) |
| "A room can't be booked twice at the same time" | [No double booking](#no-double-booking) |
| "A user can have only one active subscription" | [Only one active row](#only-one-active-row) |
| "An order goes pending → paid → shipped" | [Status changes](#status-changes) |
| "A retried payment mustn't charge twice" | [Idempotency keys](#idempotency-keys) |
| "Send a reminder in 24 hours" | [Scheduled jobs](#scheduled-jobs) |
| "Infinite scroll through a feed" | [Pagination](#pagination) |
| "Delete it, but keep the record" | [Soft delete](#soft-delete) |
| "When was this last changed?" | [Created and updated times](#created-and-updated-times) |
| "Balances must always add up" | [Money and ledgers](#money-and-ledgers) |
| "Count likes on a viral post" | [Counters](#counters) |

The examples use psycopg with `conn` set up as in
[Getting Started](postgres-python.md): `autocommit=True` and `dict_row`.

## Holds that expire

**Requirement:** when a fan picks a concert seat, hold it for 10 minutes while
they pay. If they don't pay in time, the seat becomes available again.

**The idea:** don't start a timer. Store **when the hold ends** (`held_until`),
and treat any hold whose time has passed as if it doesn't exist. Time itself
releases the seat, with no job that has to run on schedule.

```sql
CREATE TABLE seats (
    id          BIGINT PRIMARY KEY,
    event_id    BIGINT NOT NULL,
    label       TEXT NOT NULL,              -- e.g. 'A12'
    held_by     BIGINT,                     -- user holding it, or NULL
    held_until  TIMESTAMPTZ,                -- when the hold ends
    sold_to     BIGINT                      -- buyer, once paid
);
```

**Hold a seat.** One [conditional update](postgres-transactions-locking.md#conditional-update-check-and-update-in-one-statement)
takes the seat only if it's free, or if the last hold has expired:

```python
def hold_seat(conn, seat_id, user_id):
    cur = conn.execute(
        """
        UPDATE seats
        SET held_by = %s, held_until = now() + interval '10 minutes'
        WHERE id = %s
          AND sold_to IS NULL
          AND (held_until IS NULL OR held_until < now())
        """,
        (user_id, seat_id),
    )
    return cur.rowcount == 1          # False: someone else has it
```

**Buy it,** but only if this user's hold is still valid:

```python
def buy_seat(conn, seat_id, user_id):
    cur = conn.execute(
        """
        UPDATE seats
        SET sold_to = %s, held_by = NULL, held_until = NULL
        WHERE id = %s AND held_by = %s AND held_until > now()
        """,
        (user_id, seat_id, user_id),
    )
    return cur.rowcount == 1          # False: the hold expired
```

**Show free seats** with the same rule:

```sql
SELECT id, label FROM seats
WHERE event_id = 9 AND sold_to IS NULL
  AND (held_until IS NULL OR held_until < now());
```

Notes:

- Use the database's `now()` everywhere, not each app server's clock. Server
  clocks can disagree by seconds.
- A cleanup job that clears old `held_by` values is optional. It just tidies up,
  because correctness doesn't depend on it.
- In a real payment flow, check the hold before charging the card, and give the
  payment a little extra time (say 10 minutes plus 1) so a payment that finishes
  at 9:59 isn't rejected.
- The same idea works for a cart reservation (`orders.expires_at`), a password
  reset link, or an invite code.

**The usual mistake:** a cron job that releases holds every minute. Seats come
back up to a minute late, and if the job crashes, they stay stuck. Redis can
also hold with a TTL (`SET seat:A12 user42 NX EX 600`), but then the seat's
state lives in two places.

## No double booking

**Requirement:** a meeting room can't have two bookings that overlap.

Checking first ("any booking between 10 and 11?") and then inserting has a
race: two requests can both see the room free. Instead, let the database reject
overlaps with an **exclusion constraint**:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;     -- needed to mix = and && below

CREATE TABLE room_bookings (
    id       BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_id  BIGINT NOT NULL,
    during   TSTZRANGE NOT NULL,                -- a start and end time
    EXCLUDE USING gist (room_id WITH =, during WITH &&)
);
```

Read the `EXCLUDE` line as: "no two rows may have the **same `room_id`** and
**overlapping (`&&`) times**."

```python
def book_room(conn, room_id, start, end):
    try:
        conn.execute(
            "INSERT INTO room_bookings (room_id, during) VALUES (%s, tstzrange(%s, %s))",
            (room_id, start, end),
        )
        return True
    except errors.ExclusionViolation:
        return False                  # overlaps an existing booking
```

A range includes its start but not its end, so a 10:00–11:00 booking and an
11:00–12:00 booking don't clash.

## Only one active row

**Requirement:** a user can have many past subscriptions, but only **one
active** one.

A normal `UNIQUE (user_id)` would block the history. A **partial unique index**
applies the rule only to rows that match a condition:

```sql
CREATE TABLE subscriptions (
    id       BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id  BIGINT NOT NULL,
    plan     TEXT NOT NULL,
    status   TEXT NOT NULL CHECK (status IN ('active', 'cancelled'))
);

CREATE UNIQUE INDEX one_active_subscription
    ON subscriptions (user_id) WHERE status = 'active';
```

Inserting a second active subscription raises `errors.UniqueViolation`.
Cancelled ones don't count. Other uses: one default address per user, one
primary email, one open support ticket per order.

(The condition must be fixed, like `status = 'active'`. It can't use `now()`,
which is why the seat example above stores the hold on the seat row instead.)

## Status changes

**Requirement:** an order moves `pending → paid → shipped`, or
`pending → cancelled`. It must never jump from `cancelled` to `shipped`.

Put the expected **current** status in the `WHERE` clause, so each change only
happens from the right starting point:

```python
def mark_paid(conn, order_id):
    cur = conn.execute(
        "UPDATE orders SET status = 'paid' WHERE id = %s AND status = 'pending'",
        (order_id,),
    )
    if cur.rowcount == 0:
        raise ValueError("Order is not pending (already paid, or cancelled)")
```

- If two requests try to pay the same order, only one changes a row. The other
  gets `rowcount == 0`.
- A `CHECK (status IN (...))` constraint blocks typos like `'payed'`.
- Want to know *when* each step happened? Add columns like `paid_at` and
  `shipped_at`, or an `order_events` table with one row per change.

## Idempotency keys

**Requirement:** the app retries "pay for order 123" after a timeout. The
customer must be charged **once**.

The client sends a unique **idempotency key** with the request (see [API
Design](../api-design.md)). The server remembers each key and its result:

```sql
CREATE TABLE idempotency_keys (
    key         TEXT PRIMARY KEY,
    response    JSONB,                      -- filled in when the work is done
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```python
from psycopg.types.json import Jsonb

def handle_once(conn, key, do_work):
    with conn.transaction():
        inserted = conn.execute(
            "INSERT INTO idempotency_keys (key) VALUES (%s) ON CONFLICT DO NOTHING",
            (key,),
        ).rowcount
        if not inserted:              # seen this key before: return the saved result
            return conn.execute(
                "SELECT response FROM idempotency_keys WHERE key = %s", (key,)
            ).fetchone()["response"]

        result = do_work(conn)        # first time: do the work
        conn.execute(
            "UPDATE idempotency_keys SET response = %s WHERE key = %s",
            (Jsonb(result), key),
        )
        return result
```

- The key, the work, and the saved result commit **together**. If anything
  fails, all of it rolls back, and a retry starts fresh.
- If the retry arrives while the first request is still running, its `INSERT`
  waits for the first to finish, then returns the saved result.
- If `do_work` calls an outside service like a payment provider, pass the same
  key to that provider too. Most payment APIs accept one.
- Delete keys older than a day or so with a cleanup job.

## Scheduled jobs

**Requirement:** send a reminder email 24 hours after sign-up.

Store **when each job should run** (`run_at`), and have workers pick up jobs
that are due:

```sql
CREATE TABLE scheduled_jobs (
    id        BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    kind      TEXT NOT NULL,                -- e.g. 'reminder_email'
    payload   JSONB NOT NULL,
    run_at    TIMESTAMPTZ NOT NULL,
    status    TEXT NOT NULL DEFAULT 'queued',
    attempts  INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX scheduled_jobs_due_idx ON scheduled_jobs (run_at) WHERE status = 'queued';
```

```python
# Schedule it
conn.execute(
    "INSERT INTO scheduled_jobs (kind, payload, run_at)"
    " VALUES ('reminder_email', %s, now() + interval '24 hours')",
    (Jsonb({"user_id": 42}),),
)

# Worker: grab one due job that no other worker has
def run_due_job(conn):
    with conn.transaction():
        job = conn.execute(
            """
            SELECT id, kind, payload, attempts FROM scheduled_jobs
            WHERE status = 'queued' AND run_at <= now()
            ORDER BY run_at
            LIMIT 1
            FOR UPDATE SKIP LOCKED
            """
        ).fetchone()
        if job is None:
            return False
        try:
            perform(job)
            conn.execute("UPDATE scheduled_jobs SET status = 'done' WHERE id = %s", (job["id"],))
        except Exception:
            # Try again later: 1 min, 2 min, 4 min, ...
            conn.execute(
                "UPDATE scheduled_jobs SET attempts = attempts + 1,"
                " run_at = now() + make_interval(mins => power(2, attempts)::int)"
                " WHERE id = %s",
                (job["id"],),
            )
    return True
```

`FOR UPDATE SKIP LOCKED` is explained in [Transactions and
Locking](postgres-transactions-locking.md#skip-locked-a-simple-job-queue). Add a
maximum number of attempts, after which the job is marked `failed` for a human
to look at.

## Pagination

**Requirement:** show a feed 20 posts at a time, newest first, with "load
more."

The obvious way, `OFFSET`, gets slower the further you scroll, because Postgres
still reads and throws away every skipped row:

```sql
-- Page 500: reads 10,020 rows to return 20
SELECT id, title, created_at FROM posts
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 10000;
```

It also shows duplicates: if 3 new posts arrive while you read page 1, the last 3
posts of page 1 appear again at the top of page 2.

**Keyset pagination** instead says "give me the 20 posts **after the last one I
saw**":

```python
def feed_page(conn, after=None):
    if after is None:                           # first page
        return conn.execute(
            "SELECT id, title, created_at FROM posts"
            " ORDER BY created_at DESC, id DESC LIMIT 20"
        ).fetchall()
    return conn.execute(
        """
        SELECT id, title, created_at FROM posts
        WHERE (created_at, id) < (%s, %s)
        ORDER BY created_at DESC, id DESC
        LIMIT 20
        """,
        (after["created_at"], after["id"]),
    ).fetchall()

page1 = feed_page(conn)
page2 = feed_page(conn, after=page1[-1])        # the last post on page 1
```

```sql
CREATE INDEX posts_feed_idx ON posts (created_at DESC, id DESC);
```

- Every page is equally fast, because the index jumps straight to the right
  spot.
- `id` breaks ties when two posts share the same `created_at`.
- The API returns the last post's `created_at` and `id` as an opaque **cursor**
  string, and the client sends it back to get the next page.
- The trade-off: you can't jump to "page 37." That's fine for feeds and
  infinite scroll.

## Soft delete

**Requirement:** when a user deletes a product listing, hide it, but keep it
for order history and support.

Add a `deleted_at` column instead of running `DELETE`:

```sql
ALTER TABLE products ADD COLUMN deleted_at TIMESTAMPTZ;

UPDATE products SET deleted_at = now() WHERE id = 7;     -- "delete"
UPDATE products SET deleted_at = NULL  WHERE id = 7;     -- "undo"
```

**The usual mistake:** forgetting `WHERE deleted_at IS NULL` in one query, so
deleted items reappear. A **view** keeps it in one place:

```sql
CREATE VIEW active_products AS
SELECT * FROM products WHERE deleted_at IS NULL;

-- Queries read from the view
SELECT * FROM active_products WHERE price < 50;
```

If a soft-deleted value should be reusable, such as letting someone sign up
again with an email from a deleted account, make the unique rule ignore deleted
rows: `CREATE UNIQUE INDEX ... ON accounts (email) WHERE deleted_at IS NULL`.

When a user asks for their data to be erased (for example, under privacy laws
like GDPR), you still need a real `DELETE`, or you must wipe the personal
fields.

## Created and updated times

**Requirement:** know when each row was created and last changed.

`created_at ... DEFAULT now()` handles creation. For `updated_at`, a
**trigger** sets it on every update, so no code path can forget:

```sql
ALTER TABLE products ADD COLUMN updated_at TIMESTAMPTZ NOT NULL DEFAULT now();

CREATE OR REPLACE FUNCTION set_updated_at() RETURNS trigger AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER products_set_updated_at
    BEFORE UPDATE ON products
    FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

A trigger is a small function Postgres runs automatically when something
happens to a row, here "just before each update."

To know **what** changed, not just when, write a row to a history table (or
send an event) in the same transaction as the change.

## Money and ledgers

**Requirement:** a wallet app where balances must always be correct and
explainable.

Don't just overwrite a `balance` number. Record every movement as a row in a
**ledger**, like a bank statement, and never edit or delete those rows:

```sql
CREATE TABLE accounts (
    id             BIGINT PRIMARY KEY,
    balance_cents  BIGINT NOT NULL DEFAULT 0 CHECK (balance_cents >= 0)
);

CREATE TABLE ledger_entries (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    account_id    BIGINT NOT NULL REFERENCES accounts (id),
    amount_cents  BIGINT NOT NULL,          -- positive: money in, negative: money out
    reason        TEXT NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

A transfer writes **two ledger rows** and updates **both balances** in one
transaction:

```python
def transfer(conn, from_id, to_id, cents, reason):
    with conn.transaction():
        cur = conn.execute(
            "UPDATE accounts SET balance_cents = balance_cents - %s"
            " WHERE id = %s AND balance_cents >= %s",
            (cents, from_id, cents),
        )
        if cur.rowcount == 0:
            raise ValueError("Insufficient funds")
        conn.execute(
            "UPDATE accounts SET balance_cents = balance_cents + %s WHERE id = %s",
            (cents, to_id),
        )
        conn.execute(
            "INSERT INTO ledger_entries (account_id, amount_cents, reason)"
            " VALUES (%s, %s, %s), (%s, %s, %s)",
            (from_id, -cents, reason, to_id, cents, reason),
        )
```

- The ledger answers "why is my balance $12.40?" The `balance_cents` column
  makes reading the balance fast. Because both change in one transaction, they
  always agree.
- Store money as **whole cents** in a `BIGINT` (or as `NUMERIC`), never `FLOAT`.
- A mistake is fixed with a **new** correcting entry, never by editing an old
  one, like a refund on a bank statement.
- When moving money between two accounts, lock them in a consistent order (for
  example, lower ID first) to avoid [deadlocks](postgres-transactions-locking.md#deadlocks).

## Counters

**Requirement:** show a like count on each post, and let each user like a post
only once.

Keep a `likes` table to prevent double likes, and a `like_count` column so
showing the count is fast:

```sql
CREATE TABLE likes (
    post_id  BIGINT NOT NULL,
    user_id  BIGINT NOT NULL,
    PRIMARY KEY (post_id, user_id)          -- one like per user per post
);

ALTER TABLE posts ADD COLUMN like_count INTEGER NOT NULL DEFAULT 0;
```

```python
def like(conn, post_id, user_id):
    with conn.transaction():
        added = conn.execute(
            "INSERT INTO likes (post_id, user_id) VALUES (%s, %s) ON CONFLICT DO NOTHING",
            (post_id, user_id),
        ).rowcount
        if added:                               # only count new likes
            conn.execute(
                "UPDATE posts SET like_count = like_count + 1 WHERE id = %s", (post_id,)
            )
```

`like_count = like_count + 1` is safe with many users at once, because each
update waits its turn on the row.

**When a post goes viral,** thousands of likes per second all queue up for that
one row. Two common fixes:

- **Split the counter:** keep 10 counter rows per post, add each like to a
  random one, and sum the 10 when reading.
- **Buffer it:** count likes in [Redis](../caching/redis.md) (`INCR`) and write
  the total to Postgres every few seconds.

## Further reading

- [PostgreSQL: Exclusion constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-EXCLUSION)
- [PostgreSQL: Partial indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [PostgreSQL: Range types](https://www.postgresql.org/docs/current/rangetypes.html)
- [Use The Index, Luke: Pagination done the right way](https://use-the-index-luke.com/no-offset)
