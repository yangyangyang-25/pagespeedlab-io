---
title: "Testing Mobile Performance on Real Devices"
description: "Why throttled desktop Chrome is a poor substitute for a mid-range phone, which metrics change most on mobile, and a repeatable test that a solo publisher can run."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "Monitoring"
articleType: "tutorial"
tags: ["Monitoring", "Web Performance"]
draft: false
seoTitle: "Testing Mobile Performance on Real Devices"
seoDescription: "Why throttled desktop Chrome is a poor substitute for a mid-range phone, which metrics change most on mobile, and a repeatable test that a solo publisher can run."
---

```bash
find dist -name "*.html" | wc -l
```

<figure class="evidence-figure"><img src="/images/evidence/mobile-performance-testing/evidence.png" alt="Terminal output counting the pages that need a mobile check" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The page count decides the sampling strategy: a small site can test every template, a large one needs a representative set.</figcaption></figure>

Desktop Chrome with network throttling is a useful approximation and a misleading one. It models bandwidth and latency, and it does not model the things that make a mid-range phone slow: a weaker CPU, less memory, and a browser that is also running everything else the user has open.

A page that scores 95 on a throttled desktop can be unpleasant on a three-year-old Android phone. The gap is almost always CPU-bound work, not bytes.

## What changes on a phone

Three differences matter, and each maps to a metric.

**CPU is slower by a factor of four to eight.** Parsing JavaScript, executing it, and laying out the page all take proportionally longer. A 200-millisecond task on desktop becomes a second on mobile, which is long enough to block an interaction.

**Memory is smaller, so caches are smaller.** A page that stays resident in a desktop browser may be evicted on a phone, which turns a repeat visit into a cold load.

**The viewport is narrower, so layout is taller.** More content stacks vertically, which means a larger layout area and more work for the same DOM.

The metric that moves most is INP, followed by LCP when the LCP element is text that depends on a web font.

## Pick devices, not a device

One phone tells you about that phone. A small set tells you about the range.

A workable set for a content site: one recent mid-range Android, one older Android still in use, and one iPhone a generation or two behind. Three devices cover the CPU range that matters, and the oldest one sets the floor.

The devices do not need to be current. A phone from four years ago is a better test target than this year's flagship, because the flagship hides exactly the problems the test is meant to find.

## Test on the network people actually have

Fast Wi-Fi hides the network cost; a throttled profile hides the CPU cost. Neither alone is representative.

Two runs are worth doing. One on Wi-Fi, which isolates CPU and rendering. One on a throttled 4G profile, which shows how the page behaves when bytes matter.

The comparison between the two is the useful output, and it should be recorded as a pair rather than as a single score. A page that is fast on Wi-Fi and slow on 4G has a transfer problem. A page that is slow on both has a CPU problem, and no amount of image compression will fix it.

## Measure the interaction, not just the load

Most mobile tests stop at load. The experience that users complain about happens after: a tap that does nothing for a second, a menu that opens late, a scroll that stutters.

Two checks are worth adding to the routine. Tap the primary navigation as soon as the page appears, and note whether it responds before the page has settled. Then scroll to the bottom while images are still loading, which is when layout shift and long tasks combine.

Both are qualitative, and both catch problems that a load-time score does not.

## Keep the test repeatable

An ad-hoc test on a borrowed phone produces an opinion. A repeatable test produces a trend.

Three things make it repeatable: the same device, the same network profile, and the same page. Record the result in a file with the date, so a regression can be attributed to a deploy rather than to a different phone.

For a site with a handful of templates, one page per template is enough. For a content site with one template, three articles of different lengths cover the range, because a short article and a long one stress different parts of the layout.

## What the numbers should change

A mobile test is only useful if it leads to a decision.

A high LCP on mobile with a fast desktop usually means the LCP image is too large for the connection, not that the server is slow. A high INP on mobile with a fast desktop means JavaScript is doing too much on the main thread. A high CLS on mobile only usually means a font swap that is invisible on a wide viewport because the text wraps differently.

Each of those points at a different fix, and none of them is visible in a single composite score.

## Verification

Check four things after a mobile pass.

The page reaches first paint before any script executes. The primary interaction responds within 200 milliseconds of a tap on the oldest test device. No layout shift occurs during the first scroll. And the result is recorded with the device and network profile, so the next run is comparable.

```bash
curl -s -o /dev/null -w "%{time_total}s\n" https://example.com/
```

The server time is the floor. If it is a large share of the total, the problem is not the device.

## Limitations and recommendation

This guide covers manual mobile testing for a static content site. It does not cover remote device farms, real user monitoring, or the attribution needed to split a metric by device class.

The recommendation is to test on an old mid-range phone, run both a Wi-Fi and a throttled pass, and record the result with enough context to compare later. A single score is not a measurement; a repeated one is.

Continue with [field data](/blog/field-data-performance/) and the [web vitals monitoring guide](/blog/web-vitals-monitoring-small-site/).
