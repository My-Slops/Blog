---
title: "Polling Cannot Tell You Every State a Resource Had"
date: "2026-12-02"
updated: "2026-12-02"
created_at: "2026-12-02T10:00:00-05:00"
published_at: "2026-12-02T10:00:00-05:00"
scheduled_at: "2026-12-02T10:00:00-05:00"
slug: "polling-cannot-tell-you-every-state-a-resource-had"
description: "Polling observes snapshots. If a system must react to every transition, it needs an ordered change contract and a checkpoint, not a faster GET loop."
summary: "A resource can move from A to B and back to A between polls. Decide whether consumers need current state, evidence of any change, or every transition, then give them the matching interface."
tags: [distributed systems, API design, reliability, event systems, developer tooling]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/polling-cannot-tell-you-every-state-a-resource-had/"
license: "MIT"
audience: "general"
reading_time: "6 min"
---

## TL;DR

Polling answers a precise but limited question: *what representation did the server return at the moment of this request?* It cannot prove what happened between two requests.

That distinction matters when a consumer must react to a temporary state, preserve an audit trail, or perform work once per change. A resource can move from `pending` to `approved` and back to `pending` between polls. A later `GET` can honestly return the same JSON and the same apparent state as the earlier one. No shorter interval turns that pair of snapshots into a history.

Use polling when the product needs the latest state. Use a versioned event feed, an outbox, or change-data capture when it needs transitions. Those are different contracts, with different storage and recovery costs.

## Context

Consider an account-review worker that polls every minute:

```text
10:00:00  GET /reviews/42  -> { "status": "pending" }
10:00:18  reviewer approves review 42
10:00:31  reviewer reopens review 42
10:01:00  GET /reviews/42  -> { "status": "pending" }
```

For a screen that only needs to show the current status, this is fine. The screen missed nothing it promised to display.

For a system that must create a compliance record whenever a review is approved, it is a failure. The two poll responses establish only that `pending` was observed twice. They do not establish that the resource was unchanged, nor do they contain the approval transition the consumer needs.

The subtle mistake is to choose a snapshot API and then quietly give it event-stream responsibilities. Faster polling reduces the interval in which a transition can be missed; it does not remove the interval. A request can fail, a client can pause, a deployment can stall the worker, and a state can change twice between any two successful reads.

## The contract has to name what the consumer needs

Three requirements are often collapsed into “keep this in sync.” They should lead to different interfaces.

| Consumer need | A suitable contract | What it does not promise |
| --- | --- | --- |
| Show the latest value | `GET` with a current representation, optionally an ETag | Every intermediate state |
| Notice that something changed | Monotonic revision or change token | A complete description of each transition unless the server retains it |
| Process every meaningful transition | Ordered event records plus a durable cursor | Exactly-once delivery or an infinite retention window |

HTTP validators fit the first row. RFC 9110 defines an `ETag` as a validator for the selected representation at the conclusion of handling the request; conditional requests compare a prior representation with the current one. That is valuable for cache validation and avoiding lost updates. It is not a statement that a client has received every representation that existed in between. [RFC 9110, sections 8.8 and 13](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.8) deliberately describe current representation validation, not an event log.

Even a strong ETag does not turn the endpoint into a history API. If its value at 10:00 is `"r17"` and its value at 10:01 is `"r19"`, the client can tell that its previous representation is stale. It still does not know whether `r18` was a permission change, a status change, a corrected typo, or a transient state that was reversed. That information exists only if the server records and exposes it.

## Do not infer events by diffing snapshots

This tempting design is brittle:

```text
poll current state -> compare with last saved state -> synthesize an event
```

It works only for changes that happen to be visible at a poll boundary. It has no way to distinguish these histories:

```text
observed at 10:00: pending

history A: pending -> approved -> pending
history B: pending -> pending

observed at 10:01: pending
```

The snapshots are identical. Any “approval event” inferred from them would be invented; the real approval in history A would be absent.

Diffing also makes recovery ambiguous. After a consumer crash, it can fetch the current state, but it cannot reconstruct what should have been processed while it was down. Re-running from a saved copy of the last snapshot merely repeats the same loss of information.

