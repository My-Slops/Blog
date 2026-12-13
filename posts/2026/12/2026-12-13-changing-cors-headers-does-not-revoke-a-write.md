---
title: "Changing CORS Headers Does Not Revoke a Write"
date: "2026-12-13"
updated: "2026-12-13"
created_at: "2026-12-13T10:00:00-05:00"
published_at: "2026-12-13T10:00:00-05:00"
scheduled_at: "2026-12-13T10:00:00-05:00"
slug: "changing-cors-headers-does-not-revoke-a-write"
description: "CORS controls what a browser script may do with a cross-origin response. It is not the API's authorization layer, and a cached preflight can let an already-approved browser send an actual request after a CORS policy change."
summary: "Treat CORS as a browser interoperability policy, not a permission check. Enforce every write at the server, use CSRF defenses for cookie-authenticated browser sessions, and remember that a preflight cache may suppress a new OPTIONS check without authorizing the actual request."
tags: [security, web development, api design, authorization, browser]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/changing-cors-headers-does-not-revoke-a-write/"
license: "MIT"
audience: "general"
reading_time: "7 min"
---

## TL;DR

Removing an origin from `Access-Control-Allow-Origin` changes what a browser will expose to JavaScript. It does not turn that header change into an authorization decision at the API.

In particular, a browser can reuse a successful CORS preflight from its dedicated preflight cache and send a later actual request without another `OPTIONS` request. If the API performs a state change before returning a response without the new CORS headers, the browser may hide that response from the script after the write has already happened.

Authorize the request at the server. For cookie-authenticated browser sessions, apply CSRF defenses as well. CORS is valuable, but it governs a browser's cross-origin script behavior—not whether your API should perform an effect.

## The CORS change that looked like an emergency switch

An operations team discovers that `https://partner.example` has too much access to an administrative API. They remove that origin from the CORS allowlist and redeploy. The API route is still reachable at `https://api.example`, and its handler still trusts a session cookie plus a loosely scoped server-side role.

The next request from the partner page fails in its console with a CORS error. It is tempting to call the incident contained.

That conclusion is too strong. CORS is a protocol implemented by participating user agents. It controls whether a script running at one origin can make particular cross-origin fetches and inspect the response. It is not a credential, an identity proof, or a server-side permission decision. A command-line client does not ask a browser's CORS policy for permission; neither does a native application or a compromised script operating from an already-authorized origin.

There is a more surprising browser-only failure mode too. Suppose the partner's application had recently made a preflighted request like this:

```http
OPTIONS /v1/users/42/disable HTTP/1.1
Origin: https://partner.example
Access-Control-Request-Method: DELETE
Access-Control-Request-Headers: x-requested-with
```

Before the policy change, the API replied:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://partner.example
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: DELETE
Access-Control-Allow-Headers: x-requested-with
Access-Control-Max-Age: 600
```

The Fetch standard gives user agents a CORS-preflight cache. A successful preflight populates that cache so later compatible requests can skip another preflight; entries expire after their `max-age`, but a browser may discard them sooner. That cache is distinct from the ordinary HTTP cache. [The Fetch standard](https://fetch.spec.whatwg.org/#cors-preflight-cache) and [MDN's preflight reference](https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request) both make this separation explicit.

At 10:05 the team removes `partner.example` from its CORS configuration. At 10:06, a browser with the cached preflight starts the actual `DELETE`. It may not issue a fresh `OPTIONS` first. The server receives the actual request. If the handler disables the user and only then produces a response without `Access-Control-Allow-Origin`, the browser prevents the partner's JavaScript from reading the response—but cannot undo the server-side action.

```text
cached preflight permits browser to send request
  -> API authenticates and authorizes (or fails to)
    -> handler performs effect
      -> response omits new CORS allowance
        -> browser withholds response from script
