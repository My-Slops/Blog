---
title: "OAuth Redirect URIs Need Exact Addresses"
date: "2026-12-23"
updated: "2026-12-23"
created_at: "2026-12-23T10:00:00-05:00"
published_at: "2026-12-23T10:00:00-05:00"
scheduled_at: "2026-12-23T10:00:00-05:00"
slug: "oauth-redirect-uris-need-exact-addresses"
description: "An OAuth redirect URI is the address to which an authorization server delivers a credential. Treat it as a registered capability, not as a routing hint to be normalized or prefix-matched."
summary: "Redirect URI validation decides where an authorization code may be delivered. Register complete addresses, compare them exactly, bind the chosen value to the authorization code, and model the native-app loopback-port exception narrowly rather than building a permissive URL matcher."
tags: [security, authorization, API design, software engineering]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/oauth-redirect-uris-need-exact-addresses/"
license: "MIT"
audience: "general"
reading_time: "8 min"
---

## TL;DR

An OAuth authorization server is about to send a browser to this address:

```text
https://client.example/oauth/callback?code=...&state=...
```

That address is not a post-login preference. It determines which application endpoint receives a freshly issued authorization response. If a client registration accepts `https://client.example` and the server tries to be helpful with paths, query parameters, percent encoding, or subdomains, it has quietly expanded the set of places that may receive a credential.

For ordinary web clients, register complete redirect URIs and use exact string matching. Bind the exact URI used at the authorization endpoint to the authorization code, then require the same value at the token endpoint. Native loopback redirects are a real, deliberately narrow exception: their port may vary because the application obtains an ephemeral local port. They are not a reason to turn every redirect registration into a pattern language.

## The address receives a credential

Consider a client registered with an authorization server. A team wants several callback pages, so it stores a broad value and writes a permissive validator:

```ts
// Incorrect: illustrative of a policy that is too broad.
function acceptsRedirect(uri: string): boolean {
  return uri.startsWith("https://client.example/oauth/");
}
```

It seems harmless. Every matched URL belongs to the product's domain, and the application can decide what to do after the browser returns.

But the authorization server's decision comes *before* that application routing. It sends an authorization code to the supplied address. A callback endpoint that redirects to an arbitrary `next` URL, exposes a response to a third-party script, has a separate ownership model, or simply is not designed to handle OAuth results can become a code-delivery path.

The OAuth 2.0 Security Best Current Practice says authorization servers must use exact string matching when comparing a client redirect URI with a pre-registered one. It makes one exception for the port in native-app localhost redirects. The purpose is not aesthetic consistency: exact matching helps prevent authorization-code and token leakage, and it helps detect mix-up attacks. [RFC 9700, section 2.1](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.1) is unusually clear about both the rule and the reason.

Treat the registered value as a capability list:

```text
client web-dashboard may receive an authorization response at
  https://dashboard.example.com/oauth/callback

client desktop-app may receive an authorization response at
  http://127.0.0.1:{ephemeral-port}/oauth/callback
  (only the port is variable, under the native-app loopback rule)
```

This framing changes review questions. Instead of asking whether an input looks like one of your URLs, ask whether the exact endpoint is authorized to receive this response for this client.

## URL parsing is not an authorization policy

A URL parser is useful for *registering* and validating a candidate configuration. It is not a safe substitute for the match policy itself.

These values can be meaningfully different redirect addresses even if some browser or library APIs make them look related:

```text
https://client.example/oauth/callback
https://client.example/oauth/callback/
https://client.example/oauth/callback?flow=link
https://client.example/oauth/callback%2fextra
https://client.example/oauth/callback@attacker.example/
https://client.example.evil.example/oauth/callback
```

The last two are familiar parser traps. The more common production problem is less theatrical: a prefix match admits an unreviewed route below a callback path, a host suffix check accepts an attacker-controlled sibling domain, or normalization lets a configuration change alter the address that the authorization server will call.

Do not repair that with an ever longer denylist. A comparison such as this is intentionally boring:

```ts
// `registeredRedirectUris` contains complete strings approved at registration.
function registeredRedirectMatches(
  registeredRedirectUris: ReadonlySet<string>,
  requestedRedirectUri: string,
): boolean {
  return registeredRedirectUris.has(requestedRedirectUri);
}
```

This is not an instruction to store unchecked strings. Registration should reject malformed URIs and enforce the product's client-type requirements. The important separation is:

1. Registration validates and approves a complete address.
2. Authorization compares the request's submitted string to that approved address exactly.
3. The server records the approved string with the resulting authorization code.
4. Token exchange requires the same string if `redirect_uri` was present in the authorization request.

