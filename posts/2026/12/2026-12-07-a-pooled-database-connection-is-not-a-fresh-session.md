---
title: "A Pooled Database Connection Is Not a Fresh Session"
date: "2026-12-07"
updated: "2026-12-07"
created_at: "2026-12-07T10:00:00-05:00"
published_at: "2026-12-07T10:00:00-05:00"
scheduled_at: "2026-12-07T10:00:00-05:00"
slug: "a-pooled-database-connection-is-not-a-fresh-session"
description: "A pool reuses live database sessions, not empty query channels. A session-level setting, temporary object, lock, or identity change needs an explicit lifetime and a test that proves the next borrower cannot inherit it."
summary: "Treat checkout from a database pool as an ownership transfer of existing server state. Use transaction-scoped settings where possible, reset the right state when returning a connection, and test consecutive borrowers on the same backend."
tags: [databases, reliability, software architecture, testing, developer tooling]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/a-pooled-database-connection-is-not-a-fresh-session/"
license: "MIT"
audience: "general"
reading_time: "8 min"
---

## TL;DR

A database connection pool does not hand each request a blank database. It hands it a live server session that may have executed somebody else's commands moments ago.

That distinction matters whenever application code changes session state: a timeout, time zone, `search_path`, role, temporary table, prepared statement, listener, or advisory lock. PostgreSQL's ordinary `SET` persists for the session after its transaction commits. If a pool returns that session to circulation without a reset, a later and unrelated borrower can inherit the change.

Prefer the smallest lifetime that matches the requirement. Put request-specific settings in an explicit transaction with `SET LOCAL`; make connection initialization and reset behavior a deliberate part of pool configuration; and test two logical borrowers on one physical backend. A pool is a capacity mechanism, but it is also a state-reuse mechanism.

## The timeout that belonged to yesterday's request

Imagine an endpoint that runs a best-effort administrative report. To avoid tying up the database, its handler executes:

```sql
set statement_timeout = '200ms';
select * from expensive_report(...);
```

The query finishes and the client returns its connection to the pool. A normal customer request later checks out the same PostgreSQL backend and runs a query that legitimately needs 300 milliseconds. It now fails with a timeout chosen for the report.

Nothing needs to be concurrently wrong for this to happen. The report made a session-scoped change, and the next request reused that session.

