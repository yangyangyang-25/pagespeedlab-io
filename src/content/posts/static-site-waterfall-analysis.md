---
title: "Read a Waterfall Chart for Static Site Optimization"
description: "Interpret request timing, blocking, and dependency chains in a waterfall, and identify the one change that removes the most delay."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Web Performance"
articleType: "troubleshooting"
tags: ["Web Performance", "PageSpeedLab.io"]
draft: false
seoTitle: "Read a Waterfall Chart for Static Site Optimization"
seoDescription: "Interpret request timing, blocking, and dependency chains in a waterfall, and identify the one change that removes the most delay."
---

## The symptom

The page has twelve requests and a two-second LCP. Nothing is large. Reading the waterfall produces a list of requests without an obvious culprit, which is the point where most people give up and try random optimizations.

A waterfall answers one question well: what was waiting for what. That is usually enough to find the delay.

## Read the four phases of each request

Every request in a waterfall has four segments, and knowing which one dominates tells you what kind of problem it is.

**Queueing and stalled** means the browser was busy or had too many connections open. A long stalled segment points at connection limits or a render-blocking resource ahead of it.

**DNS, initial connection, SSL** are setup costs. On a first visit to a new origin, this can be 300 to 600 milliseconds before a single byte of content arrives.

**Waiting (TTFB)** is server time. On a static site behind a CDN this should be under 100 milliseconds; a long segment means a cache miss or a distant origin.

**Content download** is transfer time. A long segment with a small file means a slow connection; a long segment with a large file means the file is too big.

## Look at the first row, not the total

The first request is the HTML document. Its TTFB sets the floor for everything else.

```bash
curl -s -o /dev/null -w "ttfb=%{time_starttransfer}s dns=%{time_namelookup}s connect=%{time_connect}s\n" \
  https://example.com/blog/example/
```

A TTFB above 300 milliseconds on a static site is a hosting problem, not a page problem. The cause is usually a cache miss at the edge, a redirect chain, or an origin in the wrong region.

```bash
curl -sI https://example.com/blog/example/ | grep -iE "cf-cache-status|x-cache|age"
```

A `MISS` status on a page that has been live for weeks means the cache key includes something that changes per request.

## Find the blocking chain

The waterfall's second row onward reveals dependency. A stylesheet that starts only after the HTML finishes is expected; a font that starts only after the CSS finishes is the classic chain.

```text
0ms    HTML            |==================|
120ms    CSS            |=======|
480ms      font         |=====|
```

That chain means the font cannot be discovered until the CSS is parsed. Preloading the font, or inlining the `@font-face` rule, breaks the chain and saves the difference.

```html
<link rel="preload" href="/fonts/inter-latin.woff2" as="font" type="font/woff2" crossorigin />
```

The `crossorigin` attribute is required even for same-origin fonts, because fonts are always fetched in CORS mode. Omitting it produces a duplicate fetch, which is worse than not preloading.

## Identify what starts late

A resource that starts hundreds of milliseconds after the HTML finished is usually waiting for something. Three causes account for most of it.

The URL is only discoverable after JavaScript runs, which means the preload scanner could not see it. An image set via CSS `background-image` is a common case.

The resource is behind a conditional that resolves after layout, such as a lazy-loaded element.

The resource is requested by a script that itself loaded late, creating a chain.

```bash
# Is the LCP image discoverable in the raw HTML?
curl -s https://example.com/blog/example/ | grep -c "evidence.png"
```

A count of zero means the image is not in the initial HTML and the preload scanner cannot find it.

## Distinguish first visit from repeat visit

A waterfall on a cold cache shows setup costs that a returning reader never pays. Both matter, and they have different fixes.

On a repeat visit, the setup segments disappear and the remaining cost is content download plus render. If the repeat-visit waterfall is still slow, the problem is bytes or blocking, not connection setup.

```bash
# Repeat visit with a warm cache
curl -s -o /dev/null -w "total=%{time_total}s\n" -H "Accept-Encoding: br" https://example.com/blog/example/
```

## Read the connection count as a signal

Browsers limit concurrent connections per origin, typically to six over HTTP/2 and more with multiplexing. A waterfall showing requests queued behind that limit indicates too many resources on one origin, which on a static site usually means an unconsolidated CSS or icon set.

```bash
grep -o '<link[^>]*rel="stylesheet"[^>]*>' dist/blog/example/index.html | wc -l
```

More than one stylesheet on an article page is worth investigating: each is a separate request, and on a slow connection the second may not start until the first completes.

Consolidating them at build time removes the queueing without changing any styling.

## Watch for the waterfall that is actually a redirect

A redirect appears as an extra row at the start and adds a full round trip. On a static site, redirects usually come from a trailing-slash mismatch or an `http` to `https` hop.

```bash
curl -sI https://example.com/blog/example | grep -iE "^(HTTP|location)"
```

Two `HTTP` lines mean two round trips before the document even starts. Fixing the link form removes the first one.

<figure class="evidence-figure"><img src="/images/evidence/static-site-waterfall-analysis/evidence.png" alt="Request timing waterfall showing a dependency chain between HTML, CSS, and font"><figcaption>Recorded waterfall for this site. The value of the chart is the ordering: a resource that starts late because it was only discoverable after another request is a chain, and breaking the chain removes more delay than compressing the file.</figcaption></figure>

## Keep a saved waterfall for comparison

A waterfall that lives only in a devtools session disappears. Export the HAR file and keep it next to the baseline measurements, so a later run can be compared against the same page state.

## Verification

After a change, re-run the waterfall with the same throttling and a cleared cache. Confirm the specific chain or late start you targeted is gone, and that the LCP timestamp moved earlier.

Then confirm on a repeat visit that the change did not introduce a new request. Preloads and hints sometimes duplicate fetches, which shows as two rows for the same URL.

## Limitations and recommendation

A waterfall shows what happened in one run. Run-to-run variance on a real connection is large, so a single capture is a hypothesis. Repeat the run three times and look for the pattern that appears in all three.

The recommendation is to read the first row, then the blocking chain, then the late starts, in that order. Most static-site delay is in one of those three places, and each has a specific fix that does not require changing anything else.

Continue with [improving LCP on a static site](/blog/improve-lcp-static-site/) and [font loading performance](/blog/font-loading-performance/).
