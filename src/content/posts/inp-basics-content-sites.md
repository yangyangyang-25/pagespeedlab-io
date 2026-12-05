---
title: "INP Basics for Static Content Sites"
description: "Understand what Interaction to Next Paint measures, why a static site usually passes, and how to find the script that breaks it."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Core Web Vitals"
articleType: "tutorial"
tags: ["Core Web Vitals", "PageSpeedLab.io"]
draft: false
seoTitle: "INP Basics for Static Content Sites"
seoDescription: "Understand what Interaction to Next Paint measures, why a static site usually passes, and how to find the script that breaks it."
---

Interaction to Next Paint replaced First Input Delay as the responsiveness metric, and the change matters for content sites. FID measured only the delay before an event handler started. INP measures the entire time from input to the next frame that reflects it, including the handler and any rendering work it triggers.

A static content site with no client-side interactivity usually passes INP without effort. When it fails, the cause is almost always a script that should not be there.

## Prerequisites

- A page you can open in a browser with devtools
- Optional: field data to see whether real users are affected

## What the metric actually measures

Three phases contribute to INP.

**Input delay** is the time between the input event and the moment the main thread is free to handle it. A long task already running will delay every interaction behind it.

**Processing time** is the event handler itself. A handler that does synchronous layout work, sorts a large array, or parses JSON contributes here.

**Presentation delay** is the time to paint the next frame after the handler finishes. A handler that mutates many DOM nodes causes a large presentation delay even if it runs quickly.

INP is reported at roughly the 98th percentile of interactions, so a single slow interaction can define the metric for a page. That is deliberate: the metric is meant to capture the worst experience a user has, not the average.

## Why a static site usually passes

If a page ships no JavaScript, there is no main-thread work to delay an interaction, and INP is essentially the browser's native responsiveness. That is the baseline for a content site, and it is why the target should be zero scripts rather than faster scripts.

The metric starts failing when a page adds interactivity that runs on the main thread: a client-side search, a filterable table, a theme toggle that re-renders a layout, or a third-party embed with its own event handling.

## Measure it locally

Field data tells you whether users are affected; local measurement tells you which interaction is slow.

```js
// Paste in the console, interact with the page, then read the output
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.duration < 40) continue;
    console.log({
      interaction: entry.name,
      duration: Math.round(entry.duration),
      target: entry.target?.tagName,
      startTime: Math.round(entry.startTime)
    });
  }
}).observe({ type: "event", buffered: true, durationThreshold: 40 });
```

The `target` tells you which element received the interaction. The `duration` tells you how bad it was. The `name` distinguishes a click from a keypress, which matters because keyboard interactions in a search field often reveal a handler that runs on every keystroke.

## Find the long task behind the delay

An INP of 300 ms with a handler that takes 20 ms means 280 ms was spent waiting for the main thread. That is input delay, and the cause is a long task that started before the interaction.

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(`long task ${Math.round(entry.duration)}ms at ${Math.round(entry.startTime)}`);
  }
}).observe({ type: "longtask", buffered: true });
```

Long tasks above 50 ms are worth naming. A single 400 ms task during page load will delay every interaction that happens while it runs, which is often the first interaction a reader makes.

## Measure on a device that resembles your readers

A desktop machine with a fast CPU will report interaction durations that no phone reproduces. The difference is not marginal: a handler that takes 30 ms on a laptop can take 150 ms on a mid-range phone, which is the difference between passing and failing.

Use devtools CPU throttling at 4x to approximate a mid-range device, and combine it with network throttling so the script itself arrives slowly. Measure the same interaction before and after a change under those settings.

Do not use the highest throttling preset for a content site. It models a device far slower than most readers use, and optimizing for it produces changes with no audience.

## Fix by removing, then by deferring, then by moving

The order matters because the cheapest fix is usually the correct one.

**Remove.** If the interaction is not essential to reading an article, delete it. A chat widget, a cookie banner that loads a framework, an animation library — none of these earn their main-thread cost on a content page.

**Defer.** Load the script on interaction rather than on page load. A search index that is only needed when someone focuses the search box can be fetched at that moment.

```js
const input = document.querySelector("#search");
input.addEventListener("focus", async () => {
  const { initSearch } = await import("./search.js");
  initSearch(input);
}, { once: true });
```

**Move off the main thread.** Work that must run but does not need the DOM — parsing, filtering, sorting a large list — can move to a worker.

```js
const worker = new Worker("/search-worker.js");
worker.postMessage({ query });
worker.onmessage = (event) => render(event.data);
```

Rewriting the handler to be faster is the last resort, because it usually yields less than removing the work entirely.

## Keep the presentation phase small

A handler can be fast and still produce a slow INP if it causes a large repaint. Mutating hundreds of DOM nodes, changing a layout-affecting property on a container, or forcing synchronous layout by reading `offsetHeight` after a write all inflate presentation delay.

Batch DOM reads before writes, and prefer toggling a class on a container over updating many children.

<figure class="evidence-figure"><img src="/images/evidence/inp-basics-content-sites/evidence.png" alt="Measurement output for interaction timing on a static content page"><figcaption>Recorded measurement for this site. Interaction timings are only comparable when the same page state and device throttling are used, which is why the baseline is captured before any script change.</figcaption></figure>

## Verification

After a change, repeat the same interaction sequence and compare the durations for the specific interaction you targeted. Confirm the long task that preceded it is gone or shorter.

Then check that the page still works with JavaScript disabled, if the interaction was an enhancement. Removing a script should degrade the feature, not break the article.

## Limitations and recommendation

INP is a field metric with a long reporting delay, so a local improvement may take weeks to appear. Do not conclude a fix failed before a full reporting window.

The recommendation for a content site is to keep article pages at zero scripts and confine interactivity to pages that need it. Every script you keep is a future INP regression, and the cheapest way to pass this metric is to have nothing to measure.

Continue with [setting a JavaScript budget](/blog/javascript-budget-static-site/) and [reducing third-party scripts](/blog/reduce-third-party-scripts/).
