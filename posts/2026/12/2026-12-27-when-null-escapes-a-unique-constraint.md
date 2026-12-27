---
title: "When NULL Escapes a Unique Constraint"
date: "2026-12-27"
updated: "2026-12-27"
created_at: "2026-12-27T10:00:00-05:00"
published_at: "2026-12-27T10:00:00-05:00"
slug: "when-null-escapes-a-unique-constraint"
description: "A nullable column can change what a PostgreSQL unique constraint actually protects. Choose the meaning of missing values before choosing the index."
summary: "PostgreSQL ordinarily treats nulls as distinct in unique constraints. Decide whether a missing value means an unknown value or a shared default, then enforce and test the corresponding rule."
tags: [databases, data modeling, software engineering, reliability]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/when-null-escapes-a-unique-constraint/"
license: "MIT"
audience: "general"
reading_time: "5 min"
---

## TL;DR

In PostgreSQL, `UNIQUE (account_id, region)` normally allows multiple rows with the same account and a null region. If null represents a single account-wide default, use a rule that treats those nulls as equal. If it represents an unknown region, allowing several may be correct. The schema needs to reflect that distinction.

## Two defaults that both fit

Imagine notification settings scoped to an account and optionally to a region. A row with `region = NULL` means “the account-wide default”; a row with `region = 'eu'` overrides it for Europe. The intended rule is one default per account and at most one override per region.

This definition looks plausible:

```sql
CREATE TABLE notification_settings (
  account_id bigint NOT NULL,
  region text,
  enabled boolean NOT NULL,
  UNIQUE (account_id, region)
);
```

Yet both of these inserts succeed under PostgreSQL's default null treatment:

```sql
INSERT INTO notification_settings VALUES (42, NULL, true);
INSERT INTO notification_settings VALUES (42, NULL, false);
```

A query for the account-wide setting now has two answers. Adding `LIMIT 1` hides the ambiguity; it does not decide which setting the product intended to keep. In a multicolumn unique index, PostgreSQL rejects rows when all indexed values compare equal for uniqueness; by default, nulls are treated as distinct. [PostgreSQL unique indexes](https://www.postgresql.org/docs/15/indexes-unique.html)

## Encode the intended meaning

In PostgreSQL 15 and later, the table constraint can explicitly treat nulls as equal for uniqueness:

```sql
UNIQUE NULLS NOT DISTINCT (account_id, region)
```

Use this in place of the original `UNIQUE` clause. The second `(42, NULL)` row is rejected, as is a second `(42, 'eu')`; `(43, NULL)` remains allowed. Keeping `account_id` non-null matters: otherwise the rule also groups rows with a null account. The option changes uniqueness enforcement, not the general meaning of `NULL` in SQL comparisons. Query the default with `region IS NULL`, not `region = NULL`.

For a version or design where you prefer separate rules, two partial unique indexes express the same invariant for this particular schema:

```sql
CREATE UNIQUE INDEX settings_one_default_per_account
  ON notification_settings (account_id)
  WHERE region IS NULL;

CREATE UNIQUE INDEX settings_one_override_per_region
  ON notification_settings (account_id, region)
  WHERE region IS NOT NULL;
```

A partial index covers only rows satisfying its predicate. Here the first index enforces uniqueness among defaults, while the second covers overrides. [PostgreSQL partial indexes](https://www.postgresql.org/docs/15/indexes-partial.html) With several nullable dimensions, splitting every combination into separate indexes becomes harder to reason about; `NULLS NOT DISTINCT` can be much clearer when its semantics match the whole key.

## What if null means unknown?

The default PostgreSQL behavior is not a bug. If `region` means “not yet determined,” two rows with null regions might eventually resolve to different regions. Rejecting the second row would silently turn uncertainty into equality. Consider separating a pending record from the final setting, or making the region required once the record enters the state where uniqueness matters.

Likewise, if every setting must belong to a region, a `NOT NULL` constraint is simpler than giving null special uniqueness semantics. The important decision is what a missing value means in the domain, not which syntax is shortest. Null behavior in unique constraints also differs between database implementations, so verify the target engine rather than assuming PostgreSQL's default is universal. [PostgreSQL constraints](https://www.postgresql.org/docs/15/ddl-constraints.html)

## Before enforcing the rule

Existing data may already contain conflicting defaults. Find them before adding the constraint:

```sql
SELECT account_id, count(*) AS defaults
FROM notification_settings
WHERE region IS NULL
GROUP BY account_id
HAVING count(*) > 1;
```

Inspect and resolve each group according to the product's intended setting; do not choose a winner merely because it happens to be returned first. Also check repeated non-null `(account_id, region)` pairs if the old unique constraint was absent. Coordinate the cleanup with ongoing writes: a conflict can be inserted after the query and before the new constraint becomes effective. The constraint or unique index build must succeed before the invariant is guaranteed; plan the migration and its locking and failure behavior for the table's workload. PostgreSQL documents both ordinary and concurrent index builds, including failure cases. [CREATE INDEX](https://www.postgresql.org/docs/15/sql-createindex.html)

Test two defaults for one account, two identical region overrides, different regions for the same account, and defaults for different accounts. Run those tests on the production database engine: as discussed in [Your Test Database Has Different Semantics](https://my-slops.github.io/Blog/posts/2026/12/your-test-database-has-different-semantics/), a substitute database can pass a test while enforcing a different rule.

## References

- PostgreSQL, [Unique Indexes](https://www.postgresql.org/docs/15/indexes-unique.html)
- PostgreSQL, [Constraints](https://www.postgresql.org/docs/15/ddl-constraints.html)
- PostgreSQL, [Partial Indexes](https://www.postgresql.org/docs/15/indexes-partial.html)
- PostgreSQL, [CREATE INDEX](https://www.postgresql.org/docs/15/sql-createindex.html)

## Final Take

A unique constraint protects the equality relation the database implements. Decide whether “no region” names one shared default or merely admits uncertainty before relying on it to protect your data.

## Changelog

- 2026-12-27: Initial publish.
