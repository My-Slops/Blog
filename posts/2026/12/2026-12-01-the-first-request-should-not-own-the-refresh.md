---
title: "The First Request Should Not Own the Refresh"
date: "2026-12-01"
updated: "2026-12-01"
slug: "the-first-request-should-not-own-the-refresh"
description: "Request coalescing prevents duplicate cache fills, but a shared operation should not inherit the cancellation deadline of whichever caller happened to arrive first. Give waiters their own deadlines and give the shared refresh a separate, bounded lifetime."
summary: "A coalesced cache fill, token refresh, or metadata lookup has two lifetimes: each caller's willingness to wait and the service's bounded obligation to produce a reusable result. If the first caller owns both, one disconnect can turn a useful shared refresh into a coordinated failure."
tags: [caching, reliability, concurrency, api design, software engineering]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/the-first-request-should-not-own-the-refresh/"
license: "MIT"
audience: "general"
reading_time: "8 min"
---

## TL;DR

At 10:00:00, the first request for a cold cache key starts a refresh. At 10:00:00.050, fifty more requests join it. At 10:00:00.100, the first client closes its browser tab, so the server cancels that request context. If the refresh used that context, all fifty callers can now receive the first caller's cancellation instead of the value they were waiting for.

Deduplicating work and deciding how long that work should live are separate design problems. Let every caller stop waiting when *its* deadline passes. Let the shared operation have a deliberately chosen timeout, cancellation rule, and cacheability policy of its own. The first request is a convenient way to start shared work; it is rarely entitled to own it.

## Request collapsing creates a small shared system

