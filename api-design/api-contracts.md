---
title: Practical API Contracts
description: REST API design choices for pagination, filtering, sorting, versioning, safe retries, and concurrent edits.
---

# Practical API Contracts

An orders API needs to answer questions beyond which endpoints exist. Can an
admin jump to page 5? Will an older mobile app still work after a rollout? What
happens if a request times out after the server saves the order? The API contract
gives clients predictable answers to each of these questions.

## Pagination

| Style | Request | When to choose it | Trade-off |
| --- | --- | --- | --- |
| Page and limit | `GET /v1/orders?page=3&limit=20` | Small admin lists with numbered pages and direct jumps | Deep pages can get slower, and inserts or deletes can shift rows between pages. |
| Cursor and limit | `GET /v1/orders?cursor=c_a7k2&limit=2` | Feeds, order histories, and large lists read in sequence | Direct jumps to an arbitrary page are harder, and the server must manage the cursor format. |

With **page and limit**, page 3 at 20 items per page skips the first 40 items
when pages start at 1. If a new order appears at the top between requests,
the last order on page 1 may appear again on page 2. Removing an order can
shift the list the other way and cause the client to miss an item.

With **cursor pagination**, the client starts with `GET /v1/orders?limit=2`.
The server returns the first two orders and a token for continuing the list.

```json
{
  "items": [{"id": "ord_105"}, {"id": "ord_101"}],
  "next_cursor": "c_a7k2"
}
```

The client passes `next_cursor` back as `cursor` and keeps the same filters and
sort order. It treats the token as opaque and stops when `next_cursor` is `null`.
A typical implementation resumes after the last row's sort key. For orders sorted
newest first, use `(created_at, id)` so that `id` breaks timestamp ties. A matching
index lets the database seek to that position. A cursor marks a position in the
list. A consistent export across multiple pages may also need a snapshot.
[Google AIP-158 on pagination](https://google.aip.dev/158), [PostgreSQL keyset pagination example](../deep-dives/postgres-patterns.md#pagination).

## Filtering and sorting

`GET /v1/orders?status=shipped&sort=-created_at&limit=20` requests the newest
shipped orders first. Document the default sort, supported fields and values,
and the default and maximum page sizes. For example, use 20 by default, cap
requests at 100 items, and return `400 Bad Request` for an unsupported sort
field. Apply the filter and sort before taking the page.
[Azure REST API design guidance](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design).

## Versioning and backward compatibility

Adding an optional field such as `tracking_url` can usually stay in `/v1` if
clients are expected to ignore unknown response fields. Changing `total_cents`
from an integer to a formatted string can break clients. Changing the default
sort order or adding pagination to a response that previously returned all rows
can also break clients even when the existing fields stay the same.
[Google AIP-180 on compatibility](https://google.aip.dev/180), [Google AIP-158 on adding pagination](https://google.aip.dev/158#backwards-compatibility).

For a breaking change, `/v2/orders` makes the version visible in the URL. A query
parameter or request header can also select a version. Pick one convention and
apply it consistently. Keep the old contract available during migration, share
the replacement and retirement date, and track usage before turning it off.
[Azure API Management versioning](https://learn.microsoft.com/en-us/azure/api-management/api-management-versions).

## Safe retries with idempotency keys

`POST /v1/orders` may save an order even if the client times out. The client
generates an `Idempotency-Key` for each intended order and reuses the same key
and request body on retries. The server scopes the key to the caller and the
operation, and records the outcome so a retry can receive the original order ID.
Reject attempts to reuse a key with a different body and document how long the
server remembers keys. Make recording the key and creating the order atomic so
concurrent retries cannot create duplicates.
[Stripe idempotent requests](https://docs.stripe.com/api/idempotent_requests).

## Concurrent edits with ETags

An admin loads `GET /v1/orders/ord_105` and receives `ETag: "rev-7"`. When saving,
the client sends `PATCH /v1/orders/ord_105` with `If-Match: "rev-7"`. The server
checks the tag and applies the edit atomically. If another admin has already
changed the order, the API returns `412 Precondition Failed` and the client
reloads the order before deciding whether to reapply the edit. This is optimistic
concurrency control at the HTTP boundary. [RFC 9110 on If-Match](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match).