PostgreSQL documents `SET` as affecting the current session. If it is committed inside a transaction, its effect remains until the session ends or another `SET` overrides it. [`SET LOCAL`](https://www.postgresql.org/docs/current/sql-set.html), by contrast, lasts only through the current transaction and is undone by either `COMMIT` or `ROLLBACK`.

The safer version therefore has a boundary the database can enforce:

```sql
begin;
set local statement_timeout = '200ms';
select * from expensive_report(...);
commit;
```

`SET LOCAL` outside a transaction is not a substitute: PostgreSQL warns and the setting has no useful lasting effect because the implicit transaction has already ended. The transaction in the example is doing more than grouping commands. It gives the setting an owner and an expiration point.

## A session is more than its current query

It is easy to miss this because most application code uses a connection as if it were a stateless RPC channel: acquire, query, release. PostgreSQL backends are sessions with state that survives a successful statement. Configuration is only one category.

| State left behind | A later borrower can observe or suffer |
| --- | --- |
| `statement_timeout`, `TimeZone`, or `search_path` | Different failure timing, date interpretation, or object resolution. |
| Temporary tables and `ON COMMIT` behavior | A name collision or unexpected data/object lifetime. |
| Prepared statements and cached plans | A driver- or pool-specific reuse assumption that may not hold after a topology change. |
| `LISTEN` registrations or advisory locks | A notification or lock associated with work that has already ended at the application layer. |
| Session authorization or role-related settings | A serious authorization boundary if the application assumes each checkout starts as the base identity. |

This is not an argument that every one of those features is unsafe. A dedicated connection can intentionally hold a listener. A worker may intentionally keep prepared statements. The failure is leaving the lifetime implicit, then treating a checkout as if it created a new session.

PostgreSQL supplies [`DISCARD ALL`](https://www.postgresql.org/docs/current/sql-discard.html) for a full reset: it closes cursors, resets configuration and session authorization, deallocates prepared statements, unregisters listeners, releases advisory locks, and discards temporary state. It cannot run inside a transaction, and it is not free. Those details make it a useful reset boundary—not a command to scatter after every query.

## The pool's promise determines the remedy

There are three different designs that are often collapsed into “we use pooling.” They give different guarantees.

**A long-lived application pool** keeps a database session attached to a process but lends it to many operations. Here, the application or pool needs a checkout/return contract. It might issue a reset before reuse, destroy a connection after a suspected state leak, or forbid non-transactional session changes in ordinary request code.

**Session pooling** keeps a backend attached to one client connection for that client's lifetime. The client can use session features, but the pool must still clean up before reassigning the backend to a different client.

**Transaction pooling** assigns a backend only for a transaction, then may use a different backend for the next transaction. This makes transaction-scoped state a natural fit, but it is not a transparent performance switch. PgBouncer's [feature map](https://www.pgbouncer.org/features.html) explicitly marks session `SET`/`RESET`, `LISTEN`, `PREPARE`, session-level advisory locks, and several temporary-table patterns as unsupported in transaction pooling. An application relying on one of them needs a different design, a dedicated connection, or session pooling.

The practical question is not “which pool has the best defaults?” It is: *which database state is allowed to cross this release boundary, and who removes the rest?*

For most request handling, a compact policy works well:

1. Set invariant connection properties at creation time, in one place.
2. Use an explicit transaction plus `SET LOCAL` for per-operation configuration, tenant context, or a bounded timeout.
3. Reserve session features for code that holds a dedicated connection and owns its cleanup.
4. Configure or implement a reset-on-return path for state that cannot be made transactional.

The exact reset query depends on the pool and driver. Some pools deliberately reset connections; some only do so in particular modes; some leave the choice to the caller. Verify the behavior in the version and mode actually deployed. Do not infer it from the fact that a local test used a new connection every time.

## Put request identity inside a transaction

The authorization case deserves more care than a reporting timeout. Some PostgreSQL applications put an application identity in a custom setting and let row-level security policies read it. That can be reasonable, but a session-scoped identity is the wrong default for a multiplexed request path.

The desired contract is closer to this pseudocode:

```text
begin transaction
set local app.current_tenant = authenticated_tenant_id
run only queries that enforce the tenant predicate or RLS policy
commit or rollback
release connection
```

The important property is that the database's transaction outcome removes the identity even on an error path. Relying on application code to issue a compensating `RESET` is fragile: an exception, cancellation, timeout, or early return is exactly where cleanup is most likely to be skipped.

This does not magically make authorization correct. The setting must still come from authenticated server-side context, not a client header; every relevant query and policy must use it correctly; and background work needs its own explicit identity. But transaction-scoping prevents one completed request from silently donating its identity to the next borrower.

The same pattern applies to `search_path`, lock and statement timeouts, read-only mode, and other behavior chosen for a particular operation. A scope that ends in the database is more reliable than a cleanup convention maintained in every application branch.

## Test two borrowers, not one happy query

Most database tests acquire a connection, run an assertion, and close the test. That does not exercise the failure boundary. Add a test that makes reuse observable.

For a PostgreSQL-backed service, the shape can be as small as this:

```text
Given: a pool with exactly one available physical connection
When: request A checks it out, records pg_backend_pid(), and sets a request-specific value
And: request A commits and releases the connection
Then: request B checks it out and receives the same pg_backend_pid()
And: request B observes the documented baseline, not request A's value
```

For a timeout, request B can `SHOW statement_timeout`. For a tenant setting, it can call `current_setting('app.current_tenant', true)` and expect no value before its own transaction establishes one. For temporary objects, it can assert their absence. The purpose is not to assert that every backend state has been erased in every test; it is to turn the pool's cleanup promise into an executable boundary.

Use a test configuration that actually permits reuse. A pool with many connections or a test runner that recreates the database client for each case can make the test pass while never exercising the shared session. `pg_backend_pid()` is a useful diagnostic here because it identifies the server process, not merely the application-side client object.

Also test the unhappy exit. Force the first operation to throw after setting its scoped value and before its ordinary cleanup. If the value was `SET LOCAL` inside the transaction, a rollback should restore the baseline. If the design depends on a pool reset hook, the test should establish that the hook still runs after the error path.

This is the same testing boundary discussed in [Your Test Database Has Different Semantics](https://my-slops.github.io/Blog/posts/2026/12/your-test-database-has-different-semantics/): use the engine and execution model that implements the promise. A fake connection cannot demonstrate how a real server session behaves after reuse.

## Resetting everything has a cost

The strongest counterargument is practical: a full reset can remove useful prepared statements and temporary state, add round trips, and make a fast pool slower. That is real. A blanket `DISCARD ALL` after every operation can be an unnecessarily expensive answer to a smaller problem.

That is why I prefer scopes over scrubbing when possible. `SET LOCAL` has a narrow, well-defined cleanup cost because the transaction already defines the operation. A dedicated listener connection needs no aggressive per-request reset because its session state is intentional and it is not lent to arbitrary requests. A transaction pool can increase connection efficiency, but only after its feature restrictions are compatible with the application.

The wrong trade-off is optimizing reset overhead by leaving state ownership unspecified. If a setting is expensive to clean up, that is evidence that it may not belong on the shared request path in the first place.

## References

- PostgreSQL, [`SET`](https://www.postgresql.org/docs/current/sql-set.html)
- PostgreSQL, [`DISCARD`](https://www.postgresql.org/docs/current/sql-discard.html)
- PostgreSQL, [Client Connection Defaults](https://www.postgresql.org/docs/current/runtime-config-client.html)
- PgBouncer, [Feature compatibility by pooling mode](https://www.pgbouncer.org/features.html)
- This blog, [A Full Connection Pool Is an Admission Decision You Did Not Make](https://my-slops.github.io/Blog/posts/2026/11/a-full-connection-pool-is-an-admission-decision-you-did-not-make/)
- This blog, [Your Test Database Has Different Semantics](https://my-slops.github.io/Blog/posts/2026/12/your-test-database-has-different-semantics/)

## Final Take

Returning a connection to a pool is not the end of a session. It is the moment another operation may inherit it.

Treat session state as a resource with an owner, a scope, and a cleanup boundary. When a request needs a different database setting, make that difference expire with the transaction or prove that the pool restores the baseline. Otherwise, a connection pool is quietly coupling requests that the application believes are independent.

## Changelog

- 2026-12-07: Initial publication on database session state and connection-pool reuse.
