---
title: "Preload, Prefetch, and Preconnect Without Waste"
description: "The three resource hints do different jobs at different times. How to pick the right one, and how a hint that fires too early makes a page slower than no hint at all."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "Web Performance"
articleType: "tutorial"
tags: ["Web Performance"]
draft: false
seoTitle: "Preload, Prefetch, and Preconnect Without Waste"
seoDescription: "The three resource hints do different jobs at different times. How to pick the right one, and how a hint that fires too early makes a page slower than no hint at all."
---

```bash
grep -rho 'rel="pre[^"]*"' dist --include='*.html' | sort | uniq -c
```

<figure class="evidence-figure"><img src="/images/evidence/preload-prefetch-preconnect-guide/evidence.png" alt="Terminal output counting the resource hints emitted in the build" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The count per hint type is the starting point: a page with more hints than critical resources is competing with itself.</figcaption></figure>

Resource hints are instructions about timing. They tell the browser to start work before it would otherwise discover the resource, and the value of that depends entirely on whether the work was going to be needed.

A hint for a resource the page needs immediately is a large win. A hint for a resource it might need later is a small win. A hint for a resource it never loads is a cost with no benefit, and the cost is paid by every visitor on every page.

## Preconnect buys a connection, not bytes

`preconnect` opens a TCP connection and, for HTTPS, completes the TLS handshake with a third-party origin before the page needs it.

The saving is real: a TLS handshake to a new origin costs two round trips, which on a slow mobile connection is easily 300 milliseconds. Doing it in parallel with HTML parsing rather than after it removes that from the critical path.

The cost is also real. An open connection consumes a socket, and browsers limit connections per origin and overall. Six preconnects to six third parties can starve the requests that actually matter.

The rule: preconnect to origins that will be used during the initial load, and no others. Analytics that load after the page is interactive does not qualify, and neither does a font host whose files are already self-hosted.

## DNS-prefetch is the cheap fallback

`dns-prefetch` resolves the hostname without opening a connection. It saves one round trip rather than three, and costs almost nothing.

It is the right hint for an origin that is used later in the page's life, and the wrong one for an origin used immediately, where `preconnect` dominates it.

```html
<link rel="dns-prefetch" href="https://analytics.example.com" />
<link rel="preconnect" href="https://fonts.example.com" crossorigin />
```

The `crossorigin` attribute on a preconnect to a font host is required. Without it the browser opens an anonymous connection and the font request opens a second one, which doubles the cost of the hint.

## Preload is for the critical path only

`preload` fetches a specific resource at high priority, before the parser discovers it. It is the strongest hint and the easiest to misuse.

It is correct for the LCP image, the font used above the fold, and a stylesheet that is discovered late. It is wrong for anything below the fold, for a resource the page may not need, and for a script that is not required for the first paint. When in doubt, the answer is no: an unnecessary preload competes for bandwidth with the resources that are genuinely blocking the first screen.

Two mistakes recur. Preloading an image that is also `loading="lazy"` produces a warning in the console and a wasted fetch. And preloading a font without `crossorigin` fetches it twice, because the font request is always CORS.

```html
<link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin />
```

The `as` attribute is required. Without it the browser fetches the bytes at low priority and then re-fetches them when it discovers the real use, which is worse than not preloading at all.

## Prefetch is for the next navigation

`prefetch` fetches a resource for a future page, at the lowest priority, when the browser is idle. It is the hint that improves perceived speed across a session rather than within a page.

It is appropriate for the most likely next page: the next article in a series, the category page a visitor is browsing. It is wasteful for a page most visitors never open, and it competes with the current page's requests on a slow connection.

The honest version of prefetch is one or two URLs, chosen from data rather than from intuition. A site that prefetches every link in the navigation has turned a hint into a background download, and on a metered connection that download is charged to the visitor for a page they may never open.

## Audit the hints you emit

Hints accumulate. A framework adds a preconnect for its font host, an analytics snippet adds another, and a plugin adds a preload for an image that was removed two redesigns ago.

Three checks find the waste. Count the hints per page and compare with the resources the page actually requests. Look for hints whose URL never appears in a request. And check that every preload has a matching `as` and, for fonts, `crossorigin`.

```bash
grep -o 'rel="preload"[^>]*' dist/index.html
```

A preload whose target does not appear in the network panel is a wasted fetch. That single check usually removes more bytes than any tuning of the hints that remain, and it takes less time than adding another hint.

## Verification

Check four things after changing hints.

Every preconnect is used during the initial load. Every preload names a resource that is requested within the first second. No preload targets a lazy-loaded element. And the number of hints per page is small enough to list by hand.

```bash
curl -s https://example.com/ | grep -c 'rel="preconnect"'
```

A count above four is usually a sign that hints were added per integration rather than per need.

## Limitations and recommendation

This guide covers resource hints for a static multi-page site. It does not cover `fetchpriority`, which adjusts priority without a separate fetch, or the interaction between hints and a service worker's cache.

The recommendation is to preconnect only to origins used during load, preload only what the first screen needs, and prefetch at most the single most likely next page. Then audit the hints as part of the build rather than once at launch.

Continue with [critical CSS](/blog/critical-css-inline-static/) and the [third-party script budget](/blog/reduce-third-party-scripts/).