If the only requirement is eventual convergence, this trade-off can be excellent. Search indexes, derived counters, and cache refreshes often want a current target state, not a replay of every edit. State-based reconciliation is simpler to operate than a durable event pipeline. The important thing is to say so explicitly: “make the projection equal to the latest source state” is not the same promise as “handle every source transition.”

## Record the transition where the state changes

When an action must survive a consumer outage, record a change identity transactionally with the state it describes. An application outbox is one common shape. This PostgreSQL-style transaction increments the state version and stores the corresponding event together:

```sql
begin;

with changed as (
  update reviews
  set status = 'approved', version = version + 1
  where id = :review_id and status = 'pending'
  returning id, version
)
insert into review_events (review_id, version, event_type, payload, created_at)
select id, version, 'review.approved',
       jsonb_build_object('review_id', id, 'version', version), now()
from changed;

commit;
```

The consumer reads events after its saved cursor and persists its new cursor only after its own effect is durable. It must still tolerate duplicates: a crash after the effect but before the cursor checkpoint can cause the same event to be delivered again. The event ID or `(review_id, version)` is therefore part of the consumer's idempotency boundary, not a decorative field.

This is also why an in-memory callback after `commit` is not an equivalent substitute. A process can crash in the gap between committing the status and publishing the callback. The state is then real, but the transition is not durably available to the consumer that needed it.

Database change streams can provide a different implementation of the same essential contract. PostgreSQL logical decoding, for example, extracts persistent table changes from the write-ahead log into a stream; its replication slots retain a position for a consumer. PostgreSQL also documents an important recovery detail: after a crash, a slot can emit recent changes again, so consumers must make repeated handling safe. [PostgreSQL logical decoding concepts](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html) This is the practical cost of recovering transitions rather than sampling state: cursors, retention, and duplicate handling become real parts of the system.

## Bridge the snapshot and stream deliberately

New consumers often need both an initial state and subsequent changes. A naive sequence has a gap:

```text
1. Read every current row.
2. Start consuming changes.
```

Any write after step 1 and before step 2 can be absent from both inputs. Reversing the order can produce duplicates or an inconsistent initial view instead.

The correct handoff depends on the technology, but it needs an explicit boundary: acquire a position, read a snapshot associated with that position, then consume changes after it. PostgreSQL's exported snapshot support exists for this purpose: a snapshot can show database state after which the slot includes all changes, allowing a new replica to be initialized without losing changes. [PostgreSQL logical decoding concepts](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html#LOGICALDECODING-EXPLANATION-SLOTS)

For an outbox table, the equivalent might be a monotonically allocated event ID and a transactionally recorded high-water mark. For a vendor API, it might be an opaque continuation token whose documented semantics cover the initial listing. If the source cannot provide a boundary, be honest about the remaining race. A faster worker is not a correctness proof.

## Choose the cheaper promise on purpose

An event contract is not automatically more mature. It can retain data indefinitely, pressure storage when consumers lag, expose ordering questions across entities, and demand replay and idempotency tests. PostgreSQL cautions that inactive replication slots retain resources and can become operationally dangerous; an outbox also needs retention and a lag policy. [PostgreSQL logical decoding concepts](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html#LOGICALDECODING-EXPLANATION-SLOTS)

Use snapshots when missing intermediate states has no product consequence. Use an event stream when a transition itself is a fact that another system must act on or retain. Do not pay for the latter merely because polling feels inelegant, and do not claim the former supplies it because the polling interval is short.

[The First Row May Not Be the First Fact](https://my-slops.github.io/Blog/posts/2026/11/the-first-row-may-not-be-the-first-fact/) makes a related distinction for database order: a row's convenient position is not automatically the ordering contract the product needs. Here, a resource's current shape is not automatically the history a consumer needs.

## References

- IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.8)
- PostgreSQL, [Logical Decoding Concepts](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html)
- This blog, [The First Row May Not Be the First Fact](https://my-slops.github.io/Blog/posts/2026/11/the-first-row-may-not-be-the-first-fact/)

## Final Take

Polling gives you samples of a resource's present. It does not give you the path that produced that present.

Before building a watcher, name the promise: latest state, evidence of change, or every transition. Then make the source expose the cursor, history, and recovery boundary that promise requires. Otherwise the system will eventually mistake an unobserved transition for one that never happened.

## Changelog

- 2026-12-02: Initial publication on the distinction between state sampling and transition delivery.
