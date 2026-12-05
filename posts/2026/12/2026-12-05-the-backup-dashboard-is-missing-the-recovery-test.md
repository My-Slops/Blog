---
title: "The Backup Dashboard Is Missing the Recovery Test"
date: "2026-12-05"
updated: "2026-12-05"
created_at: "2026-12-05T11:00:00-05:00"
published_at: "2026-12-05T11:00:00-05:00"
scheduled_at: "2026-12-05T11:00:00-05:00"
slug: "the-backup-dashboard-is-missing-the-recovery-test"
description: "A completed backup job proves that an artifact was produced. It does not prove that the artifact can restore usable data through the dependencies and time budget a real recovery requires."
summary: "Track backup completion, artifact verification, and a recent restore rehearsal as different signals. A recovery test should restore an intentionally chosen point, query the result, and measure whether data loss and elapsed time meet the stated RPO and RTO."
tags: [reliability, operations, databases, disaster recovery, verification]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/the-backup-dashboard-is-missing-the-recovery-test/"
license: "MIT"
audience: "general"
reading_time: "7 min"
---

## TL;DR

A green backup job is evidence that a backup process completed. It is not yet evidence that the business can recover.

The difference becomes painful during an incident. A backup archive can exist and pass an integrity check while the restore role lacks permission, a required write-ahead-log segment is absent, the restored data is older than the promised recovery point, or the application cannot start against the restored system. A dashboard that reports only `backup_success` turns all of those unknowns into an unjustified green light.

Keep backup completion, artifact verification, and recovery rehearsal separate. A rehearsal should restore a deliberately chosen recovery point into an isolated environment, run checks that establish the data is usable, and record the observed data loss and elapsed time against the service's RPO and RTO.

## A successful copy is only the first fact

Suppose a database backup finishes at 02:05. The job uploaded its files, the scheduler marked the run successful, and the operations dashboard is green.

Those facts are useful. They establish that a particular backup process produced something at a known time. They do not establish what that something can recover:

- Can the recovery environment read every required object?
- Does the archive contain the recovery point the product promised?
- Can the restored database start with the target server version and configuration?
- Are the rows, indexes, extensions, credentials, and dependent configuration usable enough for the application to serve traffic?
- How long does the whole path take when someone is waiting for it?

It is tempting to call all of that “backup health.” That label loses the important distinctions. A scheduler can know that an upload ended successfully without knowing that a future environment can boot the result. A checksum can detect a damaged file without proving the right files exist. A database process can start without proving that its data is recent enough, complete enough, or reachable by the application.

