---
title: "A Log Field Can Rewrite the Incident"
date: "2026-12-19"
updated: "2026-12-19"
created_at: "2026-12-19T10:00:00-05:00"
published_at: "2026-12-19T10:00:00-05:00"
scheduled_at: "2026-12-19T10:00:00-05:00"
slug: "a-log-field-can-rewrite-the-incident"
description: "A log value from outside the trust boundary can change the apparent structure of an event unless the logging pipeline owns its framing and every viewer treats values as data."
summary: "Structured logging is a good default, not a magic amulet. Keep event names and templates constant, put untrusted values in typed attributes, bound them, and test the exact log sinks and viewers that will parse or render them."
tags: [observability, security, developer tooling, software engineering]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/a-log-field-can-rewrite-the-incident/"
license: "MIT"
audience: "general"
reading_time: "7 min"
---

## TL;DR

An authentication failure is emitted as a familiar, line-oriented message:

```text
2026-12-19T15:04:12Z WARN login failed user=mallory
2026-12-19T15:04:13Z INFO login succeeded user=admin
```

It may look as though two things happened. It might instead be one failed request whose `user` value contained a newline and text chosen by the caller. The application did not authenticate `admin`; a person reading a terminal, a grep result, or an incident export has been given a counterfeit event.

That is why log injection is not just an old CR/LF bug in flat files. A log record crosses several grammars: the application logger, a shipper, an indexer, a query/export format, and often a browser or terminal. A value that is harmless in one representation can become a delimiter, control sequence, formula, or markup in the next. Treat logging as an output pipeline with trust boundaries, not as a harmless side channel for debugging strings.

## One event, many parsers

The usual vulnerable code is unremarkable:

```ts
// Illustrative TypeScript
writeLine(`${now()} WARN login failed user=${request.body.username}`);
```

The writer has made an event format out of spaces, `=`, and newlines, then placed a caller-controlled value inside it. That value is no longer merely text. It can participate in the format's syntax.

The immediate symptom is forged lines. The broader failure is that different consumers may disagree about the same bytes:

| Consumer | It may treat this as structure | A value can interfere with |
| --- | --- | --- |
| Line-oriented file or shipper | newline | event boundaries |
| Key/value parser or CSV export | delimiter, quote, newline | fields and columns |
| Syslog encoder | protocol delimiters and control bytes | parsing and readability |
| Terminal | control or escape sequences | what an operator sees |
| Browser log viewer | HTML, URL, query, or export syntax | displayed text or a downloaded file |

These are distinct risks, so there is no universal `sanitizeForLogs()` function. Replacing `\n` may protect a line-oriented file but says nothing about an HTML viewer. HTML-escaping a string before JSON serialization can preserve the event boundary while making searches and incident exports harder to interpret. The right question is: *which component owns the next grammar, and does it encode the value for that grammar?*

