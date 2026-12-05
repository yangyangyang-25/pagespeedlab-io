---
title: "Core Web Vitals Audit for SEO Pages"
description: "Audit LCP, INP, and CLS on a static site with field data first, lab data second, and a fix order based on what actually moves the metric."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Core Web Vitals"
articleType: "pillar"
tags: ["Core Web Vitals", "PageSpeedLab.io"]
draft: false
seoTitle: "Core Web Vitals Audit for SEO Pages"
seoDescription: "Audit LCP, INP, and CLS on a static site with field data first, lab data second, and a fix order based on what actually moves the metric."
---

Core Web Vitals measure three different things, and treating them as one score is the most common reason optimization work produces no visible improvement. LCP is about when the main content appears. INP is about how quickly the page responds to input. CLS is about whether the layout moves while the reader is looking at it.

A static content site usually has one dominant problem. Finding it is cheaper than fixing all three.

## Start with field data, because lab data is a simulation

Lab tools run a synthetic load on a fast machine with a throttled connection. They are reproducible and they are not your readers. Field data is what actual visitors experienced, aggregated over 28 days.

The distinction matters because the fixes differ. A lab LCP of 4.2 seconds with a field LCP of 1.8 seconds means the lab is simulating a slower device than your audience uses; optimizing for the lab would waste effort. The reverse — good lab, bad field — usually means a real-world condition the lab does not model, such as a slow third-party script that loads only for some users.

Check field data first. If the site has too little traffic for field data, treat the lab result as a hypothesis and validate any fix against a real device on a real connection.

## Measure LCP properly, including the element

LCP is not "when the page loaded." It is when the largest content element in the viewport finished rendering. That element is often an image, a heading, or a paragraph block.

```bash
# Identify the LCP element in a lab run
npx lighthouse https://example.com/blog/example-article/ \
  --only-categories=performance \
  --chrome-flags="--headless" \
  --output=json --output-path=/tmp/lh.json
python3 -c "
import json
d=json.load(open('/tmp/lh.json'))
for item in d['audits']['largest-contentful-paint-element']['details']['items'][:1]:
    print(item)
"
```

Knowing the element changes the fix. An image LCP needs a smaller image, a preload, or a priority hint. A text LCP needs the font to arrive faster or the CSS that hides it to stop blocking. A background-image LCP needs the CSS itself to arrive.

Four causes account for most slow LCP on static sites: an unoptimized hero image, a render-blocking stylesheet, a webfont that blocks text rendering, and lazy loading applied to the LCP image itself.

That last one is worth stating plainly: adding `loading="lazy"` to the image above the fold makes LCP worse. The browser defers the fetch until layout is computed, which is exactly when you needed it to start.

## Measure INP as a distribution, not an average

Interaction to Next Paint measures the delay between an input and the next frame that reflects it. On a static content site with no interactive components, INP is usually excellent because there is nothing to run.

When INP is poor, the cause is almost always a script that runs on the main thread: a third-party embed, a client-side search index, or a hydration boundary that mounts a large component.

```js
// Measure the worst interactions on a real page
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, Math.round(entry.duration), entry.target?.tagName);
  }
}).observe({ type: "event", buffered: true, durationThreshold: 40 });
```

Paste that into the console on a page you suspect. It prints the interactions that exceeded 40 ms, with the element that received them. A single handler that blocks for 200 ms is worse than ten that take 20 ms each, and only the distribution shows which is which.

The fixes are unglamorous: remove the script, defer it until interaction, or move the work off the main thread. Rewriting a component to be faster rarely helps when the real problem is that it should not be there.

## Measure CLS with the shift sources attributed

CLS is a sum of layout shift scores over the page's life. The score is highest when a large element moves a long distance, which is why an image without dimensions causes more damage than a small badge appearing.

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.hadRecentInput) {
      console.log(entry.value.toFixed(4), entry.sources?.map((s) => s.node?.nodeName));
    }
  }
}).observe({ type: "layout-shift", buffered: true });
```

The sources are what you need. A shift attributed to an `IMG` means missing dimensions. A shift attributed to a `DIV` inside the article usually means an ad slot or an embed injected after layout. A shift attributed to a font swap means the fallback and the webfont have different metrics.

The three fixes: set explicit `width` and `height` on every image, reserve space for anything injected asynchronously, and choose a fallback font whose metrics are close to the webfont — or use `size-adjust` to match them.

## Separate the three metrics by template

A single site-level number hides which template is failing. Measure the article, the archive, and the homepage separately, because they have different LCP elements and different script profiles.

An archive page often fails LCP because of the first card's image, while an article fails because of a hero or a heading. The fixes are unrelated, and averaging them produces a number that points at neither.

Keep a small table per template with the three metrics and the date. It becomes the record that shows whether a change helped, which a single site score cannot.

## Do not optimize a metric that already passes

Field data is a stopping signal as much as a starting one. If all three metrics are in the good range on both device classes, the remaining work has no measurable audience, and the risk of a change outweighs the benefit.

That is worth stating because the opposite behaviour is common: a site with green metrics spends a month chasing a lab score, ships complexity, and ends with the same field numbers plus a new dependency to maintain.

The question to ask before any optimization is which readers are currently having a bad experience. If the answer is none, the work is not performance work.

## Build a fix order from the data

Metrics do not have equal weight on a content site. A page with good LCP and CLS but poor INP is rare; a page with poor LCP and everything else fine is common.

| Symptom | Likely cause | Fix that moves the metric |
| --- | --- | --- |
| LCP above 2.5s, image element | Hero image too large | Resize, convert, preload |
| LCP above 2.5s, text element | Font blocking render | Self-host, subset, `font-display` |
| CLS above 0.1, IMG source | Missing dimensions | Add width and height |
| CLS above 0.1, DIV source | Late-injected content | Reserve space |
| INP above 200ms | Third-party script | Remove or defer |

Fix in that order. Each change is independently verifiable, which means you can stop when the metric crosses the threshold instead of continuing to optimize.

<figure class="evidence-figure"><img src="/images/evidence/core-web-vitals-audit/evidence.png" alt="Build and measurement output used during a Core Web Vitals audit"><figcaption>Recorded measurement for this site. Lab runs are reproducible enough to compare before and after a change; the value comes from holding the device and connection settings constant between runs.</figcaption></figure>

## Verification

After a fix, re-measure with the same tool, the same device emulation, and the same connection profile. Compare the specific metric you targeted, not the overall score — a score can move because a different metric changed.

Then confirm on a second page that shares the template. A fix applied to one article that does not reach the layout has not fixed the site.

Finally, wait for field data to update before declaring success. Field data lags by up to 28 days, and a lab improvement that does not appear in the field usually means the lab was measuring something your readers do not experience.

## Limitations and recommendation

Core Web Vitals are a tiebreaker, not a ranking strategy. A fast page with no answer to the query will not rank; a slow page with the best answer often will. Treat these metrics as a way to stop losing readers you already earned.

The recommendation is to measure field data first, fix one metric at a time, and verify on a real device. Optimizing all three simultaneously produces a change you cannot attribute, which means you learn nothing and cannot tell whether to keep it.

Continue with [improving LCP on a static site](/blog/improve-lcp-static-site/) and [fixing CLS in blog layouts](/blog/fix-cls-blog-layout/).