PostgreSQL makes this boundary unusually explicit. [`pg_verifybackup`](https://www.postgresql.org/docs/current/app-pgverifybackup.html) checks a `pg_basebackup` against its server-generated backup manifest, including file checksums and cluster identity. The same documentation says that this verification cannot include every check a running server will perform when using the backup, and recommends test restores that verify the resulting databases work and contain the expected data.

That is the right mental model beyond PostgreSQL too: verification is valuable evidence about an artifact; recovery is evidence about a working capability.

## RPO and RTO need an observed recovery point and a clock

Recovery objectives stop this from becoming an exercise in producing a green test for its own sake.

- **Recovery point objective (RPO)** is the maximum acceptable data loss. A “nightly backup” is not an RPO unless its actual recoverable point, including failed or delayed jobs, meets that limit.
- **Recovery time objective (RTO)** is the maximum acceptable time to restore the needed service. A restore command's duration alone is not an RTO measurement if DNS, access policies, application configuration, migrations, validation, or traffic cutover happen afterward.

AWS's recovery-testing guidance makes the same testable distinction: a recovery test should establish that recovered data is complete, uncorrupted, and accessible; measure restoration time against the RTO; and check observed data loss against the RPO. [Its backup-recovery practice](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel09-bp04.html) also calls out the common failure of restoring data but never querying it.

Consider a service with a 15-minute RPO and a 60-minute RTO. A report saying “last backup completed at 02:05” is incomplete in at least two ways:

```text
backup completed:       02:05
recovery target tested: ?
data newest in restore: ?
restore usable at:      ?
```

If the exercise restores data only through 01:40, it has missed the RPO even if the artifact is perfect. If restoration completes in 20 minutes but credential setup, application boot, and a critical read take another 55 minutes, the service has missed the RTO even though the database restore itself looked fast.

The objective should therefore describe the product boundary, not the most convenient command boundary. A database-only RTO can be useful for capacity planning, but it should be named as such. Do not let it impersonate the time at which customers can use the recovered capability.

## Point-in-time recovery has a chain, not one magic file

This distinction matters especially for point-in-time recovery (PITR). In PostgreSQL, a base backup is only part of the recovery story; continuous archiving retains write-ahead log (WAL) files so recovery can replay changes after the base backup. [PostgreSQL's PITR documentation](https://www.postgresql.org/docs/current/continuous-archiving.html) describes the base-backup-plus-WAL arrangement and the recovery targets that select where replay stops.

An integrity check over the base backup can therefore answer a narrower question than the one an operator needs at 03:00:

| Question | Evidence that supports it |
| --- | --- |
| Did the backup job produce an artifact? | Scheduler result, object metadata, and an expected artifact identifier. |
| Is this base backup internally readable and intact? | A manifest or checksum verifier such as `pg_verifybackup`. |
| Can this database reach the required point in time? | A restore rehearsal that obtains the base backup, retrieves the needed WAL, and stops at a chosen target. |
| Is the recovered service usable? | Application-aware reads or checks, required dependencies/configuration, and an observed readiness boundary. |

The third row is not a theoretical concern. A retention policy can remove a WAL segment that an old base backup still needs. A recovery role can read today's backup location but not the archived log location. A test that always restores only the latest full snapshot can leave the PITR path completely unexercised.

The practical consequence is simple: rehearse a recovery target that makes the chain do real work. For a system that promises recovery to a recent time, select a point after the base backup rather than only proving that the base backup can start. For a system whose recovery contract is “the most recent successful logical dump,” test the import and the application checks that make that dump useful instead. The target must match the promise; no one technique is universally required.

## Test a known fact, not merely a running process

A test restore that reaches `postgres is accepting connections` is better than no test, but it is still a weak completion condition. The recovered state should contain facts whose expected values can be checked without relying on an operator's memory.

One low-tech pattern is to write a durable, non-secret recovery marker during normal operation. The marker might record a monotonically increasing business sequence, a committed timestamp, or an application build/revision that is meaningful to the recovery objective. A rehearsal can then query it after restoration:

```sql
select recorded_at, highest_committed_order_id
from recovery_markers
order by recorded_at desc
limit 1;
```

This query is illustrative, not a recommendation to add a table to every system. The useful property is an independent assertion such as:

```text
Given: the test's chosen recovery target is 2026-12-05T02:00:00Z
When: the restored service becomes ready
Then: the newest recoverable business marker is no earlier than 01:45:00Z
And: a critical read path returns expected data
And: the elapsed time from recovery start to that check is at most 60 minutes
```

The marker is evidence of *which* state appeared, while a critical read checks whether the state is usable through a real boundary. A payment service might read a customer and a recent invoice. A document system might list an owned document and retrieve its blob metadata. A service with encrypted data might decrypt a representative record using the recovery environment's key path. Pick checks that would fail for the damaging, plausible forms of incomplete recovery—not an impressive but irrelevant `SELECT 1`.

Do not put production secrets or customer data into a broadly accessible test report. Record only the non-sensitive identifiers, timestamps, pass/fail results, and durations needed to audit the exercise. Test restores should also stay isolated from production integrations: a recovered queue consumer or webhook sender must not replay old work into live systems merely because the test database was able to start.

## Measure the path operators will actually use

An RTO stopwatch needs a declared start and finish. Without them, recovery numbers are easy to optimize into meaninglessness.

For example, this is an honest receipt for a rehearsal:

```yaml
recovery_test:
  started_at: 2026-12-05T02:10:00Z
  target_time: 2026-12-05T01:55:00Z
  restore_artifact: basebackup-2026-12-05T01:00:00Z
  wal_range_verified: "01:00:00Z..01:55:00Z"
  database_ready_at: 2026-12-05T02:34:00Z
  application_check_passed_at: 2026-12-05T02:42:00Z
  observed_rpo_minutes: 5
  observed_rto_minutes: 32
  result: passed
```

The exact fields will differ by platform. What matters is that the result binds a restore attempt to its intended point, the evidence used to validate it, and the time at which the required capability became available.

The start should be early enough to include work that must happen in an incident: selecting a recovery point, acquiring the backup, provisioning or selecting the recovery environment, applying necessary configuration, and restoring. The finish should be late enough to include the agreed service boundary: a critical application check, or a controlled traffic cutover if that is part of the promise.

There is a legitimate reason to measure stages too. If download time dominates, the storage path is the constraint. If replay dominates, the database and recovery point need attention. If the database is ready but the service cannot authenticate, the missing dependency is part of the recovery design. Stage timings help improve the process; they should not replace the end-to-end number that the RTO claims to represent.

## A recovery test is a production-safety test

The strongest objection is also the reason teams avoid this work: a realistic restore can be expensive and risky. It consumes storage and compute, may require privileged keys, can expose sensitive data in a lower-trust environment, and can accidentally produce emails, webhooks, or queue deliveries.

Those risks are real. They are arguments to design the recovery environment, not arguments to trust an untested archive. Use isolated accounts or projects, non-production endpoints, outbound egress controls, temporary credentials, and a clear cleanup policy. For the most sensitive data, test the exact approved method for handling it rather than inventing a safer-looking test that no longer validates the real restore path.

Not every component needs the same cadence or depth. A reproducible cache may need a source-of-truth restore test rather than its own backup. A low-criticality reporting database might accept a longer RTO. A service with a tight RPO may need more frequent and more automated exercises. The point is to choose those differences explicitly, based on the recovery promise, instead of having a single green backup metric silently make the choice for every system.

This resembles a lesson from incident operations: an available signal is not automatically the signal that proves the property you care about. [A Health Endpoint Is Not a Dependency Dashboard](https://my-slops.github.io/Blog/posts/2026/11/a-health-endpoint-is-not-a-dependency-dashboard/) makes that distinction for service health. Here, a completed backup is a component signal. Recoverability is the property that needs its own evidence.

## References

- PostgreSQL, [`pg_verifybackup`](https://www.postgresql.org/docs/current/app-pgverifybackup.html)
- PostgreSQL, [Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
- AWS Well-Architected Framework, [Perform periodic recovery of the data to verify backup integrity and processes](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel09-bp04.html)
- This blog, [A Health Endpoint Is Not a Dependency Dashboard](https://my-slops.github.io/Blog/posts/2026/11/a-health-endpoint-is-not-a-dependency-dashboard/)

## Final Take

A backup is not a recovery result. It is an input to one.

Keep the green backup job; it catches an important failure. But add a separate, recent proof that the intended recovery point can become usable service inside the promised time. Until then, the dashboard is reporting the health of the copying process—not the capability people will need during an outage.

## Changelog

- 2026-12-05: Initial publication on treating restore rehearsals as distinct evidence from backup-job completion.
