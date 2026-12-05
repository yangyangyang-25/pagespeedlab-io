---
title: "Lazy Loading Images Without Hurting LCP"
description: "Apply loading=lazy where it helps, keep it away from the LCP image, and verify which images the browser defers."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Image Optimization"
articleType: "tutorial"
tags: ["Image Optimization", "PageSpeedLab.io"]
draft: false
seoTitle: "Lazy Loading Images Without Hurting LCP"
seoDescription: "Apply loading=lazy where it helps, keep it away from the LCP image, and verify which images the browser defers."
---

Lazy loading is the rare optimization that can make a page slower. Applied to the image above the fold, it delays the largest paint by forcing the browser to wait for layout before starting the fetch. Applied below the fold, it saves bytes and improves the experience.

The distinction is positional, not technical, which is why a blanket rule applied in a template causes damage on some pages and helps on others.

## Prerequisites

- A built site with images in the HTML
- A way to inspect network requests in the browser

## Understand what lazy loading actually defers

`loading="lazy"` tells the browser to defer the request until the image is near the viewport, using an internal margin that is not specified and varies by browser and connection. The fetch starts later, which is the entire benefit and the entire risk.

For an image below the fold, later is free. For the LCP image, later is a direct cost: the browser has already parsed the markup and knows the image exists, but the attribute tells it not to fetch yet.

## Identify the LCP image on each template

The LCP element differs by template. On an article it is often the first evidence figure or the title block. On an index it is often the first card's image. On the homepage it may be a hero.

```js
// Identify the LCP element in the browser console
new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const last = entries[entries.length - 1];
  console.log("LCP element:", last.element?.outerHTML.slice(0, 200));
}).observe({ type: "largest-contentful-paint", buffered: true });
```

Run that on each template. Whatever it prints must not carry `loading="lazy"`, and should usually carry `fetchpriority="high"`.

## Apply lazy loading by position, not by template default

The rule that holds across templates: images in the first viewport load eagerly; everything else loads lazily.

In Astro, that means the image component needs a prop rather than a global default.

```astro
---
const { src, alt, priority = false } = Astro.props;
---
<img
  src={src}
  alt={alt}
  width={1200}
  height={675}
  loading={priority ? "eager" : "lazy"}
  fetchpriority={priority ? "high" : undefined}
  decoding="async"
/>
```

Then the article template passes `priority` for the first figure and nothing for the rest. A blanket `loading="lazy"` in the component is the bug this tutorial exists to prevent.

## Do not lazy load the first image in an article

An article's first image is usually near the top, and on many layouts it is the LCP element. Marking it lazy costs the reader the time between layout and the start of the fetch, which on a slow connection is several hundred milliseconds.

The check is mechanical: in the built HTML, find the first image and confirm its attributes.

```bash
grep -o '<img[^>]*>' dist/blog/example/index.html | head -3
```

The first `<img>` should not contain `loading="lazy"`. If it does, the template is applying a default rather than a decision.

## Verify what the browser actually deferred

Attribute presence is not proof of behaviour. Confirm in the network panel: images below the fold should not appear until you scroll near them.

```bash
# Count images and lazy attributes per page
grep -c '<img' dist/blog/example/index.html
grep -c 'loading="lazy"' dist/blog/example/index.html
```

A page with five images and four lazy attributes is probably correct. A page with five and five is wrong, because one of them is above the fold.

## Native lazy loading versus a JavaScript observer

Before `loading="lazy"` was widely supported, lazy loading required an IntersectionObserver and a placeholder. That approach still has one advantage: it can be tuned, with an explicit root margin and a defined placeholder.

It also has two costs. The observer runs on the main thread, which is the resource you were trying to protect, and it requires the image URL to be in a data attribute, which means the browser's preload scanner cannot discover it early.

Native lazy loading is handled by the browser before layout and works with the preload scanner for images just outside the viewport. For a content site it is the better default, and the custom observer is worth keeping only when you need a specific margin or a specific placeholder treatment.

## Handle the images that should never be lazy

Three categories are exempt regardless of position.

The LCP image, for the reason above. Any image inside a `<noscript>` fallback, which by definition only loads when scripting is off. And images used as CSS backgrounds, which `loading` does not affect at all — those need a different strategy, usually a media query with a smaller file.

For background images, `content-visibility` or a small inline placeholder is more effective than any loading attribute.

## Watch the interaction with srcset

`loading="lazy"` and `srcset` work together, but the browser chooses a candidate at fetch time. If the image is lazy and the viewport changes before the fetch, the browser may choose a different candidate than it would have on load.

That is usually fine. It becomes a problem when the `sizes` attribute is inaccurate, because the browser's choice is based on `sizes` rather than on the actual rendered width. A lazy image with a wrong `sizes` can download a variant that is too small and look soft once it loads.

<figure class="evidence-figure"><img src="/images/evidence/lazy-loading-images-guide/evidence.png" alt="Build output showing image references and loading attributes across generated pages"><figcaption>Recorded build for this site. Checking the built HTML is how a blanket lazy-loading default is caught: the first image on each template either carries the attribute or does not, and the attribute is visible without a browser.</figcaption></figure>

## Verification

Load an article on a throttled connection and confirm the first image appears with the first paint, while later images load as you scroll. Check the network panel for the request order.

Then run the LCP observer again and confirm the element it reports is not lazy. If LCP worsened after adding lazy loading, the first image is the cause.

## Limitations and recommendation

Lazy loading helps pages with many images and does nothing for pages with one. On a short article with a single figure, applying it correctly is still worth doing for consistency, but the measured effect is zero.

The recommendation is to make priority an explicit prop rather than a default, mark the first image on each template, and verify in the built HTML. Templates that decide for the author will eventually decide wrong.

Continue with [responsive images for static blogs](/blog/responsive-images-static-blog/) and [improving LCP on a static site](/blog/improve-lcp-static-site/).
