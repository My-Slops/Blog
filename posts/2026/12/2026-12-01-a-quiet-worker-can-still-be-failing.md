---
title: "A Quiet Worker Can Still Be Failing"
date: "2026-12-01"
updated: "2026-12-01"
slug: "a-quiet-worker-can-still-be-failing"
description: "CPU-based autoscaling can shrink a worker fleet precisely when a dependency outage or poisoned workload has stopped it from making progress. Scale and alert on the recovery obligation, not merely on work a process happens to consume."
summary: "An idle worker is not proof of spare capacity. For queued work, pair utilization with a demand signal such as ready backlog or time-in-system, define a recovery floor and drain target, and make dependency failure an explicit state rather than an opportunity to scale down."
tags: [kubernetes, reliability, queues, autoscaling, operations]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/a-quiet-worker-can-still-be-failing/"
license: "MIT"
audience: "general"
reading_time: "8 min"
---

## TL;DR

At 02:00, a payment provider begins timing out. A worker fleet stops sending successful requests, so its CPU usage falls. A CPU-based autoscaler reads that drop as spare capacity and removes workers. At 02:20, the provider recovers; the queue is now larger and the remaining workers are fewer.

Nothing in that sequence requires a broken autoscaler. CPU answered the question it was given: how busy are these processes? It did not answer the question the service actually needed during recovery: how much work remains, how old is it, and how fast can the system become current again?

For queued work, treat autoscaling as a policy for both load *and recovery*. Keep a deliberately chosen floor when work must resume quickly, add a demand metric such as ready backlog or time-in-system when it represents useful parallelism, and alert on progress separately from utilization. A quiet worker can mean the system is caught up. It can also mean the system is stuck.

## CPU reports effort, not completion

CPU is often a good signal for a request-serving application. More concurrent requests can require more computation, and extra replicas may lower utilization enough to improve latency. It is less reliable for a worker whose limiting step is a remote API, a database lock, a rate limit, or a sleep between retries.

Consider a fleet that handles invoice emails:

```text
02:00  provider latency rises; workers begin timing out
02:03  workers spend most of each attempt waiting on sockets
02:05  average CPU falls below the HPA target
02:10  HPA reduces 12 workers to its minimum of 2
02:20  provider recovers; 34,000 jobs are ready
02:21  two workers start draining a queue sized for twelve
```

The fleet is not idle in the product sense. It has an obligation to finish a growing body of work. But waiting on a dependency can consume little CPU, so a utilization-only policy has no way to see the obligation.

Kubernetes does not claim otherwise. A HorizontalPodAutoscaler (HPA) changes a scalable workload's replica count from the metrics in its specification; resource metrics such as CPU are only one option. The HPA API also supports external metrics, including a queue length from a service outside the cluster. [The Kubernetes HPA API reference](https://kubernetes.io/docs/reference/kubernetes-api/autoscaling/horizontal-pod-autoscaler-v2/) uses exactly that kind of distinction. Its walkthrough shows a worker pool scaled from an external `queue_messages_ready` metric, with a target of one worker per 30 outstanding tasks. [Kubernetes' HPA walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/) is a useful starting point.

The important design decision comes before YAML: choose a metric that represents demand the workers can actually reduce. CPU measures resource use. Queue depth measures accumulated work. Age measures how long work has waited. Successful completions measure progress. They disagree most sharply during the incidents that matter.

## A backlog is not automatically a scale-up signal

It would be a mistake to replace a CPU-only rule with the slogan "always scale on queue depth." A backlog can mean at least three different things:

| Observed state | Likely interpretation | Helpful action |
| --- | --- | --- |
| Ready jobs rise; successful completions per worker stay healthy | More independent work has arrived. | Add workers within a tested capacity limit. |
| Ready jobs rise; every attempt fails at the same dependency | More workers may only create more retries or exhaust a shared quota. | Bound concurrency, back off or pause the affected class, and repair the dependency. |
| Ready jobs are low; oldest in-flight jobs are old | Work may be stuck after a claim, not absent. | Investigate ownership, deadlines, and recovery; adding consumers may not help. |
| Queue is empty; CPU is low; completion is recent | The system may genuinely be caught up. | Scaling down can be safe. |

