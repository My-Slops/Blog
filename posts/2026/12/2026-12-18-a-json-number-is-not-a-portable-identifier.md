---
title: "A JSON Number Is Not a Portable Identifier"
date: "2026-12-18"
updated: "2026-12-18"
created_at: "2026-12-18T10:00:00-05:00"
published_at: "2026-12-18T10:00:00-05:00"
scheduled_at: "2026-12-18T10:00:00-05:00"
slug: "a-json-number-is-not-a-portable-identifier"
description: "A JSON number can carry more integer digits than a common client can preserve. Do not make a durable identifier numeric unless every supported consumer has the same exact range."
summary: "A database bigint and a JSON number may both look like integers, yet a JavaScript client can silently round an ID before validation runs. Treat opaque IDs as strings, or state and enforce a shared safe numeric range at every boundary."
tags: [API design, data modeling, developer tooling, software engineering]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/a-json-number-is-not-a-portable-identifier/"
license: "MIT"
audience: "general"
reading_time: "7 min"
---

## TL;DR

An API returns an account ID from a 64-bit database column:

```json
{ "id": 9007199254740993 }
```

The response is valid JSON. The server may have emitted those digits exactly. A JavaScript client that uses the ordinary JSON parser, however, receives `9007199254740992`. If it later sends that value back, asks for a URL containing it, or uses it as a cache key, it is discussing a different account.

This is not a reason to avoid numbers in JSON. It is a reason not to use a JSON number as an identifier unless the contract explicitly bounds it to the exact range every supported consumer can preserve. For opaque identifiers, strings are usually the better wire type. For quantities that really require large-integer arithmetic, serialize a decimal string and parse it with an exact numeric type at the boundary.

## The loss happens in a successful parse

The dangerous part of this bug is its lack of drama. The request does not fail schema validation. The client does not get an exception. A log can show something that looks like a normal integer.

```ts
const payload = JSON.parse('{"id":9007199254740993}');

payload.id;                 // 9007199254740992
payload.id === 9007199254740993; // true: the literal is rounded too
BigInt(payload.id);         // 9007199254740992n: already the wrong ID
```

JavaScript's `Number` is an IEEE 754 binary64 value. Its exact integer range ends at `2^53 - 1`, or `9007199254740991`; `Number.isSafeInteger` exists specifically to distinguish this range. [The ECMAScript number reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isSafeInteger) documents both the boundary and why a nearby integer can round to the same value.

