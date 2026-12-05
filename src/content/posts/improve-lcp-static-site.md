---
title: "Improve LCP on a Static Content Site"
description: "Identify the LCP element, fix the four causes that matter on static pages, and verify the improvement under throttling."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Core Web Vitals"
articleType: "troubleshooting"
tags: ["Core Web Vitals", "PageSpeedLab.io"]
draft: false
seoTitle: "Improve LCP on a Static Content Site"
seoDescription: "Identify the LCP element, fix the four causes that matter on static pages, and verify the improvement under throttling."
---

## The symptom

Field LCP is 3.4 seconds on mobile and 1.7 on desktop. The page has one stylesheet and no scripts. Nothing obviously heavy is on it.

A static page with good markup can still miss LCP, and the cause is one of four things. Identifying the LCP element narrows it to one.

## Name the element before changing anything

LCP is not the page load; it is the largest content element finishing its render. On an article that is usually an image or a heading, and the fix differs completely between them.

```js
new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const last = entries[entries.length - 1];
  console.log({
    time: Math.round(last.startTime),
    size: last.size,
    tag: last.element?.tagName,
    url: last.url,
    text: last.element?.textContent?.slice(0, 60)
  });
}).observe({ type: "largest-contentful-paint", buffered: true });
```

Run it on a throttled mobile profile. The `url` is populated for images; `text` for headings. That single output determines which of the four causes applies.

## Cause 1: the image is too large

The most common cause. An image sized for desktop served to a phone, or a source at full resolution displayed at 800 pixels.

```bash
grep -o '/_astro/[^"]*\.\(webp\|png\|jpg\)' dist/blog/example/index.html | head -1 \
  | while read -r p; do du -b "dist$p"; sips -g pixelWidth "dist$p"; done
```

A 300 KB file displayed in a 728-pixel column is the problem. The fix is a smaller source and a `srcset` that lets the browser choose, not a compression setting.

## Cause 2: the image is lazy or unprioritized

Two attribute mistakes delay the LCP image without changing its size.

`loading="lazy"` on the first image defers the fetch until layout, which is exactly when it needed to start. And a missing `fetchpriority="high"` means the image competes equally with every other resource in flight.

```bash
grep -o '<img[^>]*>' dist/blog/example/index.html | head -1
```

The first image must not have `loading="lazy"` and should have `fetchpriority="high"`. Both are one-line changes with measurable effect.

## Cause 3: a stylesheet blocks the first paint

If the LCP element is text, it cannot render until the CSS that styles it arrives. A single large stylesheet on a slow connection delays every text element at once.

```bash
curl -sI https://example.com/styles/site.css | grep -iE "content-length|content-encoding"
```

A stylesheet above 60 KB uncompressed is carrying more than a content page needs. The fix is to split critical CSS from the rest, or to remove rules the page never uses.

```html
<link rel="preload" href="/styles/site.css" as="style" onload="this.rel='stylesheet'" />
<noscript><link rel="stylesheet" href="/styles/site.css" /></noscript>
```

The preload pattern loads CSS without blocking render, at the cost of a flash of unstyled content. Use it only when the stylesheet is genuinely large; for a small one, the blocking load is faster overall.

## Cause 4: the font hides the text

A webfont with `font-display: block`, or with no `font-display` at all, keeps text invisible for up to three seconds. When the LCP element is a heading, that is the entire metric.

```bash
grep -o 'font-display:[^;]*' dist/_astro/*.css | sort -u
```

Anything other than `swap`, `optional`, or `fallback` is a problem on a content site. `block` should not appear.

## Rule out the hosting causes before the page causes

A slow TTFB makes every page metric worse and cannot be fixed in the template. Check it first.

```bash
curl -s -o /dev/null -w "ttfb=%{time_starttransfer}s\n" https://example.com/blog/example/
```

Above 300 milliseconds on a static site means the edge is not caching or the origin is distant. A `cf-cache-status: MISS` on a page that has been live for days points at a cache key that includes a changing value, which is a configuration problem rather than a content one.

Fixing that can move LCP by more than any image optimization, and it costs nothing to check.

## Check whether a redirect is costing the first byte

A redirect adds a full round trip before the document is even requested. On a static site the usual cause is a trailing-slash mismatch: links without the slash, pages served with it.

```bash
curl -sI https://example.com/blog/example | grep -icE "^HTTP"
```

More than one `HTTP` line means a redirect. Fixing the internal link form removes it for readers who arrive from your own pages, which is most of them on a second visit.

## Verify under throttling, not on a fast connection

A fix that only helps on a fast connection has not been tested. Use a mobile profile with CPU throttling at 4x and network at Slow 4G.

```bash
npx lighthouse https://example.com/blog/example/ \
  --form-factor=mobile --throttling-method=simulate \
  --only-audits=largest-contentful-paint --output=json --output-path=/tmp/lcp.json
python3 -c "
import json
d=json.load(open('/tmp/lcp.json'))['audits']['largest-contentful-paint']
print(round(d['numericValue']), 'ms')
"
```

Compare before and after with identical settings. A change that moves LCP by more than 300 ms in this test is worth deploying; anything smaller is within run-to-run variance.

## Check the mobile-specific causes

The desktop and mobile gap in the symptom is a clue. When desktop passes and mobile fails, three causes dominate: a `srcset` that serves the desktop image to phones because `sizes` is wrong, a font that is slow on a mobile connection, and CPU-bound work that delays rendering on a slower device.

```bash
grep -o 'sizes="[^"]*"' dist/blog/example/index.html | head -2
```

A `sizes` value of `100vw` on an image inside a 728-pixel column makes the browser choose a variant sized for the viewport, which on a 390-pixel phone is smaller than needed — that is the opposite problem, and it shows as a soft image rather than a slow one.

<figure class="evidence-figure"><img src="/images/evidence/improve-lcp-static-site/evidence.png" alt="LCP measurement output identifying the largest content element"><figcaption>Recorded measurement for this site. Naming the LCP element is the step that determines the fix; the same metric has four different causes and only one applies to a given page.</figcaption></figure>

## Verification

After the fix, confirm four things. The LCP element in a fresh measurement is the same element you targeted. Its start time improved by a material amount under identical throttling. The bytes transferred for that page did not increase. And the change is visible in the built HTML — an attribute, a smaller file, a removed rule.

Then wait for field data before declaring success. Lab improvement without field movement means the lab was measuring a condition your readers do not have.

## Limitations and recommendation

LCP optimization has a floor set by the network. On a slow connection, the time to fetch any image is a real cost, and the only remaining lever is making the image smaller or removing it.

The recommendation is to identify the element first, fix the applicable cause, and verify under throttling. Most static sites need one of the four fixes, not all of them, and applying all four adds complexity for no additional gain.

Continue with [fixing CLS in blog layouts](/blog/fix-cls-blog-layout/) and [lazy loading without hurting LCP](/blog/lazy-loading-images-guide/).
