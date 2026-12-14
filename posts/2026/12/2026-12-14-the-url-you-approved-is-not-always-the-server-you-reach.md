---
title: "The URL You Approved Is Not Always the Server You Reach"
date: "2026-12-14"
updated: "2026-12-14"
created_at: "2026-12-14T10:00:00-05:00"
published_at: "2026-12-14T10:00:00-05:00"
scheduled_at: "2026-12-14T10:00:00-05:00"
slug: "the-url-you-approved-is-not-always-the-server-you-reach"
description: "An SSRF defense that validates a hostname once but lets an HTTP client resolve, redirect, retry, or fall back later has separated its policy check from the connection it meant to control."
summary: "Make an outbound-request policy follow the actual network hop. Resolve and classify every destination address, pin the approved address for that connection while preserving the intended hostname for TLS, and reapply the policy to redirects, retries, and fallback paths."
tags: [security, infrastructure, api design, reliability, developer tooling]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/the-url-you-approved-is-not-always-the-server-you-reach/"
license: "MIT"
audience: "general"
reading_time: "8 min"
---

## TL;DR

An outbound HTTP policy is often written as a check on a URL: parse it, allow an `https` scheme, reject a private-looking host, then hand the URL to a general-purpose client. That check can be correct about the input and still be disconnected from the socket the client later opens.

DNS resolution, connection selection, retries, and redirects are each opportunities for the destination to change. An SSRF defense needs to make its decision over the address used for each connection and every subsequent hop—not merely over the first hostname string.

For a tightly bounded integration, allowlist named services and make the client connect to the address it just approved while retaining the original hostname for HTTP `Host`, TLS SNI, and certificate verification. For user-chosen destinations, use a centrally enforced egress policy as a backstop, classify both IPv4 and IPv6 address space deliberately, disable automatic redirects or validate each redirect as a new request, and keep retries and fallback connections inside the same policy.

## The check that happened too early

Consider a “fetch an image by URL” endpoint. It receives this input:

```text
https://images.customer-cdn.example/avatars/42.png
```

The service parses the URL, checks that it uses HTTPS, looks up the hostname, sees a public address, and permits the request. It then calls an HTTP client with the original URL.

That last step quietly gives the client another destination decision. The client may resolve the hostname again when it opens a connection, try another address from a result set, retry after a transient failure, or follow a redirect. Any of those paths can reach an address that the first check did not approve.

This is a time-of-check/time-of-use problem, but the useful framing is more specific: the authorization target is not the text in a URL. It is the outbound connection and the protocol request sent over it.

The difference is observable even in ordinary tooling. curl's `--connect-to` option can send a request named `example.com` to a different network peer while preserving the original hostname for TLS and application protocols. That is a valuable diagnostic feature, not an SSRF technique to copy. It demonstrates why a hostname, a TLS name, and a socket destination are related facts rather than one fact. [curl documents that separation explicitly](https://curl.se/docs/manpage.html#--connect-to).

## DNS is an input to the decision, not a proof that the decision remains true

Resolving a name is necessary for a client that will connect by IP address, but a successful lookup does not bind all later work to its result. The OWASP SSRF guidance calls out the risk of a legitimate domain being bound to an internal address, and its current recommendation is unusually concrete: connect to the validated IP while preserving the original hostname for `Host`, SNI, and certificate verification; apply that destination policy to retries and fallback connections too. [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)

There are two common mistakes here.

**Resolving only for validation.** A service looks up `uploads.example` to decide whether it is acceptable, then calls `fetch("https://uploads.example/...")`. The HTTP client performs its own resolution later. The validation result and the connection target are no longer the same object.

**Approving one answer from a set.** A hostname can have IPv4 and IPv6 answers, multiple addresses for load balancing, or a changed answer after a retry. If the policy permits one answer while a fallback may select another, it has not actually constrained the fallback. A practical policy should decide whether every address in the eligible result set is acceptable, then make the client use an approved address rather than silently resolving again.

