---
title: Practical API Concepts
description: REST API design choices for pagination, filtering, sorting, versioning, safe retries, and concurrent edits.
---

# Practical API Concepts

An orders API needs clear rules for listing orders, changing the API, and saving
orders safely when requests are repeated or people edit at the same time.

## Pagination

| Style | Pros | Cons |
| --- | --- | --- |
| Page and limit | Simple to implement. Users can jump straight to page 5. | Later pages can get slow. Inserts or deletes can make items repeat or get skipped. |
| Cursor | A bookmark based on the last item keeps its place when new items appear above it. A matching index can keep later pages fast. | Users usually load pages in sequence, so jumping straight to page 5 is harder. |

With **page and limit**, you ask for a page number and a page size.
`GET /v1/orders?page=3&limit=20` skips the first 40 orders and returns up to 20.
Use it for small admin lists with numbered pages.

**Cursor pagination** works like a bookmark. Start with `GET /v1/orders?limit=2`.
The response includes a `next_cursor` if there's more to read.

```json
{
  "items": [{"id": "ord_105"}, {"id": "ord_101"}],
  "next_cursor": "c_a7k2"
}
```

Next, call `GET /v1/orders?cursor=c_a7k2&limit=2`. Copy the token as-is, keep
the same filters and sort, and stop when `next_cursor` is `null`. Use cursors
for feeds and long lists that users browse in order.
[Google AIP-158 on pagination](https://google.aip.dev/158), [PostgreSQL implementation example](../deep-dives/postgres-patterns.md#pagination).

## Filtering and sorting

`GET /v1/orders?status=shipped&sort=-created_at&limit=20` asks for up to 20
shipped orders, newest first. Filter and sort before taking the page. Document
which filters and sorts clients can use and the largest page they can request.
[Azure REST API design guidance](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design).

## API versioning

If older apps ignore extra fields, you can add `tracking_url` to `/v1/orders`.
Changing `total_cents` from `1299` to `"$12.99"` can break apps that do math
with it. Put that change in `/v2/orders` and give clients time to move before
retiring `/v1`. You can put the version in the URL or pass it in a request header.
[Google AIP-180 on compatibility](https://google.aip.dev/180), [Azure API Management versioning](https://learn.microsoft.com/en-us/azure/api-management/api-management-versions).

## Safe retries with idempotency keys

An order can be saved even if `POST /v1/orders` times out. Send a unique
`Idempotency-Key` for each new order. If the request times out, retry with the
same key and body. The server uses the key to return the original order ID
when the first request succeeded.
[Stripe idempotent requests](https://docs.stripe.com/api/idempotent_requests).

## Concurrent edits with ETags

When you open an order, the server returns a revision tag such as
`ETag: "rev-7"`. When you save, send `If-Match: "rev-7"` so the server applies
your edit only if that revision is still current. If someone saved first, the
server returns `412 Precondition Failed`. Reload the order before editing again.
[RFC 9110 on If-Match](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match).
