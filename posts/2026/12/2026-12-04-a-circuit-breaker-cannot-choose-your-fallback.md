---
title: "A Circuit Breaker Cannot Choose Your Fallback"
date: "2026-12-04"
updated: "2026-12-04"
created_at: "2026-12-04T11:00:00-05:00"
published_at: "2026-12-04T11:00:00-05:00"
scheduled_at: "2026-12-04T11:00:00-05:00"
slug: "a-circuit-breaker-cannot-choose-your-fallback"
description: "Opening a circuit breaker stops an unhealthy dependency call. It does not establish whether the caller may return cached data, omit a capability, defer work, or fail closed. That is a product and safety contract."
summary: "A circuit breaker protects a dependency and the caller's resources by failing fast. The response after it opens still needs its own design: a stale value must carry age and scope, an omitted capability must be explicit, and a permission or money decision often must fail rather than invent a default."
tags: [reliability, distributed systems, api design, resilience, software engineering]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/a-circuit-breaker-cannot-choose-your-fallback/"
license: "MIT"
audience: "general"
reading_time: "7 min"
---

## TL;DR

A circuit breaker can decide not to call a dependency that is probably failing. It cannot decide what the caller is still allowed to claim or do without that dependency.

When a breaker opens, returning the last successful value, omitting a field, queuing work, showing a retryable error, and denying an action are different product behaviors. They have different safety properties. Treating them as a library fallback method hides that decision in the wrong place.

Design the degraded response before adding the breaker. Name the missing capability, preserve the age and source of any stale data, and fail closed when the dependency supplies an authorization, price, limit, or other fact that cannot be guessed safely.

## Failing fast is not the same as answering correctly

At 09:00, a shipping-rate provider begins timing out. A checkout service's circuit breaker opens after enough slow failures. New checkout requests no longer spend ten seconds waiting for a provider that is unlikely to respond.

That is a useful protection. It releases connections and request workers, reduces load on the provider, and gives the service a chance to recover. It does not answer the next question:

> What may the checkout page say about delivery now?

Here are four superficially convenient answers:

```text
1. Reuse a shipping quote from the customer's cart.
2. Show a generic "$5 shipping" amount.
3. Omit shipping and let the customer submit the order anyway.
4. Say that delivery options are temporarily unavailable and stop this checkout step.
```

Only one of those may be honest for a particular business. An old quote can be invalid after an address change. A generic amount can make the displayed total wrong. Letting an order proceed can create a costly reconciliation problem. A bounded refusal can be the right answer even though it is less available.

The breaker has no information to choose among them. It observes recent calls, failures, and timers. It does not know whether a result authorizes a payment, whether a number is advisory or contractual, or whether a later compensating action is possible.

