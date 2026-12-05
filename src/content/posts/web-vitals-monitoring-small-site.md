---
title: "Web Vitals Monitoring for Small Static Sites"
description: "Collect real-user measurements without a heavyweight analytics stack, and keep the monitoring script from becoming the problem."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Monitoring"
articleType: "tutorial"
tags: ["Monitoring", "PageSpeedLab.io"]
draft: false
seoTitle: "Web Vitals Monitoring for Small Static Sites"
seoDescription: "Collect real-user measurements without a heavyweight analytics stack, and keep the monitoring script from becoming the problem."
---

Monitoring a small site has an awkward constraint: the tools that give the best data cost more performance than the problem you are monitoring. A full RUM SDK is 30 to 60 KB and runs on the main thread, which on a content site is a meaningful fraction of the total script budget.

This tutorial sets up measurement with the smallest possible footprint, and puts a hard limit on what the monitoring code is allowed to cost.

## Prerequisites

- A site with at least a few hundred visits a month
- A place to send the data: an endpoint, a logging service, or a database
- The ability to add a small inline script

## Decide whether you need it at all

If the site has field data through a public dataset, that is enough to know whether users are affected. Custom monitoring is worth the cost when you need per-page or per-template granularity that the public dataset does not provide.

For a site under a few thousand visits a month, the public dataset is often too sparse to be useful, which is the case where a small custom collector earns its place.

## Use the native APIs directly

The three metrics are observable with `PerformanceObserver` and no library.

```js
// Inline, before any other script
function send(name, value, id) {
  const body = JSON.stringify({ name, value: Math.round(value), id, path: location.pathname });
  navigator.sendBeacon("/api/vitals", body);
}

let lcp = 0;
new PerformanceObserver((list) => {
  const entries = list.getEntries();
  lcp = entries[entries.length - 1].startTime;
}).observe({ type: "largest-contentful-paint", buffered: true });

let cls = 0;
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) if (!entry.hadRecentInput) cls += entry.value;
}).observe({ type: "layout-shift", buffered: true });

addEventListener("visibilitychange", () => {
  if (document.visibilityState !== "hidden") return;
  const id = sessionStorage.getItem("vital-id") ?? crypto.randomUUID();
  sessionStorage.setItem("vital-id", id);
  if (lcp) send("lcp", lcp, id);
  send("cls", cls * 1000, id);
});
```

That is roughly 700 bytes inline. It sends on page hide rather than on load, which is the only reliable moment for LCP and CLS.

`sendBeacon` is important: it queues the request without blocking the unload, which a `fetch` would not guarantee.

## Do not measure INP with a library either

INP needs interaction observations, which can be collected the same way.

```js
let worst = 0;
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.duration > worst) worst = entry.duration;
  }
}).observe({ type: "event", buffered: true, durationThreshold: 104 });
```

The threshold of 104 ms filters out interactions that cannot fail the metric, which reduces noise and work. Report `worst` on page hide alongside the others.

## Respect privacy without losing the signal

A measurement script that collects a path and a timing does not need a cookie or a persistent identifier. Session-scoped grouping is enough to avoid double-counting a reload, and it disappears when the tab closes.

If the site is subject to a privacy regime that requires consent for analytics, keep the collector to what is strictly necessary and document it on the privacy page. A first-party timing beacon with no identifier and no cross-site behaviour is a much easier case to make than a third-party analytics SDK.

The practical rule: collect the metric, the path, and a session id. Do not collect the user agent string, the referrer, or anything that could combine into a fingerprint.

## Set a budget for the monitoring code itself

A monitoring script that costs 40 KB to measure a 20 KB problem is a net loss. Set the budget before writing the collector.

| Component | Budget |
| --- | --- |
| Inline collector | under 1 KB |
| Endpoint request | one per page view |
| Main-thread work | no long task |

One request per page view, sent on hide, satisfies all three. A collector that sends on every metric and every interaction produces four requests per visit and a measurable cost.

## Sample rather than collect everything

At low traffic, collecting every page view is fine. At moderate traffic, sending a beacon on every view adds requests that themselves consume resources and skew the data they measure.

A simple sample rate keeps the cost proportional:

```js
if (Math.random() < 0.2) {
  // only 20 percent of page views report
}
```

Twenty percent of a few thousand views is still hundreds of samples per month, which is enough for a p75 per template. The bias introduced by sampling is small when the sample is random and the metric is a percentile.

## Aggregate on the server, not in the browser

Computing percentiles in the browser requires buffering many samples. Send raw values and aggregate in one place.

```sql
-- p75 LCP per path for the last 28 days
SELECT path,
       percentile_cont(0.75) WITHIN GROUP (ORDER BY value) AS p75
FROM vitals
WHERE name = 'lcp' AND created_at > now() - interval '28 days'
GROUP BY path
ORDER BY p75 DESC
LIMIT 20;
```

The `ORDER BY p75 DESC` is the useful part: it ranks the pages that are failing, which is what you need to decide what to fix.

## Watch for the collector becoming the regression

The most common failure of small-site monitoring is that the collector itself appears in the performance data. Check after deploying it.

```bash
# Confirm the collector did not add a script request
grep -c '<script[^>]*src=' dist/blog/example/index.html
```

If the collector is inline, that count should not change. If it is an external file, it should be one small request, and it should not be render-blocking.

<figure class="evidence-figure"><img src="/images/evidence/web-vitals-monitoring-small-site/evidence.png" alt="Measurement output collected from a small static site"><figcaption>Recorded measurements for this site. Sending values on page hide rather than on load is what makes LCP and CLS reportable without keeping the page alive, and it keeps the collector's own cost measurable.</figcaption></figure>

## Store the raw values, not the aggregate

An aggregate cannot be re-analysed when you later want a different percentile or a different time window. Store each measurement with its timestamp and path, and compute the summary at read time.

That decision costs a little storage and saves a re-instrumentation when the question changes, which it always does.

## Verification

Deploy the collector and confirm three things. The page's script count and size are unchanged beyond the inline budget. A page view produces exactly one request to the endpoint. The values arriving look plausible against a lab measurement of the same page.

Then confirm the aggregation query returns rows grouped by path. If every row has the same value, the collector is sending a constant rather than a measurement.

## Limitations and recommendation

Small-sample data is noisy. A page with thirty visits a month will produce a p75 that swings wildly, and treating that as a trend leads to wasted work.

The recommendation is to keep the collector under a kilobyte, send on hide, and aggregate per path over 28 days. For a small site that is enough to know which template is failing, which is the only question worth asking at that scale.

Continue with [using field data to prioritize fixes](/blog/field-data-performance/) and [creating a performance changelog](/blog/performance-changelog/).