```

The error in the browser is evidence about response access. It is not evidence that the API rejected the write.

## The actual request is where authority belongs

A well-designed endpoint can safely receive a request from an unexpected origin, a direct HTTP client, a replay tool, or an internal caller because its own enforcement point decides whether the caller may perform the action.

That means authenticating the caller, authorizing the exact action and resource, and applying the effect only after those checks. The `Origin` header can be a useful input to a CSRF defense for browser traffic, but it is not an identity credential: non-browser clients can construct HTTP requests with a chosen header value.

The contrast is easiest to see in a handler shape:

```ts
async function disableUser(request: Request, userId: string) {
  const actor = await requireAuthenticatedActor(request);

  await requirePermission(actor, {
    action: "user.disable",
    resource: { type: "user", id: userId },
  });

  await requireCsrfProtectionForCookieSession(request);

  return users.disable(userId);
}
```

The names are illustrative. The ordering is the point. CORS middleware may decide which browser origins can use the response. It should not be the only thing standing between an HTTP request and `users.disable`.

This also changes how to investigate a CORS-related incident. Do not stop at a browser screenshot. Inspect application audit records, request traces, and the effect's durable state. A client can report a blocked CORS response even when the API accepted and executed the request. Conversely, an absent audit record establishes much more about the write than a frontend console message does.

## Preflight is a protocol check, not an access-control check

The name “preflight” encourages an understandable but wrong mental model: the browser asks whether a request is allowed, and the server's `204` answers yes. More precisely, it asks whether the target supports the CORS protocol for that origin, method, and relevant request headers. The standard calls it a check that the protocol is understood; its response can advertise allowed methods and headers for CORS purposes. [Fetch's CORS-preflight algorithm](https://fetch.spec.whatwg.org/#cors-preflight-fetch) also specifies that the preflight itself excludes credentials, even though a subsequent actual CORS request might use them.

That is a poor place to make a user-specific access decision:

- A preflight has no session-cookie credential for the server to validate.
- A compatible result can be reused from the browser's preflight cache.
- Not every cross-origin request is preflighted. A form submission and many "simple" requests take a different path.
- CORS has no authority over direct clients and no way to prove that a server-side effect should happen.

Preflight support can reduce the set of cross-origin browser requests that arrive at an endpoint. It is still not a replacement for authentication and authorization on the request that carries the action.

## CORS and CSRF solve different browser problems

CORS is often discussed alongside CSRF because both appear when a browser has cookies for one site and visits another. Their jobs differ.

CORS decides whether a script may use a cross-origin response. CSRF defenses decide whether a request that reaches a cookie-authenticated application was intentionally initiated in the application's own security context. `SameSite` cookies, anti-CSRF tokens, and carefully verified `Origin` or `Referer` signals can all contribute to the latter. Their applicability depends on the login flow, request type, and browser support; they should be chosen as a CSRF design, not as an accidental consequence of a CORS allowlist. [MDN's CSRF guide](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF) explains why cross-site form requests remain relevant and why `SameSite` is defense in depth rather than a complete answer.

There is one important overlap: a server that allows a hostile origin to make credentialed CORS requests and exposes their responses can create a serious browser-based data-access problem. In that case, CORS configuration matters enormously. But its role is still distinct from deciding whether the session's principal is allowed to read or change a particular resource. The safe response is to repair both boundaries: narrow the CORS policy and enforce the API's authorization policy.

## What to test when an origin must lose access

Treat an origin removal as a browser-policy deployment plus an authorization review. For a high-impact endpoint, test all of the following:

1. Make the actual endpoint request with an actor that should now be denied. Assert that the server rejects it before any effect, independent of its `Origin` header.
2. Warm a browser preflight using the former origin, then remove the origin and attempt the actual request while the preflight cache could still apply. Verify the API's audit trail and target state, not only the script-visible error.
3. Exercise a same-site and cross-site cookie-session path with the CSRF controls your product claims to use. Include a form-shaped request where relevant; do not test only a custom-header `fetch` call that happens to preflight.
4. Confirm that the API response now omits the former origin's allow header and that `Vary: Origin` is present when the server dynamically selects an allowed origin. This prevents a shared cache from confusing one origin's CORS response with another's.
5. Test a direct API client with equivalent credentials. It should meet the same authorization decision even though CORS is not part of that client path.

The fourth check is about correct CORS behavior. The first, second, third, and fifth establish that the write boundary is not delegated to it.

## Trade-offs

A strict CORS policy is still worth having. It limits which browser origins can read sensitive responses and, for preflighted requests, which cross-origin script requests a browser will send. It also makes accidental API exposure easier to detect during development.

The cost is operational: a distributed frontend may need a deliberate origin allowlist, credentialed requests cannot use a wildcard `Access-Control-Allow-Origin`, and dynamic origin handling must be paired with cache-aware response headers. The Fetch standard's CORS protocol and [MDN's configuration guidance](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/CORS) are the right references for those mechanics.

Do not solve that complexity by treating a permissive CORS setting as an authorization shortcut. A broad browser policy can expose a bad authorization decision; a narrow one can conceal it until a direct client, cached preflight, or ordinary form request reaches the same endpoint.

## References

- WHATWG, [Fetch Standard: CORS protocol and preflight cache](https://fetch.spec.whatwg.org/#cors-protocol-and-credentials)
- MDN, [Preflight request](https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request)
- MDN, [CORS configuration](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/CORS)
- MDN, [Cross-site request forgery](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
- This blog, [Revocation Is a Latency Requirement](https://my-slops.github.io/Blog/posts/2026/10/revocation-is-a-latency-requirement/)

## Final Take

CORS answers a browser question: may this script at this origin use this cross-origin response?

Authorization answers the production question: may this caller perform this action on this resource now?

Keep both boundaries narrow. But when an origin must lose the ability to cause a write, make the server deny the write. A changed browser header and a CORS error are not a revocation receipt.

## Changelog

- 2026-12-13: Initial publication on CORS policy, preflight caching, and server-side write authorization.