That division is consistent with the pattern itself. The Circuit Breaker pattern is intended to stop repeatedly attempting an operation likely to fail and return quickly; its open state returns control to the application. [Microsoft's Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker) describes the breaker as a proxy around the operation, not an authority on the meaning of a replacement result.

## A fallback is a new response contract

The most dangerous fallback is one that looks identical to the successful response while carrying weaker evidence.

Suppose a profile API normally returns personalized recommendations from a ranking service. With the breaker closed:

```json
{
  "recommendations": ["p-12", "p-73"],
  "recommendationsStatus": "current"
}
```

If the ranking service is unavailable, an empty list can mean at least three incompatible things: the user has no recommendations, the system has not calculated them, or the client is not allowed to see them. Reusing the same shape with no status makes the downstream UI—or an agent acting on the response—guess which meaning applies.

A degraded response should preserve the distinction instead:

```json
{
  "recommendations": [],
  "recommendationsStatus": "unavailable",
  "retryAfterSeconds": 30
}
```

The field names are illustrative. The important property is that the fallback tells its consumer what changed. If cached data is served, carry the relevant `asOf` time or revision and the scope of the cache. If a capability is omitted, say it is omitted rather than representing absence as a known negative. If work is deferred, return an operation identity and a state that can later be reconciled.

This is not merely a UI concern. A downstream service may use an empty list to revoke access, choose inventory, calculate a report, or decide which tool an agent may call. A semantically weakened response that is syntactically indistinguishable from success turns a dependency outage into a silent decision bug.

## Classify the dependency by the consequence of being wrong

The right fallback follows the consequence, not the dependency's name.

| Dependency supplies | Often safe degraded behavior | Usually unsafe shortcut |
| --- | --- | --- |
| Cosmetic recommendations or a non-authoritative popularity count | Omit the component or serve an explicitly dated cached value. | Present a missing result as a true zero. |
| Search enrichment or analytics annotation | Return the core record with a visible partial-result state. | Claim the enrichment was evaluated and found nothing. |
| A non-binding delivery estimate | Preserve the last estimate only if its age, inputs, and non-binding status remain valid. | Treat an estimate for an old address or cart as a current commitment. |
| Price, tax, inventory reservation, or payment authorization | Reject or hold the action unless a separately defined, valid quote or reservation exists. | Invent a default price or accept an irreversible order on an unverified total. |
| Permission, revocation, fraud, or policy decision | Fail closed or use a documented, bounded authority that meets the policy. | Treat a missing decision as an allow. |
| An asynchronous side effect such as an email or webhook | Persist a durable intent and report pending work when that is part of the product. | Pretend the side effect happened because the request was accepted. |

The row about a durable intent is deliberately narrow. Persisting an outbox record can make a later delivery recoverable; it does not make the email already sent. [Starting a Job Is Not the Same as Finishing It](https://my-slops.github.io/Blog/posts/2026/10/starting-a-job-is-not-the-same-as-finishing-it/) covers the same distinction for asynchronous work. A fallback that turns "could not call the provider" into "completed" only moves the lie to the next system.

AWS's graceful-degradation guidance makes a related distinction: a simple, less-comprehensive response can be a valid degraded mode, while attempting to recompute the same result through an unrelated mechanism is a risky fallback strategy. [AWS Well-Architected: graceful degradation](https://docs.aws.amazon.com/wellarchitected/2023-04-10/framework/rel_mitigate_interaction_failure_graceful_degradation.html) The practical test is blunt: can the alternate path actually support the claim the response makes?

## Keep the breaker signal, the attempt outcome, and the response separate

These three facts are routinely collapsed into one `fallback()` callback:

1. **What happened to the dependency call?** It may have timed out, returned a particular error, or not been attempted because the breaker was already open.
2. **What state is the breaker in?** A breaker can open because of a previous window of failures even when the call that changed its state was attempted.
3. **What did this endpoint return?** It may have failed, used a cached snapshot, accepted durable pending work, or served a partial response.

They should be separately observable. Apache Camel's circuit-breaker component, for example, exposes distinct exchange properties for a fallback response, a short-circuited call, a rejected call, and a timeout; it notes that a call which opens the breaker was still attempted. [Apache Camel: Circuit Breaker](https://camel.apache.org/components/next/eips/circuitBreaker-eip.html) The exact library does not matter. The distinction does.

A metric named `fallback_total` cannot answer whether the dependency was protected, whether the user got stale data, or whether a safety-critical action was denied. Capture at least:

```text
dependency=shipping-rates
call_outcome=not_attempted | timeout | remote_error | success
breaker_state=open | half_open | closed
response_mode=unavailable | cached_snapshot | partial | deferred | rejected
snapshot_age_bucket=...       # only when cached data was served
```

This makes an incident legible. An increase in `not_attempted` means the breaker is protecting the dependency. An increase in `cached_snapshot` tells product and support which customers saw old information. An increase in `rejected` can be the correct outcome for a payment or policy action, but it should be visible as such.

## Do not reuse a fallback across operations with different authority

Libraries encourage reuse: one `fallbackMethod` for every exception, one generic `getOrDefault`, one cache wrapper around a client. Reuse is attractive until two callers need different things from the same dependency.

An identity service illustrates the problem. A marketing banner may gracefully hide a user's display name when the profile lookup fails. An administrator deleting an account may need the same service to confirm subject identity before continuing. Giving both paths `profileOrAnonymous()` creates an accidental policy: a dependency failure gets to decide which action is allowed.

Prefer boundaries that make the response contract part of the operation:

```text
getProfileForBanner()        -> may return name_unavailable
loadSubjectForDeletion()     -> requires an authoritative subject or stops
quoteDeliveryForDisplay()    -> may return dated estimate
authorizeOrderSubmission()   -> requires current price and policy inputs
```

The point is not to duplicate a network client. It is to prevent a transport-level fallback from smuggling an authorization or money decision past the call site that owns it.

This applies particularly to agents. A tool failure is not a generic instruction to "try something else"; the alternative may be outside the original tool's authority or may support a weaker claim. [A Tool Error Is an Instruction to Your Agent](https://my-slops.github.io/Blog/posts/2026/09/a-tool-error-is-an-instruction-to-your-agent/) explains why error classes need explicit next actions. A circuit-open error deserves the same care: it says a call was deliberately suppressed, not that an equivalent fact is available elsewhere.

## Test a degraded answer as a product behavior

Most circuit-breaker tests assert state transitions: after N failures the breaker opens, and after a timeout it probes again. Those tests are necessary, but they do not establish the behavior a caller receives while it is open.

Add examples at the endpoint boundary:

```text
Given: the shipping-rate breaker is open
When: a cart address changed since its last quote
Then: checkout does not display the prior quote as current
And: the customer receives the documented unavailable or retry state

Given: the recommendation breaker is open
When: a profile page loads
Then: the core profile remains available
And: recommendations are marked unavailable, not reported as empty

Given: the authorization dependency cannot provide a current decision
When: a request would export customer data
Then: the export is denied or visibly unavailable according to policy
And: no cached allow silently extends past its permitted freshness window
```

The third case is not a broad claim that every system must deny every outage. [Revocation Is a Latency Requirement](https://my-slops.github.io/Blog/posts/2026/10/revocation-is-a-latency-requirement/) explains why the security policy must name the allowed freshness bound. The test makes that boundary executable instead of relying on the breaker library's default behavior.

## Trade-offs

Explicit degraded states add response variants, UI decisions, monitoring dimensions, and documentation. Returning a dated snapshot may require retention, revision metadata, and cache invalidation discipline. Failing closed can reduce availability for legitimate users during a dependency incident. Durable deferral creates a later completion and reconciliation obligation.

Those are real costs. They are also the costs the fallback already has; hiding them behind a generic callback does not remove them. A compact application with one non-critical dependency may reasonably return a single retryable error. A system that accepts money, controls access, or drives autonomous actions needs a more precise answer.

My preference is to let the circuit breaker do one job well: stop wasteful calls. Let the endpoint that owns the product promise choose the degraded result, and make the difference visible to every consumer.

## References

- Microsoft Learn, [Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
- AWS Well-Architected Framework, [Implement graceful degradation](https://docs.aws.amazon.com/wellarchitected/2023-04-10/framework/rel_mitigate_interaction_failure_graceful_degradation.html)
- Apache Camel, [Circuit Breaker](https://camel.apache.org/components/next/eips/circuitBreaker-eip.html)
- This blog, [Starting a Job Is Not the Same as Finishing It](https://my-slops.github.io/Blog/posts/2026/10/starting-a-job-is-not-the-same-as-finishing-it/)
- This blog, [A Tool Error Is an Instruction to Your Agent](https://my-slops.github.io/Blog/posts/2026/09/a-tool-error-is-an-instruction-to-your-agent/)
- This blog, [Revocation Is a Latency Requirement](https://my-slops.github.io/Blog/posts/2026/10/revocation-is-a-latency-requirement/)

## Final Take

An open circuit breaker is evidence that calling a dependency is currently a bad bet. It is not evidence that a cached value is current, that an omitted field is empty, that deferred work is complete, or that a protected action is safe to allow.

Define the degraded answer where the business consequence is known. Then the breaker can protect the system without quietly changing the truth of its responses.

## Changelog

- 2026-12-04: Initial publication on separating circuit-breaker protection from fallback-response semantics.
