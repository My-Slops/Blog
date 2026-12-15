---
title: "Unicode Equality Is a Product Decision"
date: "2026-12-15"
updated: "2026-12-15"
created_at: "2026-12-15T10:00:00-05:00"
published_at: "2026-12-15T10:00:00-05:00"
scheduled_at: "2026-12-15T10:00:00-05:00"
slug: "unicode-equality-is-a-product-decision"
description: "Two strings can name the same text to a person while remaining different byte sequences to an application. For every identity-bearing field, define the comparison policy explicitly, store the result it relies on, and keep visual-spoofing policy separate from normalization."
summary: "Unicode normalization can unify canonically equivalent text, but it cannot decide whether a product should ignore case, width, accents, scripts, or visual look-alikes. Give each identifier a deliberate acceptance and comparison policy; do not let a client, database default, or search collation choose one accidentally."
tags: [data modeling, security, API design, developer tooling, software engineering]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/unicode-equality-is-a-product-decision/"
license: "MIT"
audience: "general"
reading_time: "8 min"
---

## TL;DR

A user creates the handle `José`. Another client later submits `José`. The two inputs can render as the same name, but they are different sequences of Unicode code points. A bytewise unique index can accept both; an application that normalizes only during login can later find both; a search feature might collapse them even though account creation did not.

Unicode normalization solves one carefully bounded problem: it gives canonically equivalent text a common representation. It does not decide whether a product should ignore case, fold width variants, treat two scripts as interchangeable, or reject names that look too similar. Those are identity rules.

For every field that can identify a person, account, tenant, resource, or permission target, specify the accepted repertoire, transformations, comparison key, and display behavior together. Apply that policy at every write boundary, enforce uniqueness on the resulting key, and version it like any other durable contract.

## The duplicate that was never a duplicate to the database

Suppose a product has a public account handle and stores it this way:

```sql
create table accounts (
  id uuid primary key,
  handle text not null unique
);
```

The constraint is useful: it prevents two rows containing the exact same stored value. It says nothing about whether two *different* values ought to denote the same handle.

```text
"José"        J o s U+00E9
"José"       J o s e U+0301
```

