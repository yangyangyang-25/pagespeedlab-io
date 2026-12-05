---
title: "Responsive Images for Static Blogs"
description: "Generate width variants, write an accurate sizes attribute, and verify that the browser chooses the file you intended."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Image Optimization"
articleType: "tutorial"
tags: ["Image Optimization", "PageSpeedLab.io"]
draft: false
seoTitle: "Responsive Images for Static Blogs"
seoDescription: "Generate width variants, write an accurate sizes attribute, and verify that the browser chooses the file you intended."
---

Responsive images fail in a specific way: the markup looks correct, the variants exist, and the browser still downloads the largest file. The cause is almost always a `sizes` attribute that does not describe the layout, which makes every other part of the setup irrelevant.

This tutorial builds the variants, writes `sizes` from the actual CSS, and verifies the choice in the browser.

## Prerequisites

- Astro 5 with `astro:assets`
- Images in `src/assets`, not `public`
- A layout with a known content width

## Start from the layout width, not from device names

The common mistake is to write `sizes` for device categories — mobile, tablet, desktop — because that is how designers talk. The browser does not know about devices; it knows about viewport width and the CSS box the image occupies.

Measure the box first.

```css
.article-figure img {
  max-width: 100%;
  height: auto;
}
.article {
  max-width: 760px;
  margin: 0 auto;
  padding: 0 1rem;
}
```

An image inside that article is at most 760 pixels wide minus padding, so about 728 pixels on a wide viewport, and the full viewport width minus padding below that.

That single measurement produces the `sizes` value:

```text
(max-width: 780px) calc(100vw - 2rem), 728px
```

## Generate variants at the widths you will use

Three to four variants cover the range without producing files nobody requests.

```astro
---
import { Image } from "astro:assets";
import evidence from "../../assets/images/evidence.png";
---
<Image
  src={evidence}
  alt="Build output showing generated routes"
  width={1456}
  height={990}
  widths={[400, 728, 1092, 1456]}
  sizes="(max-width: 780px) calc(100vw - 2rem), 728px"
  format="webp"
/>
```

The source width of 1456 is twice the largest display width, which covers high-density screens. The variants are 400 for narrow phones, 728 for the article column, and two larger sizes for wide viewports and dense displays.

A source smaller than the largest variant will be upscaled, which looks soft. Check the source dimensions before choosing the list.

## Understand what the browser does with sizes

The browser reads `sizes` before it knows the layout, because it needs to start the fetch early. It computes a candidate width from the viewport and the `sizes` expression, then picks the smallest variant at least that large.

That means an inaccurate `sizes` has two consequences: a file that is too large (wasted bytes) or too small (soft image after load). Both are invisible in the HTML.

The expression must be a valid CSS length or a media-condition pair. `100vw` on an image inside a padded container overestimates by the padding, which is why the example subtracts it.

## Verify the chosen file, not the markup

The only proof is the request the browser makes.

```bash
# Serve the build and check which variant a narrow viewport requests
npx serve dist -l 4321
# Then in devtools, set the viewport to 390px and inspect the image request
```

In the network panel, the requested file name should contain the width the browser chose. At 390 pixels viewport with the `sizes` above, the expected candidate is 400.

If the browser requests the 1456 variant at 390 pixels, `sizes` is being ignored or is wrong. Check that it is present in the built HTML:

```bash
grep -o 'sizes="[^"]*"' dist/blog/example/index.html | head -2
```

## Account for high-density screens

A phone with a 3x display needs three times the CSS pixels to look sharp. That is why the source is twice the largest display width rather than equal to it: the browser can request a variant larger than the layout box on a dense screen.

The `sizes` attribute does not express density. The browser combines it with the device pixel ratio to choose a candidate, which means a 390-pixel viewport on a 3x screen may request the 1092 variant. That is correct behaviour, not a bug, and it is why the variant list should extend beyond the largest CSS width.

## Handle images that are not full width

A grid of two cards, a floated figure, a thumbnail in a list: each has a different `sizes` value, and using the article default for all of them over-downloads.

For a two-column grid with a 1rem gap inside the same container:

```text
(max-width: 780px) calc((100vw - 3rem) / 2), 356px
```

The principle is the same: measure the box, express it as a CSS calculation, and verify.

## Do not add width and height that disagree with the file

`width` and `height` attributes reserve space and prevent layout shift. They must match the aspect ratio of the file, not the display size.

A 1456 by 990 file with `width={728} height={495}` reserves the correct space and looks correct. A file with the wrong ratio will render squashed or letterboxed, and the reserved space will be wrong.

## Check the total, not just one image

An article with one correctly sized image is fine. An article with six is only fine if each one is sized for its own box.

```bash
grep -o '/_astro/[^"]*\.webp' dist/blog/example/index.html | sort -u \
  | while read -r p; do du -b "dist$p"; done \
  | awk '{s+=$1} END {printf "%.0f KB\n", s/1024}'
```

If the total is far above your budget while each file looks reasonable, several images are using the article default when they occupy a smaller box.

<figure class="evidence-figure"><img src="/images/evidence/responsive-images-static-blog/evidence.png" alt="Build output showing generated responsive image variants"><figcaption>Recorded build for this site. The variant list in the build output is what the markup promises; confirming it exists is a prerequisite for trusting that the browser can choose correctly.</figcaption></figure>

## Keep the variant list stable between builds

Changing the width list changes every emitted filename and invalidates caches for readers and for the CDN. Decide the list once, and treat a change as a release rather than a tweak.

## Verification

Confirm four things. The build emits one file per requested width. The HTML contains both `srcset` and `sizes`. A narrow viewport requests a small variant in the network panel. And the rendered image is not soft at full width, which would indicate the largest variant is too small for the source.

Then repeat for a second template — an archive card and an article figure have different boxes and should have different `sizes` values.

## Limitations and recommendation

Responsive images reduce bytes; they do not fix a source that is too large or a crop that is wrong. If the source is 3000 pixels wide for an 800-pixel box, resizing before the build saves more than any variant strategy.

The recommendation is to derive `sizes` from the CSS rather than from device names, use three or four variants, and verify with the network panel. The markup is easy to get almost right, and almost right still downloads the wrong file.

Continue with [lazy loading without hurting LCP](/blog/lazy-loading-images-guide/) and [the image compression workflow](/blog/image-compression-workflow/).