This is not a JavaScript-only API-design concern. JSON specifies a number grammar, not a universal arbitrary-precision integer transport. [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) calls out the same `[-(2**53)+1, (2**53)-1]` interval as the range where binary64 implementations agree on integer values. Its interoperability profile, [I-JSON (RFC 7493)](https://www.rfc-editor.org/rfc/rfc7493), recommends encoding larger exact numbers as JSON strings.

The source database may have plenty of range. PostgreSQL's `bigint`, for example, is a signed eight-byte integer with a maximum far above JavaScript's safe-integer limit. [PostgreSQL's numeric-type documentation](https://www.postgresql.org/docs/current/datatype-numeric.html) makes both ranges explicit. The failure is introduced at the interchange boundary, not by the database.

## An identifier is rarely a quantity

People reach for numeric IDs because the primary key is numeric and a JSON number looks natural. But an identifier normally is not asking the client to calculate a sum, divide it, or compare its magnitude. Its job is equality, routing, correlation, and reference.

That makes an opaque string more truthful:

```json
{
  "id": "acct_9007199254740993",
  "createdAt": "2026-12-18T15:00:00Z"
}
```

The prefix is optional, but often useful. It makes accidental numeric coercion less tempting and helps keep different identifier domains apart. The important property is not that the string has a prefix; it is that the API says it is an identifier, not a quantity whose arithmetic meaning clients are expected to infer.

This is the same kind of modeling distinction behind [NOT NULL Cannot Tell You What a Field Means](https://my-slops.github.io/Blog/posts/2026/06/not-null-cannot-tell-you-what-a-field-means/). A database type answers a storage question. It does not automatically establish the safest or clearest interchange contract.

Strings do not make an ID secret or authorized. They also do not cure guessable sequential IDs, tenant-authorization failures, or a cache keyed without the principal. They solve the narrower, important problem of preserving the identity the server named across clients with different numeric models.

## A schema can validate the wrong representation

It is tempting to add this to an API schema and declare the problem solved:

```json
{ "type": "integer", "minimum": 0 }
```

That expresses a useful property of the JSON value. It does not guarantee that every generated SDK, browser client, analytics tool, or message consumer will retain the original integer. JSON itself has no distinct wire types for integer and floating-point numbers; JSON Schema's `integer` is a validation concept over a JSON number. [JSON Schema's numeric-type reference](https://json-schema.org/understanding-json-schema/reference/numeric) describes that distinction.

The order of operations matters:

```text
exact digits on the wire
  -> generic JSON parser chooses a runtime number
  -> runtime rounds an unsafe integer
  -> application validation sees the rounded value
```

Once a generic JavaScript parse has produced a `Number`, checking `Number.isSafeInteger` tells the client only whether the *rounded result* is safe. It cannot recover the digits that arrived. Converting that result to `BigInt` preserves the rounded result exactly, which is not a repair.

This is why a server-side response test such as “the JSON contains all 19 digits” is insufficient. The compatibility test must parse the payload in representative consumers and assert that the resulting identifier still names the same resource.

## Pick one of three contracts deliberately

There are three coherent designs. Mixing them field by field without documentation is what creates expensive migration work.

| Domain meaning | Wire representation | Boundary rule |
| --- | --- | --- |
| Opaque identity | JSON string | Validate its identifier grammar; do not perform arithmetic. |
| Bounded count or quantity | JSON number | State and enforce a maximum no greater than the least-capable consumer's exact range. |
| Large exact quantity | JSON decimal string | Validate the lexical form, then parse with an exact decimal or integer type. |

For the second option, do not rely on a code comment. Put the maximum in the API schema and make the producer reject or change representation before it exceeds the contract. A `32-bit` non-negative counter is portable to many more environments than an unrestricted database `bigint`; a “number because it happened to fit today” is not a contract.

For the third option, string syntax still needs ownership. Decide whether `"0012"` is permitted, whether `+12` is valid, whether negative values are meaningful, and whether the consumer must reject an out-of-domain value. A small parser makes those decisions visible:

```ts
function parseUnsignedDecimal(value: unknown): bigint {
  if (typeof value !== "string" || !/^(0|[1-9][0-9]*)$/.test(value)) {
    throw new Error("Expected a canonical unsigned decimal string");
  }

  return BigInt(value);
}

const bytes = parseUnsignedDecimal(message.bytes);
if (bytes > 9_223_372_036_854_775_807n) {
  throw new Error("Value exceeds this product's accepted range");
}
```

This is illustrative TypeScript, not a claim that every consumer should use `BigInt`. A Java client may use `BigInteger`; a decimal-money value may use a decimal type instead. The contract's job is to preserve the lexical value until the consumer chooses an exact type deliberately.

## Migrate before the first collision

The worst time to discover this problem is after the database sequence crosses the boundary. Two distinct server values can then map to one client `Number`, so the affected client cannot always tell that it has lost information.

For a public API, changing `id` from a number to a string is a breaking type change even if the characters look familiar. Plan it as one:

1. Inventory every response, request, event, URL template, cache key, and generated SDK that carries the field.
2. Decide whether the field is an opaque identity, a bounded quantity, or an exact large quantity. Do not preserve a numeric type merely to avoid a versioned contract.
3. Add a new string field or release a new API version with an explicit grammar. During a transition, document which field is authoritative and reject ambiguous writes rather than accepting both types forever.
4. Add contract fixtures on both sides of the safe boundary: `9007199254740991`, `9007199254740992`, and `9007199254740993`. Run them through each supported parser, generated client, queue codec, and persistence layer.
5. Watch for downstream conversions: a spreadsheet, telemetry pipeline, log processor, URL builder, or ORM serializer can reintroduce numeric coercion after the HTTP client was fixed.

For an internal system with one runtime, a numeric `bigint` may be a reasonable implementation choice. But `JSON.stringify` does not serialize JavaScript `BigInt` by default; the ECMAScript JSON serialization rules require an explicit representation policy. [ECMA-262's JSON serialization specification](https://tc39.es/ecma262/multipage/structured-data.html#sec-json.stringify) is a useful reminder that an in-memory type does not choose a wire type for you.

## Test identity, not numerical appearance

A test that checks whether a field “looks like a number” misses the actual contract. Test what the receiver can do with it:

```text
Given a resource whose canonical ID is 9007199254740993
When a supported client reads the API response and requests that ID again
Then the server receives 9007199254740993, not a nearby value

Given a quantity encoded as a decimal string
When a supported client parses it
Then invalid syntax and out-of-range values fail before business logic runs
```

Include the values immediately surrounding the boundary, not only a huge round number. Also test request bodies. A server may emit IDs as strings yet accept a numeric JSON ID from an older client; a JavaScript caller can lose the value before the request reaches the server, where no amount of server validation can infer the intended original integer.

## Trade-offs

Strings add quotes to JSON and require explicit parsing when a consumer genuinely needs arithmetic. That is a small cost, but not zero: sort order, validation, documentation, and database bindings all need a decision. A string of decimal digits is not automatically an identifier; it might be a money amount, a sequence number, or an external reference with its own leading-zero rules.

Conversely, not every integer field should become a string. Page size, retry count, month number, and a bounded byte limit are quantities. JSON numbers are appropriate when the range is documented and enforced. The point is to make range part of the API contract instead of borrowing an unlimited database type and hoping every consumer happens to agree.

## References

- IETF, [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- IETF, [RFC 7493: The I-JSON Message Format](https://www.rfc-editor.org/rfc/rfc7493)
- MDN, [`Number.isSafeInteger`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isSafeInteger)
- PostgreSQL Global Development Group, [Numeric Types](https://www.postgresql.org/docs/current/datatype-numeric.html)
- JSON Schema, [Numeric types](https://json-schema.org/understanding-json-schema/reference/numeric)

## Final Take

The digits in a valid JSON response are not automatically the value every client received. If a field names a resource, send it in a representation that preserves identity in every supported consumer. If it is a quantity, publish the exact numeric range it may occupy and enforce that range before a parser chooses for you.

## Changelog

- 2026-12-18: Initial publish.
