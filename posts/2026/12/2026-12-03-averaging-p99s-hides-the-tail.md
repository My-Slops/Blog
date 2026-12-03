---
title: "Averaging p99s Hides the Tail"
date: "2026-12-03"
updated: "2026-12-03"
created_at: "2026-12-03T10:00:00-05:00"
published_at: "2026-12-03T10:00:00-05:00"
scheduled_at: "2026-12-03T10:00:00-05:00"
slug: "averaging-p99s-hides-the-tail"
description: "A percentile is a position in a population, not an average-shaped measurement. If a service needs a fleet-level tail-latency SLO, preserve and aggregate a distribution before calculating the percentile."
summary: "Averaging per-instance p99s—weighted or unweighted—does not produce the fleet p99. Aggregate histogram buckets over the population that shares an SLO, then calculate the quantile and retain enough bucket resolution to make that estimate useful."
tags: [observability, reliability, performance, metrics, software engineering]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/averaging-p99s-hides-the-tail/"
license: "MIT"
audience: "general"
reading_time: "6 min"
---

## TL;DR

`p99` is not a measurement that survives averaging. It is a position within a particular population of requests.

If one replica receives most traffic and another receives a small, slow slice, averaging their p99s can either exaggerate or conceal the fleet tail. Weighting those values by request count does not repair the calculation. To answer a fleet-level latency question, retain an aggregable distribution—usually histogram buckets—combine the buckets for the population that shares the objective, and only then calculate the percentile.

That fixes the arithmetic, not every observability problem. Bucket boundaries limit the precision of the estimate, and a fleet p99 can still hide a bad tenant, route, region, or error class. The population has to be a deliberate product decision.

## The dashboard is answering a different question

Suppose a checkout service has two replicas during a five-minute window.

| Replica | Requests | Latency distribution | Its p99 |
| --- | ---: | --- | ---: |
| A | 1,000 | 990 at 10 ms; 10 at 1 s | 10 ms |
| B | 10 | 10 at 500 ms | 500 ms |

Using the nearest-rank convention, replica A's 99th-percentile request is still one of the 990 fast requests. Replica B's p99 is 500 ms.

Two tempting dashboard calculations now produce two different, wrong numbers:

```text
unweighted average: (10 ms + 500 ms) / 2 = 255 ms
request-weighted average: (1,000 × 10 ms + 10 × 500 ms) / 1,010 ≈ 15 ms
```

Across the actual fleet population there are 1,010 requests. The 99th-percentile position is request 1,000 when ordered by latency. It is a 500 ms request. The real fleet p99 is therefore 500 ms under the same convention.

Neither average failed because its author forgot a weight. It failed because each replica's p99 discarded almost all of the information needed to reconstruct the combined distribution. A percentile says, “this value sits at a particular rank *within this group*.” It is not a value whose mean has a fleet-level percentile interpretation.

The distinction matters most when traffic is uneven—which is ordinary. Load balancing changes, a hot partition, a cold cache, a regional incident, or one slow upstream can all create groups with different volumes and different tails. A calm-looking average of local p99s can be an artifact of the aggregation, not evidence that users are getting calm latency.

## Aggregate the distribution before the quantile

For the example above, imagine every replica records the same cumulative histogram boundaries:

| Upper bound | A: requests at or below bound | B: requests at or below bound | Fleet total |
| --- | ---: | ---: | ---: |
| 10 ms | 990 | 0 | 990 |
| 500 ms | 990 | 10 | 1,000 |
| 1 s | 1,000 | 10 | 1,010 |

The combined buckets retain enough information to locate the 99th-percentile request in the 500 ms bucket. The number arises from the fleet population rather than from a summary of two already-compressed local populations.

