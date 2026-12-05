---
title: "Use Field Data to Prioritize Performance Fixes"
description: "Separate field from lab data, segment by device and geography, and choose the fix that moves the metric real visitors experience."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Core Web Vitals"
articleType: "tutorial"
tags: ["Core Web Vitals", "PageSpeedLab.io"]
draft: false
seoTitle: "Use Field Data to Prioritize Performance Fixes"
seoDescription: "Separate field from lab data, segment by device and geography, and choose the fix that moves the metric real visitors experience."
---

Lab measurements are reproducible and convenient. They are also a simulation of a device and a connection you chose. Field data is what actually happened to visitors, which makes it the better input for deciding what to fix — and the harder input to read, because it is aggregated, delayed, and segmented.

This tutorial covers how to read field data well enough to pick one fix, and how to avoid the two traps that make it useless.

## Prerequisites

- A site with enough traffic to produce field data, or a proxy such as your own RUM script
- Access to a field data source: Search Console's Core Web Vitals report, or a CrUX-based dashboard
- A way to segment by device

## Understand what field data cannot tell you

Three limitations shape how you use it.

It is delayed. Most field data aggregates over 28 days, so a change deployed today is invisible for at least a week and blended for a month.

It is aggregated. You get a distribution of page loads, not a per-page trace. A p75 LCP of 3.1 seconds does not tell you which element was slow on which load.

It is sparse for small sites. Below a traffic threshold, there is no data at all, and the report shows nothing rather than showing zero.

Given those limits, field data answers one question well: which metric, on which device class, is failing. It does not answer why. That is what the lab run is for.

## Read the distribution, not the average

Field reports usually show p75 because it represents the experience of the slowest quarter of visits. That is a deliberate choice: optimizing the median hides the users who are actually suffering.

```text
Mobile p75:  LCP 3.4s   INP 180ms   CLS 0.06
Desktop p75: LCP 1.6s   INP 90ms    CLS 0.03
```

That pair of lines is a diagnosis. Mobile LCP is failing and desktop is fine, which points at a condition that affects mobile specifically: a larger image selected by `srcset`, a font that is slow on a mobile connection, or a CPU-bound script that delays rendering on a slower device.

If both were failing equally, the cause would be page-level and device-independent, such as a render-blocking stylesheet.

## Segment before concluding

Aggregate numbers hide the pattern that tells you what to fix. Two segmentations are worth the effort.

**Device class.** Mobile versus desktop, as above. A large gap means the page adapts badly to constrained conditions, which is almost always an asset or a script.

**Geography or connection type.** A site served from a single region will show worse LCP for distant visitors. That is a hosting fix — a CDN or an additional region — not a page fix.

```bash
# Check where the origin actually serves from
curl -sI https://example.com/ | grep -iE "cf-ray|server|x-cache|age"
```

If the response shows a single edge location for a global audience, geography is the dominant variable and page-level optimization will move the number less than expected.

## Turn the finding into one hypothesis

Each field pattern maps to a small set of causes. Pick one and test it.

| Field pattern | Hypothesis | Test |
| --- | --- | --- |
| Mobile LCP much worse | Larger image variant chosen | Check `sizes` in built HTML |
| Both devices, text LCP | Font blocks render | Remove font, re-measure |
| Both devices, image LCP | Image too large or lazy | Check dimensions and `loading` |
| Mobile INP worse | CPU-bound script | Profile on a throttled device |
| CLS on one template | Late-injected element | Inspect that template's layout |

The test column matters. A hypothesis you cannot test is a guess, and a guess applied to a live site produces a change you cannot evaluate.

## Re-measure with the same conditions

Once the hypothesis is confirmed in the lab, deploy and wait. The field number will move slowly, and the way to read it is against a fixed baseline.

```bash
# Snapshot the field numbers on the day of the deploy
date -u +"%Y-%m-%dT%H:%M:%SZ" > work/perf/deploy-date.txt
```

Check the field report two weeks later. A change that moved lab LCP by 600 ms should move field p75 by something in the same direction; if the field number is unchanged after four weeks, the lab was measuring a condition your readers do not have.

## Do not optimize a metric that is already good

Field data is also a stopping signal. If LCP, INP, and CLS are all in the good range on both device classes, further work has no measurable audience.

That is worth stating because the alternative is common: a site with green field metrics spends a month chasing a lab score, ships changes that add complexity, and ends with the same field numbers plus a new dependency.

<figure class="evidence-figure"><img src="/images/evidence/field-data-performance/evidence.png" alt="Performance measurements and segmentation used to prioritise fixes"><figcaption>Recorded measurement for this site. Comparing segments rather than the aggregate is what turns a metric into a cause; the numbers here are only useful alongside the device and connection conditions they were taken under.</figcaption></figure>

## Verification

Confirm three things before closing a field-data investigation. The segmented numbers show the failing group clearly. The lab test reproduces the same failure under conditions that approximate that group. And the deployed change is visible in the built output — a different image variant, one fewer blocking resource, a `fetchpriority` attribute.

Then confirm the field number moved in the expected direction after a full reporting window.

## Limitations and recommendation

Field data cannot diagnose. It tells you where to look, and the lab tells you what to change. Using either alone produces either a plausible fix that does nothing or a local improvement that no visitor experiences.

The recommendation is to segment first, form one hypothesis, test it in the lab, and verify in the field after a full window. That sequence is slower than optimizing the score, and it is the only one that produces a change you can defend.

Continue with [auditing Core Web Vitals](/blog/core-web-vitals-audit/) and [reading PageSpeed Insights without chasing the score](/blog/pagespeed-insights-workflow/).
