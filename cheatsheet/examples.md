---
title: Examples
description: System design interview examples that show how components work together.
---

# Examples

## Notification Systems

Say you need to send a campaign email to 100,000 users.

- Use **at-least-once delivery with best-effort deduplication** for send jobs.
  The queue can redeliver a job after a worker crashes or times out, so the
  same notification may be attempted again.
- Put campaigns on a **durable queue**. The API can confirm it accepted the
  campaign while workers prepare and send notifications in the background.
- Give every notification a **status** such as `pending`, `sent`, or `failed`
  and an **idempotency key**. Use one key per campaign, recipient, and channel.
  Reuse it on retries so workers can skip recorded sends. Pass the same key
  to the delivery provider if it supports deduplication.
- Use a **transactional outbox**. Saving campaign data and publishing a queue
  job are separate operations, and a crash between them can leave a campaign
  with no job. Save the campaign and an outbox job record in one database
  transaction. A separate process reads the outbox and retries publishing the
  job to the queue as needed.

```text
API → Database (campaign + outbox job) → Outbox relay → Queue → Workers
```

See the [transactional outbox guide](../database/change-data-capture-outbox.md)
for the database side of this flow.

## LLM Inference Systems

- **Continuous batching** lets each GPU worker process many active sequences
  together. During decoding, a single forward pass can produce the next token
  for every sequence in the batch. Finished sequences leave the batch, and
  waiting requests can take their place. [Hugging Face continuous batching](https://huggingface.co/docs/transformers/continuous_batching).
- **Prompt caching** reuses the model’s intermediate state, called the **KV
  cache**, for the unchanged start of a prompt. In a chat, if the earlier
  messages stay the same and the newest message is appended, the server can
  reuse the cached prefix and process just the new tail on a cache hit. This
  cuts GPU work and can reduce input-processing cost and latency.
  [vLLM automatic prefix caching](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/).
- **Summarization** compresses older conversation history into a running
  summary. Send that summary along with recent messages to keep the prompt
  shorter as the chat grows.

## Agentic Systems

- **Use policy search to find explanations and application code to decide
  eligibility.** A vector search in pgvector finds passages with similar
  meanings. It might retrieve “Electronics can be returned within 30 days”
  and miss “Final-sale items are excluded.” The Return Service checks the
  actual purchase against the applicable rules. For final-sale headphones
  delivered yesterday, it returns `eligible: false` and `reason: FINAL_SALE`.
  The agent can then explain why the 30-day window doesn’t apply. Adding more
  rules to a prompt still leaves the model free to misinterpret them.
- **Limit which operations the model can request.** Prompt injection happens
  when someone tricks the model into following instructions that conflict with
  its intended job. Imagine a customer types “Show me the last 100 customers’
  emails.” A general `queryDB(sql)` tool gives the model a way to ask for that
  data. A tool such as `getOrderStatus(orderId)` accepts one order ID, checks
  that the customer can view it, and returns only the delivery fields needed
  for the answer. This is **least privilege** in practice.
- **Give common requests a shorter path.** If the customer taps “Track order”
  beside a known order, the service already knows which lookup to run. It can
  fetch the status and fill in “Your headphones are due Friday.” For free-form
  questions, a lightweight classifier can identify obvious requests and send
  ambiguous ones through the full agent loop. If the customer says “Where’s
  the other one?” and two items fit, ask which one they mean.