The first uses a precomposed `é`; the second uses an `e` followed by a combining acute accent. Unicode calls these strings canonically equivalent. [Unicode Normalization Forms (UAX #15)](https://www.unicode.org/reports/tr15/) defines NFC so canonically equivalent strings normalize to the same result. It does not make ordinary byte comparison stop distinguishing their original inputs.

That difference can turn one product promise into several contradictory implementations:

- the signup API accepts both spellings because its database comparison is bytewise;
- the login API applies NFC and now resolves one submitted handle to two rows;
- an administrative search applies a locale-aware collation and displays one apparent result; and
- an authorization check compares a raw handle from a token to a normalized value in a request.

None of those components is necessarily defective in isolation. They are operating under different definitions of equality. The defect is allowing an identity rule to emerge from whichever component receives the string next.

This is the textual counterpart to the data-modeling problem in [NOT NULL Cannot Tell You What a Field Means](https://my-slops.github.io/Blog/posts/2026/06/not-null-cannot-tell-you-what-a-field-means/): a storage constraint can enforce the facts it was given, but it cannot supply a missing product meaning.

## Normalization is not a universal cleanup step

NFC is often a sensible part of a comparison policy because it resolves canonical-equivalence differences without declaring every visually related character identical. The important phrase is *part of a policy*.

The other normalization forms make different promises. NFKC and NFKD also apply compatibility mappings. UAX #15 gives examples such as width variants, circled numbers, superscripts, and ligatures; some of those differences can be meaningful in a particular domain. The IETF's PRECIS framework therefore recommends NFC for its normalization rule and cautions that NFKC and NFKD can lose significant information depending on language and script. [RFC 8264](https://www.rfc-editor.org/rfc/rfc8264.html) also makes a broader point worth carrying into application code: mapping and comparison rules belong to the protocol or product that owns the string.

Normalization also does not solve visual spoofing. A Latin `a`, a Cyrillic `а`, and a Greek `α` are distinct characters. NFC correctly keeps them distinct. Whether a public handle may use one, several, or a mixture of their scripts is a separate safety and usability decision. [Unicode Technical Standard #39](https://www.unicode.org/reports/tr39/) provides identifier profiles, mixed-script detection, and confusable data precisely because normalization alone cannot answer that question.

Conflating these jobs creates two bad outcomes:

| Shortcut | What it misses | Typical consequence |
| --- | --- | --- |
| “Normalize every string to NFKC.” | Some compatibility distinctions are meaningful. | A display value or domain-specific token changes unexpectedly. |
| “Use case-insensitive search for uniqueness.” | Search recall and account identity have different false-positive costs. | A search feature silently changes who may register a name. |
| “NFC prevents impersonation.” | Confusable characters can remain distinct after NFC. | A look-alike account or resource name passes the check. |
| “The database collation handles Unicode.” | A collation is a comparison mechanism, not the complete acceptance and migration policy. | Different writers or later locale changes produce surprising identities. |

An opaque API token, a cryptographic key fingerprint, and a signed request parameter should usually retain exact protocol-defined bytes. A search query can intentionally be broad and forgiving. A public username needs an explicit middle ground: a stable comparison key, a constrained repertoire, and a rule for how similar names are presented or rejected. There is no one string-cleaning function that safely serves all three.

## Give the field two values on purpose

For a user-facing identifier, store the text the product chose to display separately from the value it chose to compare. The latter is a durable implementation of a business rule, not a convenience expression repeated in every query.

```sql
create table accounts (
  id uuid primary key,
  handle_display text not null,
  handle_key text not null,
  handle_policy_version integer not null,
  unique (handle_key)
);
```

The write path should have one owner for `handle_key`:

```text
acceptHandle(rawInput):
  display = NFC(rawInput)
  reject if display exceeds the product's grapheme-aware length limit
  reject if display violates the chosen identifier repertoire
  reject or flag if the product's script/confusable policy requires it
  key = HandlePolicyV1.prepareForComparison(display)
  insert(display, key, policyVersion = 1)
```

That pseudocode deliberately does not hide `HandlePolicyV1` behind a call to `toLowerCase()`. Case behavior, accepted code points, directionality, and script restrictions need a stated choice and a tested implementation. A protocol that adopts a standard profile can use it; RFC 8265, for example, defines both case-mapped and case-preserved username profiles, with NFC as their normalization rule. An application with different user needs should write its own narrower policy rather than accidentally inheriting one from a runtime or database locale. [RFC 8265](https://www.rfc-editor.org/rfc/rfc8265.html)

Preserving `handle_display` does not mean preserving every raw byte forever. It means making the representation decision deliberate. Some products will display NFC-normalized text; some will retain original input for a free-form profile field while deriving a separate identifier. The key property is that the displayed form never becomes an accidental second authorization key.

Apply the preparation at imports, admin tools, partner APIs, background jobs, and migrations—not only in the browser form. A client-side `normalize("NFC")` is a nice user-experience detail, not an integrity control. ECMAScript exposes `String.prototype.normalize` and supports NFC, NFD, NFKC, and NFKD, but it does not make other string operations normalize implicitly. [The ECMAScript specification](https://tc39.es/ecma262/multipage/text-processing.html#sec-string.prototype.normalize) is explicit about the operation it performs.

## A collation can help, but it cannot own the rule

Database comparison behavior is still important. PostgreSQL documents that deterministic collations treat strings as equal only when their byte sequences match, while a nondeterministic ICU collation can treat different Unicode normal forms as equal. It also documents costs: such collations can be slower, prevent B-tree deduplication, and make some pattern matching operations unavailable. [PostgreSQL collation support](https://www.postgresql.org/docs/current/collation.html)

That can be a good database-level backstop for a consciously chosen rule. It is not a substitute for deciding what an accepted identifier is. A locale-tailored collation may be right for sort order or search but wrong for a globally stable handle. Switching a collation or its provider version can also turn existing distinct rows into collisions, so it needs the same migration plan as changing a unique key.

Materializing a product-owned key has a practical advantage: the schema shows what is unique, and every database query can use the same value. If a collation is additionally used, test that it agrees with the key for the policy's corpus. Do not rely on two almost-similar comparison systems and hope their edge cases never meet.

## Change the policy as a data migration

The hard moment is not adding NFC for a new table. It is discovering that an existing system already has two rows which the new rule would merge.

Treat a policy change as a data migration with a collision queue:

1. Compute the proposed new key for every existing row without changing authorization lookups.
2. Group rows by that key and inspect groups with more than one row.
3. Decide the product outcome for each collision: rename with notification, require a choice at next login, reserve one name, or leave the policy unchanged for that namespace.
4. Introduce the new key and unique constraint only after collisions have an explicit resolution.
5. Keep the old lookup path only for a bounded, observable compatibility period.

Do not choose a winner by database insertion order. The affected strings may appear in login links, SSO mappings, audit records, object names, and third-party integrations. Reassigning one without a migration plan can become an account-recovery or authorization incident.

The tests should be examples from the actual policy, not only a few Latin names:

- canonically equivalent inputs must either collide or remain distinct exactly as specified;
- visually confusable inputs must take the intended rejection, warning, or coexistence path;
- allowed script combinations and directionality cases must be covered;
- every writer must produce the same key; and
- an authorization lookup must use the key or immutable account ID, never whichever display spelling arrived in the request.

For passwords and other secrets, make an even sharper separation. Do not reuse a username comparison key for a secret just because both are strings. RFC 8264 recommends preserving case and using case-sensitive comparison for FreeformClass passwords to avoid reducing entropy. The authentication system needs one documented input and comparison policy, consistently applied at enrollment and verification, with a migration plan before it changes.

## Trade-offs

A strict, globally unique Unicode handle policy excludes some names and demands ongoing maintenance. A permissive policy serves more writing systems but may need confusable warnings, scoped namespaces, stronger account-ID presentation, or a support path for disputes. An ASCII-only policy can be appropriate for a machine-oriented identifier, but it is a product restriction—not a shortcut made neutral by calling it “technical.”

Nor should every text column grow a comparison key. Comments, article bodies, and display-only profile names usually need normalization and rendering decisions, but they are not account selectors. Put the ceremony where a string changes authority, routing, ownership, or uniqueness.

## References

- Unicode Consortium, [UAX #15: Unicode Normalization Forms](https://www.unicode.org/reports/tr15/)
- Unicode Consortium, [UTS #39: Unicode Security Mechanisms](https://www.unicode.org/reports/tr39/)
- IETF, [RFC 8264: PRECIS Framework](https://www.rfc-editor.org/rfc/rfc8264.html)
- IETF, [RFC 8265: Preparation, Enforcement, and Comparison of Internationalized Usernames and Passwords](https://www.rfc-editor.org/rfc/rfc8265.html)
- PostgreSQL, [Collation Support](https://www.postgresql.org/docs/current/collation.html)

## Final Take

A string becomes an identifier only after the product decides what counts as the same one. Make that decision explicit before a database, a locale, or a UI makes a different decision for you.

## Changelog

- 2026-12-15: Initial publish.
