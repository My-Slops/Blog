---
title: "When One JSON Object Means Two Different Things"
date: "2026-12-21"
updated: "2026-12-21"
created_at: "2026-12-21T10:00:00-05:00"
published_at: "2026-12-21T10:00:00-05:00"
scheduled_at: "2026-12-21T10:00:00-05:00"
slug: "when-one-json-object-means-two-different-things"
description: "Duplicate JSON member names can leave an API gateway, validator, signer, and application with different interpretations of one request. Reject them before a generic parser collapses the evidence."
summary: "A JSON object with repeated names has no portable meaning: one component may keep the first value, another the last, and another all pairs. Define and enforce a duplicate-name rejection rule while the raw structure is still visible."
tags: [API design, security, data contracts, developer tooling]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/when-one-json-object-means-two-different-things/"
license: "MIT"
audience: "general"
reading_time: "7 min"
---

## TL;DR

This request is valid enough for many JSON parsers to accept:

```json
{"approval":"denied","approval":"granted"}
```

It does not, however, have one portable meaning. One receiver can retain the first value, another the last, and another every name/value pair. A typed DTO, a JSON Schema validator, or an authorization check that runs *after* ordinary parsing may see only the value its parser happened to keep.

For request bodies, events, configuration documents, and signed JSON where a field changes behavior, reject duplicate member names before converting JSON into the runtime's ordinary map or object. Make that rejection part of the protocol boundary, then test it at every parser boundary that receives raw JSON.

## The disagreement occurs before validation

Imagine an API path with two independently implemented stages:

```text
client JSON
  -> gateway inspection
  -> application parser
  -> schema validation and authorization
```

The gateway receives this body:

```json
{
  "operation": "preview",
  "operation": "transfer",
  "amount": 5000
}
```

If its parser keeps the first `operation`, a rule might classify the request as a preview. If the service's parser keeps the last one, the business handler sees a transfer. Neither component needs to be buggy for the pipeline to disagree; the input gave them a choice the protocol did not close.

