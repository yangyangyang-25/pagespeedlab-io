---
title: "Fix CLS Problems in Blog Layouts"
description: "Attribute layout shifts to their sources, then fix images, fonts, and late-injected elements without redesigning the page."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Core Web Vitals"
articleType: "troubleshooting"
tags: ["Core Web Vitals", "PageSpeedLab.io"]
draft: false
seoTitle: "Fix CLS Problems in Blog Layouts"
seoDescription: "Attribute layout shifts to their sources, then fix images, fonts, and late-injected elements without redesigning the page."
---

## The symptom

The page looks stable when you open it. The field CLS is 0.18, which is in the "needs improvement" band, and the lab run reports a shift that you cannot reproduce by watching the page.

CLS is a sum of shift scores over the page's lifetime, including shifts that happen before you look. That is why it is measured rather than observed.

## Get the sources, not the score

The score tells you how bad; the sources tell you what to fix.

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.hadRecentInput) continue;
    console.log({
      value: entry.value.toFixed(4),
      sources: entry.sources?.map((s) => ({
        node: s.node?.nodeName,
        class: s.node?.className?.toString().slice(0, 40),
        previous: s.previousRect,
        current: s.currentRect
      }))
    });
  }
}).observe({ type: "layout-shift", buffered: true });
```

Run it on a throttled connection with a cleared cache. A fast load hides the shifts because everything arrives before layout settles.

The `sources` array is the useful part. A shift attributed to `IMG` means a missing or wrong dimension. A shift attributed to a `DIV` inside the article body means something was injected after layout. A shift attributed to a text node often means a font swap.

## Fix image shifts first

Images without dimensions are the most common cause on content sites, and the easiest to fix.

```astro
<img src={evidenceUrl} alt="Build output" width={1456} height={990} />
```

The attributes must match the file's aspect ratio, not its display size. The browser computes the reserved box from the ratio and the CSS width, so a correct ratio with a CSS `max-width: 100%` reserves exactly the right space at every viewport.

Two mistakes produce a shift even with dimensions present. Setting only one of width or height, which leaves the ratio unknown. And overriding the height in CSS without `height: auto`, which distorts the ratio and reserves the wrong box.

```css
.article img {
  max-width: 100%;
  height: auto;
}
```

## Handle the font swap shift

If a webfont replaces a fallback with different metrics, the text reflows. The shift is proportional to the difference in x-height and character width.

Three fixes, in order of effectiveness.

Use `font-display: optional` for anything above the fold. The font is used only if it arrives within a very short window; otherwise the fallback stays for the whole page view. No swap, no shift.

Adjust the fallback's metrics so the reflow is minimal:

```css
@font-face {
  font-family: "Inter Fallback";
  src: local("Arial");
  size-adjust: 107%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}
```

Remove the webfont from body text. A system stack has no swap because there is nothing to swap.

## Reserve space for anything injected late

An element that appears after layout pushes everything below it. Common sources: a consent banner that inserts at the top of the body, an ad slot, an embedded video that sizes itself after metadata loads, and an image that fails to reserve space because it is inside a container with no height.

```css
.ad-slot { min-height: 250px; }
.embed-placeholder { aspect-ratio: 16 / 9; }
```

`aspect-ratio` is the cleanest fix for embeds: the container reserves the correct box before the content arrives.

## Check what happens when the image fails

A broken image is a layout shift waiting to happen: the browser reserves space from the dimensions, then collapses the box when the load fails, moving everything below it.

Two mitigations. Keep the `width` and `height` attributes even on images that might fail, so the reserved box stays. And style a visible placeholder background on the container, so a failed load looks like an empty frame rather than a collapse.

```css
.article figure {
  background: #f3f4f6;
  border-radius: 4px;
  overflow: hidden;
}
```

That is cosmetic on a fast connection and a real CLS fix on a slow one.

## Check the archive and homepage separately

CLS differs by template. An article page with one image is easy; an archive with twelve cards, each with a differently sized image, is where the score accumulates.

```bash
# Count images without dimensions per template
for f in dist/index.html dist/blog/index.html dist/blog/example/index.html; do
  total=$(grep -o '<img' "$f" | wc -l)
  sized=$(grep -o '<img[^>]*width="[0-9]*"[^>]*height="[0-9]*"' "$f" | wc -l)
  echo "$f: $sized of $total images have both dimensions"
done
```

Anything less than all is a shift waiting to happen on a slow connection.

## Check third-party embeds for self-sizing content

An embed that sets its own height after loading is the hardest shift to fix, because the height is unknown until the remote document responds. The pattern that works is a fixed aspect ratio container plus a script that adjusts it, rather than a container that grows.

```css
.embed {
  position: relative;
  aspect-ratio: 16 / 9;
  overflow: hidden;
}
.embed iframe {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}
```

The reserved box is correct from the first paint, and a small mismatch when the embed reports its real size is a minor visual adjustment rather than a page-wide reflow.

## Verify with a throttled reload

A CLS fix verified on a fast connection is not verified. Throttle to Slow 4G, clear the cache, and reload while watching the observer output. The shifts that matter happen in the first two seconds.

<figure class="evidence-figure"><img src="/images/evidence/fix-cls-blog-layout/evidence.png" alt="Measurement output attributing layout shifts to specific elements"><figcaption>Recorded measurement for this site. Shift sources name the element responsible, which is what turns a CLS score into a specific fix rather than a layout redesign.</figcaption></figure>

## Re-measure after a deploy, not after a local build

CLS depends on network timing, which a local build does not reproduce. A fix verified against a dev server proves the markup is right; only a deployed page on a throttled connection proves the shift is gone.

Deploy to a preview URL, throttle, clear the cache, and reload. The preview environment has the same headers and the same asset pipeline as production, which is what makes the measurement transferable.

## Verification

Confirm the observer reports no shifts above 0.01 on a throttled load of each template. Then check the lab CLS and confirm it is below 0.1.

Finally, confirm the fix does not break the layout at other viewports. Reserving space with a fixed height often looks correct at one width and wrong at another; `aspect-ratio` avoids that.

## Limitations and recommendation

CLS rewards a stable page, which sometimes conflicts with a good one. A hero image that loads late but looks better than the reserved box is a design decision, not a bug. If the reserved box is the right size, the shift disappears without changing the design.

The recommendation is to fix images first, fonts second, and injected elements third. Those three account for nearly all CLS on content sites, and each is verifiable with the same observer.

Continue with [improving LCP on a static site](/blog/improve-lcp-static-site/) and [font loading performance](/blog/font-loading-performance/).