Avoid reducing this to a small hard-coded list of “bad IPs.” The [IANA IPv4](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry) and [IPv6 special-purpose registries](https://www.iana.org/assignments/iana-ipv6-special-registry/iana-ipv6-special-registry) are broader than the familiar RFC 1918 blocks. More importantly, an address can be appropriate or dangerous because of the deployment: a private service might be an intended dependency, while another address in the same private range might expose an administrative plane. The rule should derive from what this workload is allowed to reach, with an explicit IPv4-and-IPv6 classification policy.

## Preserve the name, pin the connection

For a known integration, the cleanest contract is usually not “accept arbitrary URLs.” It is “call this service, on this scheme and port, using this limited path shape.” The application owns the base URL and callers supply only business data or a bounded resource identifier.

When an application genuinely must choose a target at runtime, its request path needs an explicit handoff from policy to transport:

```text
parse URL
  -> require allowed scheme, port, and credential policy
  -> resolve host once for this hop
  -> classify every candidate address under the egress policy
  -> choose and pin an approved address for the connection
  -> send Host/SNI and verify the certificate for the original hostname
  -> handle redirect, retry, or fallback as a new hop under the same policy
```

The code will be client- and language-specific. The invariant is not. A conceptual interface makes the boundary visible:

```ts
type ApprovedHop = {
  url: URL;
  address: string;       // selected only after policy classification
  serverName: string;    // original normalized hostname for Host/SNI/cert checks
};

async function approveHop(input: string): Promise<ApprovedHop> {
  const url = parseAndNormalizeHttpsUrl(input);
  requireAllowedPort(url.port);
  rejectUserInfo(url);

  const answers = await resolver.lookupAll(url.hostname);
  if (answers.length === 0 || answers.some((a) => !egressPolicy.allows(a))) {
    throw new Error("destination is not permitted");
  }

  return { url, address: chooseApprovedAddress(answers), serverName: url.hostname };
}

// The transport must connect to hop.address; it must not resolve url.hostname again.
// It still sends the hostname and verifies TLS for hop.serverName.
await requestWithPinnedAddress(await approveHop(untrustedUrl), {
  followRedirects: false,
});
```

This is pseudocode, not a claim that every HTTP library exposes safe pinning hooks. Some do not, and some platform load balancers, service meshes, or proxy clients own the actual connection. In those systems, move the enforcement point to the component that does choose the socket destination—often an egress proxy—or use a client whose resolution and dial path can be controlled together.

Do not “pin” by replacing the URL hostname with an IP address. That changes `Host`, breaks virtual hosting, and makes HTTPS certificate validation fail unless someone disables it. Disabling certificate verification to make a security filter work is a boundary failure, not a workaround.

## A redirect is a new destination request

Automatic redirect following is convenient because an HTTP response can send a client to a URL in `Location`. It is also a policy boundary. A permitted public URL can respond with a redirect to another hostname, a different port, or an address family the original request never used. OWASP therefore recommends disabling redirect following when it would bypass input validation. [Its URL guidance](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html#url) also advises building the request from a matched allowlist entry when the application has a finite set of trusted services.

The safe implementation choices are deliberately boring:

- Disable redirects for operations that do not need them.
- When they are required, stop after every response and run the `Location` target through the full parse, scheme, port, DNS, address, and connection policy again.
- Bound the number of hops and record the approved hostname and chosen address for each one.
- Drop credentials, sensitive headers, and request bodies unless the redirect policy explicitly allows forwarding them to the newly approved origin.

This is related to the broader argument in [A Sandbox With Open Egress Is an Export Path](https://my-slops.github.io/Blog/posts/2026/10/a-sandbox-with-open-egress-is-an-export-path/): a tool should have an operation with a destination policy, not a generic network primitive. The narrower implementation lesson here is that a destination policy must survive the HTTP client's own control flow.

## Retries must not escape the decision

A first attempt that used an approved address says nothing about a retry implementation. Many clients re-resolve names, use connection pools, race address families, or pick another address after an error. These can be correct availability behaviors, but they must remain within the egress contract.

Choose one of these policies explicitly:

| Policy | What a retry may do | Cost |
| --- | --- | --- |
| Pin for the logical request | Reuse only the approved address chosen for that request. | A transient failure at one healthy endpoint can fail the request. |
| Reapprove each attempt | Resolve and classify again, then connect only to the newly approved result. | More resolver work and a larger test surface. |
| Delegate to controlled egress | Send the intended hostname to a proxy that resolves and enforces the network policy. | The proxy becomes critical infrastructure and needs logging, availability, and change control. |

The first option is easiest to reason about for a short, sensitive operation. The second can suit services that legitimately use dynamic public infrastructure. The third is often the only enforceable option when many languages or third-party clients make outbound calls. What is not a policy is validating an address once and hoping a later library callback makes the same choice.

Network controls still matter. A workload that must never reach a metadata endpoint, administrative subnet, or arbitrary internal service should be unable to route there even if application code regresses. OWASP recommends network-layer restrictions alongside application controls. [Its network-layer guidance](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html#network-layer) describes limiting the application's available routes to legitimate flows. Treat that as defense in depth, not permission to omit application-level validation: a network rule usually cannot decide whether a public destination, method, path, or response body is appropriate for one product feature.

## Tests should observe where the request went

An SSRF test that asserts only “the validator rejected `127.0.0.1`” tests a parser, not the outbound path. A stronger test harness uses a controlled resolver and test servers to inspect the address actually dialed.

1. Resolve an approved hostname to a permitted test address during validation, then make a later lookup produce a blocked address. Verify the request cannot reach the blocked listener.
2. Return both IPv4 and IPv6 answers, with one disallowed. Verify the policy's documented behavior rather than allowing a fallback to decide it accidentally.
3. Have an approved server return a redirect to a blocked target. Verify the client either stops or rejects the second hop before connecting.
4. Force a retryable connection failure, then verify every retry and fallback uses a pinned or freshly reapproved destination.
5. Run the same cases through the deployed egress path, not only through a unit-test transport. A service mesh, proxy environment variable, or serverless networking layer can own the connection after application code thinks it has finished the job.
6. Log a bounded destination record for sensitive calls: normalized hostname, selected address, port, policy revision, redirect count, and outcome. Do not log full query strings or authorization material just to make this debuggable.

The important assertion is not that a string looked safe. It is that no unapproved connection was attempted.

## Trade-offs

Connection-time enforcement complicates ordinary operations. Public CDNs legitimately rotate addresses; dual-stack deployments may need both families; proxies may terminate TLS or select endpoints on the application's behalf; pinning can work against connection reuse and load balancing. A strict allowlist may therefore be inappropriate for a feature whose purpose is fetching arbitrary public URLs.

That feature still needs a threat model. It may require a controlled egress proxy, download size and time limits, a separate low-privilege network identity, content-type handling, and a decision about whether it may follow redirects. There is no universal `isSafeUrl` function that absorbs those product choices.

For a small internal integration, the opposite failure is common: building a generic URL fetcher where a service name and resource ID would have expressed the actual requirement. The less untrusted authority reaches the outbound client, the fewer DNS, redirect, and routing decisions the application needs to defend.

## References

- OWASP, [Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- IANA, [IPv4 Special-Purpose Address Space](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry.xhtml) and [IPv6 Special-Purpose Address Space](https://www.iana.org/assignments/iana-ipv6-special-registry/iana-ipv6-special-registry.xhtml)
- curl, [Name resolve tricks](https://everything.curl.dev/usingcurl/connections/name.html) and [`--connect-to`](https://curl.se/docs/manpage.html#--connect-to)
- This blog, [A Sandbox With Open Egress Is an Export Path](https://my-slops.github.io/Blog/posts/2026/10/a-sandbox-with-open-egress-is-an-export-path/)

## Final Take

The URL parser is not the component that opens the socket. If the security decision belongs to the outbound connection, put the enforcement where the destination is resolved, selected, and dialed—and carry it forward through redirects and retries.

That makes the real guarantee understandable: this workload connected only to destinations its policy approved, not merely to URLs that once looked acceptable.

## Changelog

- 2026-12-14: Initial publication on connection-time destination enforcement for SSRF defenses.