The original OAuth specification already requires the `redirect_uri` at the token endpoint to be identical when it was supplied in the authorization request. [RFC 6749, section 4.1.3](https://www.rfc-editor.org/rfc/rfc6749.html#section-4.1.3) makes the authorization code specific to more than just a client ID. That binding catches a class of code-substitution and confused-flow failures that a token-endpoint check of `client_id` alone cannot express.

## Broad registrations create a second routing system

Pattern registrations are appealing because production systems have environments, white-label hosts, callback variants, and customers with their own domains. They also make the authorization server implement a second, security-sensitive router.

Suppose it accepts this conceptual registration:

```text
https://*.tenant.example/oauth/*
```

Now someone must define all of its semantics:

- Does `*` cross dot boundaries, slashes, or percent-encoded slashes?
- Is `tenant.example.evil.example` included by a string suffix check?
- Can an unclaimed or expired tenant subdomain be registered by someone else?
- Which service owns every matching callback route?
- Does a callback route redirect based on a query parameter after it receives a code?

None of those questions is merely URL hygiene. Each changes the set of recipients of authorization responses. RFC 9700 documents attacks arising from URI patterns and uses a wildcard subdomain example to show how naive matching can send a user agent to an attacker-controlled location. [Its redirect-URI validation discussion](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.1) is worth reading before adding wildcard support.

The practical answer is usually to register each full callback URI. If a client really needs multiple callbacks, make them separate explicit entries and make the client select one from a static, reviewed set. If the product needs per-tenant identity, prefer a stable callback controlled by the OAuth client and carry tenant selection in server-side transaction state or a separately validated application parameter. Do not make every tenant host a credential receiver merely because it is convenient for routing.

There are legitimate systems where clients are dynamically registered or customer domains are deliberately part of the protocol. Those designs need a real ownership-verification and lifecycle model: prove control before registration, constrain exactly what may vary, remove entries when ownership or tenant state changes, and test the matcher as a security component. "We checked that it ends in our domain" is not that model.

## The native-app exception should stay small

Desktop native applications cannot reliably reserve one TCP port forever. A sensible client opens a local listener, receives an OS-assigned port, and then starts the authorization request. Requiring an exact pre-registered port would make that normal design impossible.

[RFC 8252](https://www.rfc-editor.org/rfc/rfc8252.html#section-7.3) therefore requires an authorization server to allow any port for a loopback IP redirect URI used by a native app. It also says native clients should register the complete URI, including its path, and require exact matching except for that port component. The same guidance recommends literal loopback IP addresses over `localhost`, and says the local listener should be opened only for the authorization request and closed after the response arrives.

That exception has a bounded policy shape:

```text
client type: native public client
scheme:      http
host:        exactly 127.0.0.1 or [::1]
port:        any valid port
path:        exactly /oauth/callback
query:       registration policy decides; do not accept arbitrary additions
```

It is not equivalent to accepting `http://anything:random-port/...`, accepting a loopback hostname that a device may resolve unexpectedly, or disregarding the path. For native apps, PKCE remains essential: a different local application can sometimes intercept a custom-scheme or local callback, and the code verifier binds the returned code to the client instance that began the flow. RFC 8252 requires public native app clients to implement PKCE and authorization servers to support it. PKCE reduces the value of an intercepted code; it does not make an overbroad redirect allowlist harmless.

## Test the rejects, not just the working login

A browser test that completes the happy-path sign-in proves one registered URI works. It does not prove that every unregistered near-match fails. Make redirect validation a table-driven contract test.

| Registered URI | Submitted URI | Expected result |
| --- | --- | --- |
| `https://client.example/oauth/callback` | the exact same string | accept |
| `https://client.example/oauth/callback` | `https://client.example/oauth/callback/` | reject |
| `https://client.example/oauth/callback` | `https://client.example/oauth/callback?next=https://attacker.example` | reject |
| `https://client.example/oauth/callback` | `https://client.example.evil.example/oauth/callback` | reject |
| `http://127.0.0.1:0/oauth/callback` for a native client | `http://127.0.0.1:49381/oauth/callback` | accept only under the modeled loopback-port exception |
| `http://127.0.0.1:0/oauth/callback` for a native client | `http://127.0.0.1:49381/other` | reject |

Also test the second boundary. Obtain an authorization code using one accepted redirect URI, then attempt token exchange with a different registered URI, a syntactically similar URI, and no `redirect_uri` where the protocol requires one. They should all fail. Test the final callback endpoint for open redirects and for third-party resources that could observe code-bearing URLs before the client removes the authorization response from the browser address bar.

This is a useful place to apply the broader lesson from [A Test Environment That Skips Auth Is Not Staging](https://my-slops.github.io/Blog/posts/2026/09/a-test-environment-that-skips-auth-is-not-staging/): authentication integration is not a cosmetic shell around the product. The callback registry, authorization server, browser, and callback route have to be exercised together, because the security property spans all of them.

## Trade-offs

Exact registration makes operations more explicit. Adding a new regional hostname, preview environment, or callback route requires a registration change rather than simply deploying a route. That is intentional friction at a credential-delivery boundary. Automate the registration workflow if necessary, but keep an auditable inventory of the exact addresses that can receive responses.

It also does not solve every OAuth problem. Exact redirect matching does not replace state validation, PKCE, client authentication where applicable, issuer validation, consent controls, or secure callback handling. It prevents one particular kind of ambiguity: where the authorization server may deliver the result.

Nor is a literal string universally the only implementation detail. A protocol can define a constrained variation such as the native loopback port. The safety property is not "never parse URLs." It is that every allowed difference is specified, tied to client type, and small enough to test exhaustively. General-purpose URL equivalence is a poor place to discover the actual security contract.

## References

- IETF, [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html)
- IETF, [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749.html)
- IETF, [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252.html)
- IETF, [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636.html)

## Final Take

An OAuth redirect URI is an approved recipient for an authorization response. Register complete addresses, compare them exactly, and bind the address used to the code that was issued. When a platform demands an exception, model only that exception—such as the loopback port for a native client—rather than teaching a generic URL matcher to decide where credentials may go.

## Changelog

- 2026-12-23: Initial publish.
