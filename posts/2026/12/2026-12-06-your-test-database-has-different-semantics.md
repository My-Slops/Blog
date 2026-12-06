---
title: "Your Test Database Has Different Semantics"
date: "2026-12-06"
updated: "2026-12-06"
slug: "your-test-database-has-different-semantics"
description: "A lightweight test database can be an excellent speed optimization, but it cannot prove behavior that depends on the production database's types, constraints, locking, isolation, or query engine. Test the promise where that promise is implemented."
summary: "Keep fast database substitutes for feedback, but identify the database properties your feature relies on and exercise those properties against the production engine. SQL syntax is not the contract; observable database behavior is."
tags: [testing, databases, software engineering, reliability, developer tooling]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/your-test-database-has-different-semantics/"
license: "MIT"
audience: "general"
reading_time: "7 min"
---

## TL;DR

An in-memory SQLite test that passes is useful evidence that application code can issue a particular sequence of SQL statements. It is not, by itself, evidence that PostgreSQL will enforce the same types, reject the same invalid writes, expose the same concurrent behavior, or choose a viable plan for the same workload.

That is not an argument to run every test against a remote production-sized database. It is an argument to place the test where the promise lives. If a feature relies on a PostgreSQL constraint, transaction behavior, extension, collation, index, or migration, include a repeatable PostgreSQL test for that property. Keep the faster substitute for the things it can actually establish.

The mistake is not using a test double. The mistake is letting it silently certify a production contract it does not implement.

## A passing query is a narrow result

Imagine an API that stores a customer's preferred contact channel:

```sql
create table customer_preferences (
  customer_id uuid primary key,
  channel text not null check (channel in ('email', 'sms', 'none')),
  changed_at timestamptz not null
);
```

The application test uses a lightweight local database. It inserts a preference, reads it back, and confirms that the handler returns `200`. That is a worthwhile test. It can catch a malformed query, a missing parameter, an incorrectly mapped row, or a broken handler branch in milliseconds.

But it has not necessarily tested the properties that make the schema useful:

- Does the deployed migration create the intended `CHECK` constraint on the production engine?
- Does an invalid UUID, timestamp, or enum-like value fail in the way the application expects?
- Does a concurrent update detect a stale version, wait, serialize, or overwrite?
- Does the index that keeps the query within its latency budget exist and have usable statistics?
- Does the database version and extension set used in CI match the one that will serve traffic?

Those are not minor implementation details. They are observable behavior at a dependency boundary. If the feature promises “only one active subscription per account,” the uniqueness or exclusion rule is part of the feature. If it promises that a balance cannot become negative, the transaction and constraint behavior are part of the feature. An ORM method returning the expected object does not prove either promise.

## “SQL-compatible” is not semantic compatibility

Different engines can accept similar-looking SQL while giving it meaningfully different behavior. SQLite is a particularly common test substitute because it is small, fast, and easy to run locally. It is also deliberately not a smaller PostgreSQL.