This is not a claim that every gateway behaves that way. Many widely used parsers keep the last occurrence, some reject a duplicate, and some expose every pair. That variation is precisely the risk. The JSON standard says object names **SHOULD** be unique and notes that receivers of duplicates can report the last pair, fail, or expose all pairs. An object with unique names is the interoperable case. [RFC 8259, section 4](https://www.rfc-editor.org/rfc/rfc8259#section-4)

The usual order makes the defect hard to notice:

```text
raw text with two "operation" members
  -> generic JSON parser creates { operation: "transfer", amount: 5000 }
  -> schema validates one operation field
  -> authorization evaluates "transfer"
```

Once the object exists, it may be impossible to tell whether the client sent one `operation` member or two. A schema can validate the value that survived parsing; it cannot recover discarded structure. That is why this is not merely a schema-rule question.

## JSON's grammar is more permissive than a safe interchange contract

JSON's grammar describes a sequence of members. It does not use a map as its wire representation. RFC 8259 deliberately gives an interoperability recommendation rather than an absolute grammar prohibition, so accepting a repeated name does not necessarily make a parser nonconforming. It does mean that a protocol which needs one shared meaning must impose its own constraint.

I-JSON does exactly that: object members **MUST NOT** have duplicate names, after escape sequences have been processed. In other words, these collide:

```json
{"role":"reader","r\u006fle":"admin"}
```

The spelling changed, but the decoded member name is the same. [RFC 7493, section 2.3](https://www.rfc-editor.org/rfc/rfc7493#section-2.3)

That distinction matters because a superficial pre-parse check such as searching the raw body for repeated bytes is not an implementation. It misses escaped names, nesting, whitespace, and string contents that happen to resemble property syntax. Use a real JSON tokenizer or parser mode that exposes object pairs; do not turn a wire-format security rule into a regular expression.

## Reject while the pairs are still visible

The best boundary is the first component that turns untrusted bytes into an application value. It should apply the duplicate-name rule recursively, before its output reaches a generic object model, cache key, policy engine, or logger.

Python's standard decoder illustrates the shape. Its default behavior accepts repeated names and retains the last one, but its `object_pairs_hook` receives the pairs in each object and can reject them. [Python `json` documentation](https://docs.python.org/3/library/json.html#repeated-names-within-an-object)

```python
import json

def reject_duplicate_names(pairs):
    result = {}
    for name, value in pairs:
        if name in result:
            raise ValueError(f"duplicate JSON member name: {name!r}")
        result[name] = value
    return result

payload = json.loads(raw_body, object_pairs_hook=reject_duplicate_names)
```

This example is small on purpose. It makes two important choices visible:

1. The check runs as objects are built, so it also covers nested objects.
2. The comparison is on decoded names, so `"role"` and `"r\\u006fle"` cannot become two fields accidentally.

The exact API varies by runtime. Some libraries have a strict duplicate-detection option; others require a streaming parser, an event-based parser, or a wrapper around object construction. The invariant should be independent of the library: an untrusted JSON boundary produces either a value with unique member names at every object level or a rejection. Do not parse leniently and try to inspect the resulting map afterward.

For a public protocol, say the rule plainly in its contract:

```text
Each JSON object MUST contain unique member names after JSON string decoding.
Requests or events that violate this rule are rejected before schema validation,
authorization, or side effects.
```

That sentence is more useful than documenting which implementation happens to be deployed today. It tells SDK authors, edge teams, and downstream consumers which inputs are outside the contract.

## A valid signature can preserve an ambiguous message

Cryptographic authentication does not repair a representation whose semantics are under-specified. A body HMAC can prove that a sender emitted every byte of this message:

```json
{"tier":"basic","tier":"enterprise"}
```

It cannot make independent parsers agree which tier the message denotes. The signature answers “did this body arrive unmodified under the signing key?” The duplicate-name rule answers “does this body have an accepted application meaning?” They are separate checks.

This is especially important for systems that canonicalize JSON before signing. The JSON Canonicalization Scheme constrains its input to I-JSON and therefore requires JSON objects not to contain duplicate property names. Canonicalization is only deterministic after the system has rejected ambiguous input. [RFC 8785, section 3.1](https://www.rfc-editor.org/rfc/rfc8785#section-3.1)

The same sequencing applies to webhook handling. Capture and verify the protocol's specified representation first, then use a duplicate-aware parse before dispatching the event. [What Exactly Did Your Webhook Signature Verify?](https://my-slops.github.io/Blog/posts/2026/11/what-exactly-did-your-webhook-signature-verify/) covers the earlier byte-authentication boundary; it does not eliminate the need to define the parsed message's semantics.

There are cases where an event's producer is fully trusted and all consumers use the same deliberately chosen parser. Even there, rejecting duplicates is usually cheap insurance against an accidental library swap, an observability sidecar, or a migration that adds a second parser. The main exception is a legacy protocol that explicitly assigns a meaning to duplicates. Preserve that meaning end to end or translate it at one controlled boundary; silently applying a new rejection policy can itself be a breaking change.

## Test the parser boundary, not just the schema

A conventional schema suite will likely contain a fixture like this:

```json
{"operation":"transfer","amount":5000}
```

It should also contain the inputs that an object model normally hides:

```text
Given: {"operation":"preview","operation":"transfer"}
When: the public HTTP handler receives it
Then: the handler rejects it before authorization or side effects

Given: {"outer":{"mode":"safe","mode":"unsafe"}}
When: the parser processes a nested object
Then: the same rejection occurs

Given: {"role":"reader","r\\u006fle":"admin"}
When: JSON escapes are decoded
Then: the handler recognizes duplicate member names and rejects it

Given: a signed event with duplicate member names
When: signature verification succeeds
Then: parsing still rejects the event before dispatch
```

Run those fixtures at every raw-JSON boundary: public APIs, webhook receivers, queue consumers, configuration loaders, and gateways that parse bodies before forwarding them. A unit test for the application parser is necessary, but it cannot prove that an upstream component will not interpret the body differently first.

Also record the rejection without storing the full body by default. A bounded reason such as `duplicate_json_member`, the route, a request ID, and perhaps the duplicate name are usually enough to diagnose a client contract bug. Raw payloads can contain credentials or customer data, and their logging creates a different boundary to secure.

## Trade-offs

Strict duplicate rejection reduces permissiveness. A previously accepted client might have unknowingly relied on last-wins behavior, and a migration from a lenient parser can expose it. Treat that as a compatibility change: measure rejections in a report-only path where appropriate, notify owners, and publish a cutoff rather than surprising every integration at once.

Not every JSON document needs a hand-built streaming parser. If an internal configuration file is generated and consumed by one tightly controlled process, a default decoder may be enough. The cost rises when the same document crosses teams, languages, proxies, signature verifiers, or policy engines—exactly the places where “we all happen to use the same parser” stops being a meaningful guarantee.

The principle is narrower than “JSON is unsafe.” JSON with unique member names is widely interoperable. The problem begins when a protocol leaves a security-relevant choice to whichever parser sees the document next.

## References

- IETF, [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259#section-4)
- IETF, [RFC 7493: The I-JSON Message Format](https://www.rfc-editor.org/rfc/rfc7493#section-2.3)
- IETF, [RFC 8785: JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785#section-3.1)
- Python Software Foundation, [`json` — JSON encoder and decoder](https://docs.python.org/3/library/json.html#repeated-names-within-an-object)
- This repository, [What Exactly Did Your Webhook Signature Verify?](https://my-slops.github.io/Blog/posts/2026/11/what-exactly-did-your-webhook-signature-verify/)

## Final Take

An object is not a protocol contract merely because a JSON parser constructed one. If a field affects authorization, routing, execution, or signed data, the system needs one unambiguous meaning before any of those decisions run.

Reject duplicate JSON names at the first parse boundary. Then a gateway, validator, signer, and application can disagree about ordinary implementation details without disagreeing about what the message said.

## Changelog

- 2026-12-21: Initial publication.