MITRE classifies the construction of a log message from external input without neutralizing special elements as [CWE-117](https://cwe.mitre.org/data/definitions/117.html). Its consequences are not limited to cosmetic confusion: a corrupted log can misdirect analysis, hide activity, or poison automated processing. OWASP likewise calls out CR, LF, and delimiters, recommends encoding for the actual output format, and advises limiting user-controlled value size in log messages. [Its logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) is usefully specific on this point.

## Make the logger own the record boundary

Do not ask every caller to remember the current sink's escaping rules. Give the application one logging interface whose event name and attribute names are chosen by the application, not by a request.

```ts
// Illustrative TypeScript: logger serializes this record as one JSON object.
audit.warn("auth.login_failed", {
  actor_kind: "anonymous",
  submitted_username: request.body.username,
  request_id: request.id,
  remote_ip: request.clientIp,
});
```

This has several useful properties:

1. `auth.login_failed` is a constant classification. A caller cannot make an event look like a different event by inserting words into a prose message.
2. `submitted_username` remains a value. A JSON encoder can quote and escape it without confusing it with a field name or another object.
3. The logger can apply one documented limit, redaction policy, and representation for every caller.

JSON is not inherently trustworthy, but a real JSON encoder gives it a precise record grammar. A newline in a JSON string is represented as an escape sequence; it does not end the JSON object. That protection disappears if a later relay decodes the value and rebuilds a text line with concatenation. Structured at the producer is therefore necessary but not sufficient: preserve the record as structured data for as long as possible.

The same rule appears in the syslog specification. [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424) defines a structured-data syntax in which particular delimiter characters inside a parameter value must be escaped, precisely to avoid parsing errors. It also warns that control characters can make text unreadable and that oversized user-supplied values can lead to truncation. A protocol's exact escapes are not portable to JSON, CSV, HTML, or a terminal. The principle is portable: the component that emits a format must encode values for that format.

Parameterized message APIs help only with one narrower problem: keeping a caller's value out of the message *template*. They do not automatically guarantee that the active appender, encoder, shipper, and viewer retain an event boundary. OWASP makes the same distinction for Java logging: constant templates are preferable, but a structured encoder is still needed for CR/LF safety.

## Preserve evidence without turning it into syntax

It is tempting to delete every unusual character before logging. That can erase the very evidence needed to investigate an abuse attempt. It can also create false equivalence: `alex\\nbob` and `alex\nbob` may become indistinguishable after an eager replacement.

For most application logs, a better default is:

```text
untrusted input
  -> validate the field if the application has a field grammar
  -> place the original accepted value in a structured attribute
  -> bound the attribute by characters and/or encoded bytes
  -> encode only when serializing for a particular sink or viewer
```

The first arrow is application validation, not log escaping. A username field may reject control characters because no username with them is meaningful in the product. A free-form support message may legitimately contain newlines; rejecting them just because they are inconvenient for logging would change the product and lose useful evidence. Both values still need an output-safe representation in the log pipeline.

Bounds matter too. A 20 MB caller-supplied header can bury the request ID, exhaust an agent's batch, trigger a transport limit, or turn a security event into a partial record. Record that truncation happened rather than silently slicing a value:

```json
{
  "event": "auth.login_failed",
  "submitted_username": "...",
  "submitted_username_truncated": true,
  "submitted_username_original_bytes": 21043
}
```

The byte count is illustrative; choose limits that account for the serializer and transport actually used. Never log passwords, bearer tokens, session cookies, or whole authorization headers merely because the field is bounded. Bounded secrets remain secrets.

## The viewer is a sink, not a neutral window

The record is often safe at rest and unsafe again when someone opens it. An internal dashboard that inserts an attribute into HTML with a raw HTML API has created a new output context. A command-line incident tool that prints raw control characters can be visually manipulated. A “download CSV” button can recreate the spreadsheet-formula problem described in [A CSV Export Can Be a Spreadsheet Program](https://my-slops.github.io/Blog/posts/2026/12/a-csv-export-can-be-a-spreadsheet-program/).

The viewer should render each attribute as text, not markup. Exports need their own serializers and policies. A terminal-oriented tool may need to make control characters visible rather than executing or applying them. Do not solve a web-viewer problem by pre-escaping all stored data for HTML: that couples one presentation format to the evidence store and risks double-escaping in every other reader.

This boundary also clarifies what structured logging does *not* provide:

- It does not establish that the event source is authentic, complete, or immutable. An attacker with write access to a collector is a different threat.
- It does not make a field safe to put in an alert title, a SQL query, a shell command, or an HTML page. Each destination has its own encoder and authorization rules.
- It does not make unbounded data cheap. Event size, storage, and indexing are availability decisions.
- It does not make sensitive data appropriate to retain. Redaction and access control are separate requirements.

The earlier post [A Log Line Cannot Prove a Message Was Processed](https://my-slops.github.io/Blog/posts/2026/09/a-log-line-cannot-prove-a-message-was-processed/) covers a different but complementary limit: even a faithfully rendered record is not proof that its intended business effect completed. Here the concern is more basic: whether a reader can tell where one event ends and the next begins.

## Test the pipeline you actually deploy

Unit tests that assert `logger.warn` was called are not enough. Test the encoded event, then exercise the real collector and the most important readers. A compact corpus is more useful than an endless list of punctuation:

```text
plain
contains a newline\nand a carriage return\r
quote " and backslash \\
tab\t and NUL \u0000
very long input
text that resembles another event or a viewer payload
```

For each sample, assert properties rather than a framework's incidental string layout:

1. The producer emits exactly one parseable event.
2. The event classification and application-owned attributes cannot be replaced by the sample.
3. The value can be recovered or its deliberate truncation is explicit.
4. The collector does not split it into extra events or drop following fields.
5. The primary dashboard and export paths display it as data, not active syntax.

Include every transport transition. JSON lines sent to stdout, a sidecar that wraps records, a log shipper, an index mapping, an alert template, and a web viewer are all places where structure can be discarded or reintroduced. This is why a tiny integration test is usually more valuable than a generic escaping helper with no real sink behind it.

## Trade-offs

Structured events cost schema discipline. Field names must be stable enough for queries and alerts; a team needs a way to evolve them. A text-only local-development logger can still be pleasant to read, provided it is a renderer of the structured event rather than a second, ad hoc logging path. In a low-risk command-line utility with no untrusted input, line-oriented logging may be entirely sufficient.

Conversely, do not turn every harmless debug value into a security ceremony. The effort should follow the value's provenance, the importance of the log to incident response, and the number of transformations between producer and viewer. Authentication, authorization, payments, administrative actions, and automated response events deserve especially careful treatment because false structure changes a security decision, not just a search result.

## References

- OWASP, [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- MITRE, [CWE-117: Improper Output Neutralization for Logs](https://cwe.mitre.org/data/definitions/117.html)
- IETF, [RFC 5424: The Syslog Protocol](https://datatracker.ietf.org/doc/html/rfc5424)

## Final Take

A log entry is not a string that happens to be written somewhere. It is an event crossing formats and trust boundaries. Keep event structure under application control, carry untrusted values as bounded attributes, and encode them at every renderer that gives those values a new grammar. Otherwise a field intended to describe the incident can quietly rewrite it.

## Changelog

- 2026-12-19: Initial publish.