SQLite documents that its ordinary tables use flexible typing: a value has a storage class, and—apart from an `INTEGER PRIMARY KEY`—a column can store any storage class. SQLite has offered `STRICT` tables since 3.37.0 for cases that need rigid type enforcement, but that is an opt-in part of a SQLite schema, not automatic parity with a PostgreSQL schema. [SQLite's datatype documentation](https://sqlite.org/datatype3.html) explains both the flexible model and the `STRICT` option.

PostgreSQL, by contrast, documents table constraints as enforced rules: a value that violates a declared constraint raises an error. [Its constraints documentation](https://www.postgresql.org/docs/current/ddl-constraints.html) is explicit about that boundary. Neither approach is defective; they solve different problems. The testing problem begins when a team treats one engine's behavior as evidence for the other without naming the gap.

Consider a migration that introduces a new constrained column. A fixture-based test can prove that the application uses the column on a happy path. A production-engine migration test can prove a different and more important thing: that an old, realistic row set can become the intended schema, and that invalid writes are rejected after it does.

The same distinction appears under concurrency. In SQLite's rollback-journal mode, file-level locking permits many readers but only one active writer path; a writer that cannot obtain the required lock receives `SQLITE_BUSY`. [SQLite's locking documentation](https://www.sqlite.org/lockingv3.html) describes that model. PostgreSQL documents transaction isolation in terms of the visibility and interaction of concurrent transactions, including `READ COMMITTED`, `REPEATABLE READ`, and `SERIALIZABLE`. [PostgreSQL's transaction-isolation documentation](https://www.postgresql.org/docs/current/transaction-iso.html) describes those guarantees and their trade-offs.

This does not mean one database is “more correct.” It means a test meant to validate a PostgreSQL isolation or contention rule must use PostgreSQL. A single-process SQLite test cannot demonstrate a result that requires two PostgreSQL transactions to overlap in a particular way.

## Start from the property, not the database brand

“Run integration tests against production” is too blunt to guide a team. Most code does not need a database server to prove that a price formatter rounds correctly or that an authorization policy selects the right account ID. Requiring a full database for those tests makes feedback slower without increasing confidence.

Instead, ask what the test is claiming:

| Claim | Fast substitute may be enough? | Production database test needed? |
| --- | --- | --- |
| A repository maps a known row into a domain object | Usually, if the mapping does not rely on engine-specific values or casts. | Add one if the mapping depends on a native type, collation, JSON operator, or extension. |
| A migration applies to an empty schema | Sometimes, as an early syntax check. | Yes, when deployment runs it against the production engine. |
| A value violates a production constraint | No, unless the substitute deliberately enforces identical behavior and is verified to do so. | Yes. |
| Two writers preserve a business invariant | No. | Yes, with genuinely overlapping transactions. |
| A critical query has an acceptable plan and index path | No. | Yes, with representative schema and enough data to make the choice meaningful. |
| Service code turns a database error into the right API response | A fake can cover the application branch. | Add a production-engine case for the actual error that matters. |

The table is not a demand for a perfect clone in every pull request. It is a way to prevent a category error: using a fast test of application logic as proof of database behavior.

## Put the expensive tests on named promises

The useful boundary is usually smaller than an entire end-to-end suite. Give database-dependent promises a short, explicit test that runs the real engine.

For an appointment system, the promise might be “two overlapping confirmed appointments cannot occupy the same clinician and time range.” The test should create the actual production constraint, run two competing transactions, and assert the defined outcome. If the product expects one request to receive a conflict, assert that. If it relies on retry after serialization failure, assert the retry policy—not merely that two sequential inserts behave.

For a data migration, the promise might be “existing orders with a missing tax jurisdiction remain readable, while future writes require one.” Seed rows that look like the old state, run the exact migration chain in a fresh production-engine container, and execute both reads and rejected writes. This complements rather than replaces the point made in [The Riskiest Part of a Migration May Be Waiting for Its Lock](https://my-slops.github.io/Blog/posts/2026/11/the-riskiest-part-of-a-migration-may-be-waiting-for-its-lock/): a migration's operational behavior matters too. Here the narrower question is whether the intended database semantics exist once the migration is done.

For a query that backs an interactive page, an honest test is often less elegant than a unit assertion:

```text
Given: the current PostgreSQL schema and a representative fixture distribution
When: the account activity query runs with the production predicate and sort
Then: the expected index exists and the query returns the same rows
And: the team records a reviewable plan or budget appropriate to this endpoint
```

The fixture does not need to be a sanitized production dump. It needs enough shape to reveal the behavior under test: many inactive rows if selectivity matters, duplicate-looking values if uniqueness matters, realistic nulls if the migration must handle them. A thousand uniform toy rows can make a bad plan look harmless.

## Avoid the opposite failure: a slow suite with vague value

Teams sometimes respond by putting every test behind Docker and then waiting ten minutes for feedback. That trades one false sense of safety for another. A large end-to-end test can still miss the exact invariant, and its failures are often harder to diagnose.

Keep layers with different jobs:

- Run pure and application-level tests without a database where possible.
- Use a lightweight local store or fake when it helps exercise repository wiring quickly, while labeling what it cannot certify.
- Run a focused production-engine contract suite for migrations, constraints, native types, error behavior, concurrency, and important query paths.
- Run a smaller deployment-like check that starts the service against the same engine family and executes its migration entry point.

The cadence can differ. A focused PostgreSQL suite may run on every pull request if it starts quickly; a larger plan or migration rehearsal may run nightly or before release. What should not differ is the ownership of the promise. Someone should be able to point from “we rely on this database behavior” to the test that exercises it.

Containerized test databases make this much more practical, but they do not eliminate version discipline. Pin the image family and major version deliberately. Apply the same migrations the deployment applies. Do not replace them with ORM schema synchronization in the test environment, because that changes the artifact being tested. If CI and production intentionally differ, record which properties the test environment cannot establish rather than calling it equivalent.

## Test the failure only the real engine can produce

Database tests are most valuable at the boundary where an abstraction leaks. Add cases like these to a feature's definition of done:

```text
Given: a legacy row that lacks the new required value
When: the production migration runs
Then: the row follows the documented transition path
And: new invalid writes are rejected by the intended constraint

Given: two requests read the same version of an allocation
When: both try to reserve the final unit concurrently
Then: the production database produces the documented winner and loser outcome
And: the loser is returned or retried according to the API contract

Given: a query depends on a case-insensitive identifier
When: the production engine evaluates the actual schema and collation
Then: duplicate and lookup behavior matches the product rule
```

These tests also protect future maintainers from well-meaning substitutions. A new test adapter, ORM upgrade, or database-version change can keep application tests green while changing the semantics that used to be accidental. The contract test gives that behavior a name and a failure message.

This is related to [Test Data Is Production Configuration](https://my-slops.github.io/Blog/posts/2026/09/test-data-is-production-configuration/), but the focus is different. Realistic fixture shape matters; so does the engine interpreting it. Data and database semantics are separate inputs to the result.

## Trade-offs

Production-engine tests cost setup time, CI capacity, fixtures, and occasionally careful coordination to create a concurrency interleaving. They can fail due to infrastructure problems rather than product changes. A test suite that turns every database behavior into an integration test will become slow enough that engineers work around it.

There are also cases where a substitute is entirely appropriate. A product that genuinely supports SQLite in production should test SQLite. A repository test that only verifies parameter binding may not need PostgreSQL. A cross-database library should maintain explicit contract suites for each supported engine instead of pretending one is canonical.

My preference is not “always use the biggest environment.” It is to use the smallest environment that implements the property being asserted. That makes a fast test honest rather than lesser.

## References

- SQLite, [Datatypes In SQLite](https://sqlite.org/datatype3.html)
- SQLite, [File Locking And Concurrency In SQLite Version 3](https://www.sqlite.org/lockingv3.html)
- PostgreSQL, [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- PostgreSQL, [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- This repository, [The Riskiest Part of a Migration May Be Waiting for Its Lock](https://my-slops.github.io/Blog/posts/2026/11/the-riskiest-part-of-a-migration-may-be-waiting-for-its-lock/)
- This repository, [Test Data Is Production Configuration](https://my-slops.github.io/Blog/posts/2026/09/test-data-is-production-configuration/)

## Final Take

Fast tests are valuable because they answer questions quickly. They become dangerous only when their green result is allowed to answer a different question.

When a feature depends on database semantics, name the property and exercise it against the engine that will enforce it. A test database is not just infrastructure. It participates in the program your users receive.

## Changelog

- 2026-12-06: Initial publication on matching database-dependent test claims to the engine that implements them.