This is why Prometheus distinguishes summaries from histograms. A summary can expose quantiles calculated in the instrumented process, but Prometheus documents that those quantiles cannot be aggregated across replicated workers. A histogram records bucket counts, which can be aggregated before the quantile is estimated. [Prometheus's histogram and summary guidance](https://prometheus.io/docs/practices/histograms/) makes this distinction explicitly.

For a classic Prometheus histogram, a service-wide p99 query commonly has this shape:

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(http_request_duration_seconds_bucket{
      service="checkout",
      route="/pay"
    }[5m])
  )
)
```

`rate()` turns cumulative bucket counters into observations for the chosen window. `sum by (le)` combines corresponding buckets across instances while retaining the bucket boundary that `histogram_quantile()` needs. The quantile is then estimated once, over the aggregate. Prometheus documents this ordering and shows the analogous query for native histograms. [Its `histogram_quantile()` reference](https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile) also notes that classic-histogram aggregation must keep the `le` label.

The superficially similar query below answers a different question:

```promql
avg(http_request_duration_seconds{quantile="0.99", service="checkout"})
```

It averages local summary quantiles. It does not calculate the 99th percentile of all checkout requests. It may still be useful as a diagnostic—"what does a typical replica report?"—but it should not back a fleet latency objective while being labeled as one.

## Choose the population before writing the query

“Fleet p99” sounds objective only until a service has more than one kind of request. Combining every request can turn a useful user-facing objective into an average of incompatible experiences.

For example, an interactive `POST /pay` and a nightly `GET /exports/:id` may legitimately have different budgets. An authenticated request and a rejected request can follow substantially different paths. A global percentile can also allow a large, fast region to overwhelm the tail of a smaller region where an important customer is failing.

Before removing labels in an aggregation, decide what claim the result should support:

| Claim | Population to retain | A plausible alert or dashboard |
| --- | --- | --- |
| “Checkout is slow for users” | route, region, response class as appropriate | p99 for `/pay` in each serving region |
| “One pod is pathological” | instance | p99 per instance, compared with peers |
| “The upstream client is degrading” | dependency and operation | p99 of one dependency operation |
| “The whole service is over capacity” | a deliberately compatible request class | fleet p99 plus request rate and saturation |

The table is not an argument to preserve every label. High-cardinality labels such as request ID, user ID, or raw URLs make a metric system less useful, not more. [Keep Request IDs Out of Metrics](https://my-slops.github.io/Blog/posts/2026/10/keep-request-ids-out-of-metrics/) covers that failure mode. It is an argument to keep the dimensions that define the promise being measured, and to use traces or logs for individual requests.

A single aggregate can be useful for an executive SLO, but it should not replace segmented views. A healthy global p99 alongside a broken region is a reason to inspect the grouping, not a reason to declare the incident over.

## Histograms trade exactness for an answer you can combine

Histogram quantiles are estimates. With classic buckets, the query knows how many observations landed in a range, not their exact values. Prometheus interpolates within the bucket containing the quantile; its documentation describes the interpolation assumptions and special cases. [The query-function reference](https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile) is worth reading before treating `427 ms` as more precise than the bucket layout permits.

That is not an argument for a bucket per millisecond. More buckets cost memory, cardinality, CPU, and remote-write bandwidth. The practical choice is to place boundaries around decisions:

```text
50 ms, 100 ms, 200 ms, 300 ms, 500 ms, 750 ms, 1 s, 2 s, 5 s
```

If the product promise is “99% of payment attempts complete below 300 ms,” a boundary at 300 ms lets a ratio query answer the threshold directly, with no percentile interpolation:

```promql
sum(rate(http_request_duration_seconds_bucket{
  service="checkout", route="/pay", le="0.3"
}[5m]))
/
sum(rate(http_request_duration_seconds_count{
  service="checkout", route="/pay"
}[5m]))
```

Use the percentile when its rank-based statement is what the product needs. Use a threshold ratio when the promise itself is threshold-shaped. Both should be calculated over the same intentionally defined population.

OpenTelemetry makes the representation trade-off similarly explicit: a histogram carries a count, sum, and optional bucket counts for a population over a time window, while its `Summary` point type is legacy because such points cannot always be merged meaningfully. [OpenTelemetry's metrics data model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/) is a useful cross-vendor reminder that this is a property of the data, not a Prometheus query quirk.

## Keep the local view, but label it honestly

Per-instance percentiles are still valuable. They help find a single pod with a bad connection pool, a noisy neighbor, a stuck garbage collector, or an uneven shard. The mistake is not emitting them; it is promoting their arithmetic mean into a customer-facing claim.

There are also cases where a local summary is sufficient: a single process with no aggregation requirement, a short-lived debugging metric, or a library constraint where approximate fleet quantiles are not an operational decision. In that case, document the scope. “Per-process p99” is an honest metric. “Service p99” is not, unless the metric was actually formed from the service population.

Native histograms can simplify aggregation and improve resolution trade-offs, but migration is not mandatory for the underlying discipline. Classic histograms work when their boundaries, labels, and query are chosen deliberately. What matters is preserving a mergeable distribution until the point where the question has been fully specified.

## References

- Prometheus, [Histograms and summaries](https://prometheus.io/docs/practices/histograms/)
- Prometheus, [`histogram_quantile()` query function](https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile)
- OpenTelemetry, [Metrics data model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/)
- This blog, [Keep Request IDs Out of Metrics](https://my-slops.github.io/Blog/posts/2026/10/keep-request-ids-out-of-metrics/)

## Final Take

A p99 is a statement about a population. Once it has been calculated locally, the information needed to form a different population's p99 is gone.

Keep a distribution until after you have decided which requests belong together. Then aggregate its buckets, calculate the tail once, and expose the smaller populations that the fleet number could otherwise hide.

## Changelog

- 2026-12-03: Initial publication on aggregating tail-latency distributions rather than local percentiles.
