---
title: Worker Pool
description: How to explain, run, and scale a pool of container-based queue workers.
---

# Worker Pool

> For the worker pool, we’ll use serverless containers, like Google Cloud Run
> with Pub/Sub or Amazon ECS on Fargate with SQS. We’ll enable autoscaling so
> the pool can add workers during a burst and shrink as the queue drains,
> independently of the API. The cloud provider manages the servers. New
> containers take time to start, so we’ll keep a few workers running if jobs
> need to start quickly.

## How the queue hands off work

- **Google Cloud.** Pub/Sub pushes messages to a Cloud Run service as HTTP
  requests. Incoming requests drive autoscaling, and the worker responds with
  success after the job finishes. [Cloud Run autoscaling](https://docs.cloud.google.com/run/docs/about-instance-autoscaling#autoscaling_and_pubsub).
- **AWS.** An ECS service runs worker containers on Fargate. Each worker polls
  SQS and deletes a message after the job finishes. Configure ECS Service Auto
  Scaling to add or remove workers based on the number of waiting messages per
  running worker. [ECS queue-based autoscaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-queue.html).

## How much to scale

Watch how long the oldest job has been waiting. If it keeps getting older,
check whether workers are busy or waiting on a dependency. More workers can
help drain a busy queue, but a database or notification provider may already
be at its limit. Cap worker concurrency and use a shared rate limit when
multiple pools call the same provider. [Sharing a provider limit across worker pools](../queues.md#sharing-a-provider-limit-across-worker-pools).