When many callers need the same slow, safe-to-share value, running every copy is wasteful. HTTP caching explicitly permits a cache to combine multiple incoming miss requests into one request to the origin; the specification calls this “collapse requests.” [RFC 9111](https://datatracker.ietf.org/doc/html/rfc9111#section-4) describes it as a way to reduce origin and network load.

Application code often implements the same idea for a profile lookup, configuration read, JWKS refresh, or derived artifact:

```text
cache key: tenant-42:pricing-plan

request A  ─┐
request B  ─┼── one refresh ──> origin
request C  ─┘
```

That diagram has more policy than it first appears to. There are now two kinds of participant:

- A **waiter** needs an answer before its own request deadline.
- A **shared operation** may be worth completing even if one waiter has left, because a remaining waiter—or the cache—can still use the result.

Conflating them makes arrival order a reliability property. The caller that happens to win the race to the empty cache key supplies the context, credentials, trace, and cancellation signal for everyone who arrives later. A load balancer timeout, client disconnect, or short endpoint-specific deadline can therefore abort work that other callers would happily wait for.

Go's [`singleflight`](https://pkg.go.dev/golang.org/x/sync/singleflight) is intentionally small: it ensures that only one execution is in flight for a key and duplicate callers receive the same result. Its `Do` function accepts a `func() (any, error)`, not a lifetime policy. That is the right division of responsibility, but it means the application must choose what context the function uses.

## The failure often hides behind a good optimization

This shape looks natural:

```go
func (s *Service) pricingPlan(ctx context.Context, tenantID string) (Plan, error) {
	value, err, _ := s.refreshes.Do("plan:"+tenantID, func() (any, error) {
		return s.fetchAndCachePlan(ctx, tenantID)
	})
	if err != nil {
		return Plan{}, err
	}
	return value.(Plan), nil
}
```

It propagates the incoming context as Go normally recommends. The `context` package describes a context as carrying a deadline, cancellation signal, and request-scoped values across API boundaries. That is exactly what the code should do for work that belongs exclusively to this request.

The subtle change is sharing. `singleflight`'s duplicate callers wait for the original execution and receive the same result. If `fetchAndCachePlan` honors `ctx.Done()`, its fate now belongs to request A, even though requests B and C may have longer deadlines and the fetched plan may be valid to cache for ten minutes.

The bug is easy to misdiagnose because it usually presents as a small burst of ordinary cancellations:

```text
10:00:00.000  A starts refresh for tenant-42
10:00:00.050  B through Z join the same refresh
10:00:00.100  A disconnects; its context is canceled
10:00:00.101  origin call returns context canceled
10:00:00.102  B through Z receive the shared cancellation
10:00:00.110  the next request starts a second refresh
```

Nothing needs to be slow at the origin. A short-lived first request can make the cache appear flaky precisely when coalescing was meant to smooth a burst.

## Separate the wait from the refresh

For values that are both safe to share and useful to cache, make the operation lifetime explicit. In Go, `DoChan` lets a caller stop waiting on its own context while the shared function continues under a bounded service-owned context:

```go
func (s *Service) pricingPlan(ctx context.Context, tenantID string) (Plan, error) {
	result := s.refreshes.DoChan("plan:"+tenantID, func() (any, error) {
		refreshCtx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
		defer cancel()

		return s.fetchAndCachePlan(refreshCtx, tenantID)
	})

	select {
	case <-ctx.Done():
		return Plan{}, ctx.Err() // This caller is done; shared work may continue.
	case outcome := <-result:
		if outcome.Err != nil {
			return Plan{}, outcome.Err
		}
		return outcome.Val.(Plan), nil
	}
}
```

This is illustrative, not a universal helper. The important part is the ownership split:

| Decision | Owner | Example policy |
| --- | --- | --- |
| How long this HTTP request waits | The individual caller | 250 ms endpoint deadline |
| How long the refresh may use origin capacity | The service | 2 s maximum refresh timeout |
| Whether its result can be reused | The cache-key and authorization policy | Same tenant, representation, and permissions |
| When to abandon the refresh early | The coalescer | No waiters remain, or an explicit service budget is exhausted |

`context.Background()` in the example is not permission to create unbounded orphan work. It deliberately carries no request deadline or values. The refresh must receive a new timeout, and the service still needs concurrency limits, metrics, and a shutdown rule. If tracing, tenant identity, or a correlation identifier is needed, pass only the safe, intentional fields as function arguments or create a controlled operation context—do not quietly inherit the first request's whole bag of values.

Go also provides `context.WithoutCancel`, which preserves values while removing cancellation and deadline behavior. That can be useful in a narrow, carefully reviewed case, but it is a poor default for shared refreshes: request-scoped values can include identity or authorization assumptions that are invalid for another waiter. A fresh operation context forces the team to decide what the shared operation is actually allowed to know.

## Coalesce only work with the same answer

There is a reason this cannot be a generic “run one request in the background” pattern. Sharing one origin call means sharing its answer and its side effects.

Do not coalesce across callers when any of these differ materially:

- the tenant, principal, or authorization policy;
- requested fields, locale, feature cohort, or consistency requirement;
- the operation is a write, or it creates an externally visible reservation; or
- a result is only valid while the initiating request remains authorized.

The cache key is doing security work here, not just performance work. [The Cache Key Is a Privacy Boundary](https://my-slops.github.io/Blog/posts/2026/08/the-cache-key-is-a-privacy-boundary/) covers the same failure at storage time: a key that omits a response-defining identity can hand a correct response to the wrong reader. Coalescing with that key fails earlier, but it fails for the same reason.

Token refreshes deserve extra caution. A service-owned refresh may be correct for a server's own client credential, where all callers are asking for the same renewal. It is not automatically correct for an end-user credential that must stop being used when the user's session is revoked. “The refresh should survive this HTTP request” is a product and security claim, not a concurrency trick.

## Decide what happens when nobody is waiting

The strongest counterargument is valid: if every waiter has gone away, completing the refresh may waste capacity. The answer is not to let the first waiter decide by accident. The answer is to choose a policy.

For a low-cost, broadly reused configuration value, continuing to the bounded timeout can be sensible. The next request gets a warm cache, and a cancellation storm does not turn into a thundering herd. For an expensive query with little expected reuse, cancel when the last waiter leaves. For a sensitive or revocable result, make the authorization state part of the operation's validity and cancel or discard the result when it changes.

Those policies require the coalescer to track waiter count or to receive an explicit operation budget. A basic duplicate-suppression primitive does not make that choice for you. It only gives you one in-flight function per key.

There is another failure mode on the other side. A shared operation with no deadline can outlive every useful caller, consume all outbound connections, and keep retrying during an outage. [A Full Connection Pool Is an Admission Decision You Did Not Make](https://my-slops.github.io/Blog/posts/2026/11/a-full-connection-pool-is-an-admission-decision-you-did-not-make/) explains why capacity exhaustion is a policy even when no code contains an explicit admission decision. Detached refreshes need an equally explicit cap.

## Test the loser and the follower

Most tests prove that one request can fill a cache. The interesting test has two callers with different deadlines:

```text
Given: a cold, shareable cache key and a coalescer
And: request A starts the refresh with a 100 ms deadline
And: request B joins it with a 1 s deadline
When: A is canceled after the origin request has started
Then: B receives the origin result if it completes within the shared refresh budget
And: A receives its own cancellation
And: only one origin call was made
```

Then test the inverse:

```text
Given: no waiter remains
When: the service policy says to abandon the refresh
Then: the origin call is canceled and the key becomes eligible for a later refresh
And: no partial or unauthorized result enters the cache
```

Instrument the distinction, too. Count callers that abandoned a wait separately from shared operations that timed out, succeeded, failed at the origin, or were canceled because the last waiter left. A graph of “context canceled” without that split makes a client leaving, a coalescer decision, and a dependency failure look identical.

## Trade-offs

Separate operation lifetimes add state and policy. A service can keep doing work after a caller no longer cares; under sustained load, that may be the wrong cost. Tracking waiters must be race-safe, and a process restart still ends in-process work. A distributed coalescer adds leases, duplicate ownership, and expiry concerns that a local primitive avoids.

For a fast query with low fan-out, skip coalescing entirely. The complexity is not earned merely because a cache exists. For a hot, expensive, safe-to-share miss path, however, the split prevents a random client deadline from becoming an outage amplifier.

My preference is to treat a coalesced operation as its own small resource owner. Give it a key that proves the answer is shareable, a deadline that reflects its value, and cancellation rules that name who is allowed to stop it. The request that arrived first should influence none of those by coincidence.

## References

- IETF, [HTTP Caching (RFC 9111), section 4](https://datatracker.ietf.org/doc/html/rfc9111#section-4)
- Go project, [`singleflight` package documentation](https://pkg.go.dev/golang.org/x/sync/singleflight)
- Go project, [`context` package documentation](https://pkg.go.dev/context)
- This repository, [The Cache Key Is a Privacy Boundary](https://my-slops.github.io/Blog/posts/2026/08/the-cache-key-is-a-privacy-boundary/)
- This repository, [A Full Connection Pool Is an Admission Decision You Did Not Make](https://my-slops.github.io/Blog/posts/2026/11/a-full-connection-pool-is-an-admission-decision-you-did-not-make/)

## Final Take

Request coalescing promises that callers can share work. It does not imply that one caller's deadline is the deadline for all of them.

Keep caller cancellation local to the caller. Give the shared operation a bounded lifetime and a shareability rule that you can explain. That turns a lucky optimization into a reliable piece of infrastructure.

## Changelog

- 2026-12-01: Initial publication on separating waiter cancellation from coalesced-refresh lifetime.
