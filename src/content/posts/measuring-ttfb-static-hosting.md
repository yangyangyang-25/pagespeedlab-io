---
title: "Measuring TTFB on a Static Host"
description: "Time to first byte on a static site is mostly geography. What the number includes, why a CDN makes it nearly constant, and the cases where it still goes wrong."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "Monitoring"
articleType: "tutorial"
tags: ["Monitoring"]
draft: false
seoTitle: "Measuring TTFB on a Static Host"
seoDescription: "Time to first byte on a static site is mostly geography. What the number includes, why a CDN makes it nearly constant, and the cases where it still goes wrong."
---

```bash
curl -s -o /dev/null -w "%{time_starttransfer}s\n" --max-time 10 https://pagespeedlab-io.pages.dev/
```

<figure class="evidence-figure"><img src="/images/evidence/measuring-ttfb-static-hosting/evidence.png" alt="Terminal output measuring time to first byte against the deployed site" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. A single measurement includes the connection setup, which is why it has to be compared with a second request rather than read alone.</figcaption></figure>

Time to first byte is the interval between a request and the first byte of the response. On a static site served from an edge network it should be small and nearly constant, which makes it a useful signal when it is not.

The number is often read as a server metric. On a static host it is mostly a measure of distance and connection reuse, and that changes what a bad value means.

## What the number includes

`time_starttransfer` in curl measures from the start of the request to the first byte received. That includes DNS resolution if it has not been cached, the TCP handshake, the TLS handshake for HTTPS, and the server's processing time.

On a first request to a new host, the handshakes dominate. A 300-millisecond TTFB on a cold connection can be 40 milliseconds on a warm one to the same URL.

That is why a single measurement is misleading. Two requests, one cold and one warm, tell you what the connection costs and what the server costs, and only the second is the number a returning visitor experiences.

## Why a CDN flattens it

An edge network serves the response from a location near the visitor, so the distance component shrinks to tens of milliseconds in most populated regions.

What remains is the connection setup, which is why HTTP/2 and HTTP/3 matter more than the server. A reused connection skips the handshake entirely, and a protocol that opens one connection for many requests removes the cost from every subsequent navigation.

A static site on an edge network with a warm connection should be under 100 milliseconds in most regions. Above 300 milliseconds, something is adding a hop.

## The cases where it goes wrong

Four causes, in order of frequency.

**The DNS record is not proxied.** The request goes straight to an origin in one region, and visitors on the other side of the world pay the distance. That is the most common cause of a TTFB that varies wildly by location.

**A redirect chain.** Each hop adds a round trip before the first byte of the final response. A `http` to `https` to `www` chain triples the number.

**A Worker in front of the static asset.** A Worker that does a fetch to an origin before responding adds the origin's latency to every request, which turns a static site into a proxied one.

**A cold cache at the edge.** The first request in a region fetches from the origin, and the visitor who triggers it pays for it. The second request is fast, which is why a single measurement can look bad and the site can be fine.

## Measure it the way a visitor experiences it

A single curl from one machine measures one path. Three measurements are worth taking.

A cold request to the hostname, which includes DNS and handshakes. A second request on the same connection, which is the number a returning visitor sees. And a request from a different region, using a tool that runs from multiple locations, which reveals whether the edge is actually serving locally.

The third is the one that catches an unproxied record, because the difference between regions becomes large rather than small.

## Cache status explains most outliers

A response served from the edge cache and a response fetched from the origin have different timings, and the header that distinguishes them is worth reading alongside the number.

A `cf-cache-status` of `MISS` on a page that should be cached means the request paid for an origin fetch. Repeating the measurement immediately usually shows a `HIT` and a much lower number, which confirms the first measurement was a cache fill rather than a routing problem.

Without that header, a slow first request and a slow site look identical.

## What to do with the number

If the cold number is high and the warm number is low, the connection is the cost, and the fix is protocol and preconnect rather than the server.

If both are high, the request is travelling somewhere it should not, and the fix is DNS or routing.

If the number is low but the page is slow, TTFB is not the problem, and the time is being spent on the HTML, the CSS, or the render. Chasing TTFB further is wasted effort.

## Verification

Check four things after a change.

The warm request is under the budget for the region. The difference between regions is small, which confirms the edge is serving locally. A request to a redirected URL shows one hop rather than three. And the HTML transfer time is a small share of the total page load.

```bash
for i in 1 2 3; do curl -s -o /dev/null -w "%{time_starttransfer} " https://example.com/; done; echo
```

The first number is typically higher. A second and third that stay high indicate a per-request cost rather than a connection cost.

## Limitations and recommendation

This guide covers TTFB measurement for a static site. It does not cover server timing headers, which a static host does not emit, or the synthetic monitoring services that measure from many regions on a schedule.

The recommendation is to measure cold and warm separately, compare regions, and treat a high warm number as a routing problem. TTFB is a useful signal precisely because a static site should not have one.

Continue with [the waterfall analysis](/blog/static-site-waterfall-analysis/) and [field data](/blog/field-data-performance/).