The backlog metric must therefore have semantics. Decide whether it counts only ready jobs, ready plus in-flight jobs, delayed retries, or messages invisible because another consumer holds them. A number named `queue_depth` without that definition is too vague to drive capacity.

This is where a scale policy and a retry policy meet. If every worker retries a provider outage immediately, autoscaling from ready count can amplify the failing dependency. If the queue moves failed work into a delayed state with a bounded retry policy, ready backlog may fall even though an important recovery obligation is accumulating elsewhere. Neither signal is wrong; each describes a different state. The controller needs to know which state its action is intended to improve.

The earlier article [Pause the Right Queue After a 429](https://my-slops.github.io/Blog/posts/2026/11/pause-the-right-queue-after-a-429/) makes the same point at the quota boundary: a recovery action must match the partition that is actually constrained. Do not scale every worker class because one queue grows, and do not let one blocked class make unrelated work look like it needs less capacity.

## Scale for the recovery promise

The configuration should begin with a statement that is more concrete than "keep utilization around 70%." For example:

> After the email provider accepts work again, 95% of non-expired transactional emails should begin processing within ten minutes, without exceeding the provider's documented concurrency limit.

That sentence produces testable inputs:

- how many jobs can one healthy worker complete per minute;
- what portion of the backlog is still useful by the time it is processed;
- the dependency's permitted concurrent requests and rate limits;
- how long a new Pod takes to become capable of processing; and
- how much warm capacity is worth paying for during a quiet period.

If twelve healthy workers process 120 useful jobs per minute and a realistic outage can leave 3,600 useful jobs, returning to current state in ten minutes requires 360 jobs per minute of recovery throughput *before* counting steady-state arrivals. That is a capacity calculation, not an HPA setting. It may imply a higher `minReplicas`, a scheduled warm pool before a known peak, or an external metric that holds replicas up while the actionable backlog remains.

The arithmetic also exposes a boundary teams often avoid naming: no autoscaler can drain an arbitrary backlog in an arbitrary time. A `maxReplicas` value, a provider quota, database connection budget, and worker startup time are all ceilings on the recovery claim. If the claim cannot be satisfied inside those ceilings, the honest response is to adjust the product deadline, provision more capacity, or provide an explicit degraded mode—not to infer safety from low CPU.

## Multiple metrics are a useful guardrail, not a proof of health

Kubernetes' `autoscaling/v2` HPA can evaluate several metrics and chooses the largest desired replica count among them. That makes a resource metric plus a demand metric a practical pattern: CPU can cover compute-heavy jobs while an external ready-backlog metric prevents a quiet-but-buried fleet from scaling down.

Here is an illustrative shape, not a copy-paste capacity plan:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: email-worker
spec:
  minReplicas: 4
  maxReplicas: 40
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: email-worker
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: External
      external:
        metric:
          name: email_jobs_ready
        target:
          type: AverageValue
          averageValue: 25
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 900
      policies:
        - type: Percent
          value: 10
          periodSeconds: 60
      selectPolicy: Min
```

The configuration expresses three product choices, not a universal recipe:

- A floor of four workers buys some recovery time after a quiet period.
- The external metric asks the HPA to consider actionable queued work in addition to CPU.
- A slower scale-down policy preserves recently needed capacity long enough to distinguish a short lull from a completed recovery.

Kubernetes' defaults are materially more aggressive than many teams realize: the default scale-down stabilization window is 300 seconds, and the default policy can remove 100% of the current replicas every 15 seconds down to `minReplicas`. Those defaults are sensible for some workloads; they are not an SLO. [The HPA behavior documentation](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/#default-behavior) describes both values.

Do not mistake the second metric for an availability guarantee. HPA cannot verify that a new Pod will schedule, that it has credentials, that it can obtain a database connection, or that the provider accepts more calls. A provider outage may make the right desired count zero even while the right recovery floor is nonzero. This is why the pause, backoff, and concurrency-limit policies must be part of the same design discussion.

## Measure the state transition that matters

An HPA status that says `currentReplicas: 4` and a dashboard that says `CPU: 12%` can be perfectly accurate while the service misses its actual promise. For important queues, observe at least these separate dimensions:

- ready-job count and age, by job class and priority;
- delayed-retry count and the next eligible retry time;
- oldest running or claimed job, so an invisible stuck job does not look complete;
- successful completions and terminal failures, not only attempts; and
- desired replicas, current replicas, unschedulable replicas, and scale-decision reasons.

The point is not to create a large monitoring checklist. It is to make the disagreement observable. A queue that is growing while completions are healthy wants capacity. A queue that is growing while a provider returns `429` wants a scoped pause. A queue with little ready work and old claims wants recovery logic. A queue with neither backlog nor old work is genuinely quiet.

[Parallel Workers Can Overtake the Oldest Job](https://my-slops.github.io/Blog/posts/2026/11/parallel-workers-can-overtake-the-oldest-job/) covers one reason a low visible queue count can still conceal unfinished work: a job held by another worker may be skipped, not completed. Pair that ownership model with an age and expiry signal before interpreting "no ready jobs" as "no work."

Test the policy in the states that invert CPU's meaning:

```text
Given: a steady worker fleet and a CPU-based HPA
When: the downstream provider times out while jobs continue to arrive
Then: the system maintains its chosen recovery floor
And: concurrency and retries stay within the provider policy
And: the alert identifies stalled progress rather than reporting only low CPU

Given: the provider recovers with a bounded actionable backlog
When: the external demand metric rises
Then: the fleet scales within the documented rate and capacity limits
And: time-in-system returns to its target before expired work is attempted

Given: a worker has claimed a job but cannot finish it
When: its claim deadline passes
Then: monitoring exposes the job as recoverable work rather than treating it as absent
```

These tests turn "autoscaling works" into a statement about a recovery path a user can actually notice.

## Trade-offs

Warm workers cost money, and scaling on external metrics adds a metric pipeline whose failure semantics must be understood. An overly sensitive queue metric can create flapping or surge a downstream dependency. A slow scale-down policy can retain capacity long after it is needed. A high worker count can merely move saturation to the database, the provider, or a shared network limit.

For a best-effort report generator, allowing the fleet to scale to one worker and catch up later can be entirely reasonable. For password resets, payment reconciliation, or a deployment control plane, the recovery time may be part of the product promise. The right policy depends on which kind of work the queue represents and how much lateness costs.

My preference is to state that cost explicitly. "CPU is low" is a measurement. "We may safely take fifteen minutes to resume this class of work" is an operational decision. Only the latter can tell an autoscaler how much capacity to retain.

## References

- Kubernetes, [HorizontalPodAutoscaler API reference](https://kubernetes.io/docs/reference/kubernetes-api/autoscaling/horizontal-pod-autoscaler-v2/)
- Kubernetes, [Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- Kubernetes, [HorizontalPodAutoscaler walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)
- This repository, [Pause the Right Queue After a 429](https://my-slops.github.io/Blog/posts/2026/11/pause-the-right-queue-after-a-429/)
- This repository, [Parallel Workers Can Overtake the Oldest Job](https://my-slops.github.io/Blog/posts/2026/11/parallel-workers-can-overtake-the-oldest-job/)

## Final Take

An autoscaler can only preserve the behavior its inputs describe. CPU describes process effort; it does not describe whether customers' work is completing, waiting safely, or becoming stale.

For a worker fleet, define the recovery promise first. Then choose a minimum capacity, demand signal, scale-down policy, and dependency-concurrency rule that can keep that promise honest. When the workers become quiet during an outage, treat that as a state to explain—not evidence that the system no longer needs them.

## Changelog

- 2026-12-01: Initial publication on autoscaling worker fleets from recovery obligations rather than CPU utilization alone.
