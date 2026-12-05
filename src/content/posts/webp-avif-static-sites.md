---
title: "WebP and AVIF Basics for Static Sites"
description: "Choose between WebP and AVIF by content type, generate both where it pays, and verify the browser picks the right one."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Image Optimization"
articleType: "tutorial"
tags: ["Image Optimization", "PageSpeedLab.io"]
draft: false
seoTitle: "WebP and AVIF Basics for Static Sites"
seoDescription: "Choose between WebP and AVIF by content type, generate both where it pays, and verify the browser picks the right one."
---

AVIF is smaller than WebP for most photographs. WebP is faster to encode and better understood. Neither fact settles which format a content site should serve, because the answer depends on the content type and on whether the extra encoding time earns its keep.

This tutorial compares the two on the content a blog actually publishes, then sets up a fallback chain that does not cost twice the bytes.

## Prerequisites

- A build with image processing (Astro's `astro:assets` or a standalone tool)
- A representative sample: one photograph, one screenshot, one diagram
- `cwebp` and `avifenc` if you want to compare outside the build

## Compare on your own content

Generic benchmarks use photographs, which is the case where AVIF wins largest. A blog publishes screenshots and diagrams, which behave differently.

```bash
# Same source, two encoders, quality 60
cwebp -q 60 sample.png -o sample.webp
avifenc --min 20 --max 30 sample.png sample.avif
ls -l sample.webp sample.avif
```

Run that on three files: a photograph, a terminal screenshot, and a chart with text. The pattern that usually emerges is that AVIF wins on the photograph by a wide margin, roughly ties on the chart, and can lose on the screenshot because lossy AVIF blurs glyph edges.

## Choose by content type

| Content | Best choice | Reason |
| --- | --- | --- |
| Photograph, gradient | AVIF | Largest saving on continuous tone |
| Screenshot with text | PNG or lossless WebP | Edges stay sharp |
| Chart with labels | SVG, then AVIF | Vector scales without cost |
| Simple icon | SVG | Smallest and resolution-free |

The screenshot row is the one that surprises people. A 120 KB PNG of terminal output can become a 40 KB lossy AVIF that is visibly mushy at 100 percent zoom, which is a bad trade for a page whose value is the detail in the image.

## Serve a fallback without doubling the bytes

Serving both formats is fine as long as the browser downloads one. That is what `<picture>` does.

```astro
<picture>
  <source srcset={heroAvif} type="image/avif" />
  <source srcset={heroWebp} type="image/webp" />
  <img src={heroJpg} width={1200} height={675} alt="Hero image" />
</picture>
```

The browser picks the first `source` it supports, so only one file is fetched. The `<img>` fallback exists for browsers that support neither, and it is also the element that carries `width`, `height`, and `alt`.

The mistake to avoid is putting `loading` or `fetchpriority` on the `<source>` elements. Those attributes belong on the `<img>`, which is the element that participates in layout.

## Check support before relying on the newest format

AVIF support is broad in current browsers and absent in older ones, which is exactly why the `<picture>` fallback exists. The failure to avoid is serving AVIF through a plain `<img src>` with no alternative: older browsers show nothing.

```bash
# Confirm every AVIF reference has a fallback sibling
grep -c 'type="image/avif"' dist/blog/example/index.html
grep -c 'type="image/webp"' dist/blog/example/index.html
```

Equal counts mean each AVIF source is paired with a WebP source. A higher AVIF count means some images are offered only in the newer format.

The same logic applies to `<source>` order: the browser uses the first type it supports, so AVIF must come before WebP, and WebP before the `<img>` fallback.

## Do not generate AVIF for everything

AVIF encoding is slow — often ten times slower than WebP. On a build with a hundred images and four widths, that is four hundred AVIF encodes, which can turn a one-minute build into ten.

Two rules keep it manageable. Generate AVIF only for the largest variant, where the byte saving matters most. And cache the output between builds, keyed on the source hash.

```yaml
      - uses: actions/cache@v4
        with:
          path: node_modules/.astro
          key: images-${{ hashFiles('src/assets/**') }}
```

For a small site, WebP alone is often the right answer: the additional saving from AVIF is real but small relative to the build cost.

## Check what the browser actually requested

The format negotiation is invisible in the HTML. Confirm in the network panel that a modern browser fetched the AVIF and an older one fetched the WebP.

```bash
# Confirm the sources exist in the built output
grep -o 'srcset="[^"]*\.avif[^"]*"' dist/blog/example/index.html | head -2
grep -o 'srcset="[^"]*\.webp[^"]*"' dist/blog/example/index.html | head -2
```

If the AVIF file is missing from the build, the integration is not generating it and the `<source>` element points at a 404 — which is worse than not offering the format, because the browser will not fall through to the next source on a 404.

## Verify visual quality at the size it is displayed

A format comparison at full resolution is misleading. What matters is how the image looks at the size it renders.

```bash
# Compare at display size
sips -Z 728 sample.avif --out /tmp/avif-728.png
sips -Z 728 sample.webp --out /tmp/webp-728.png
```

Open both at 100 percent and look at the area with the most detail: small text, thin lines, sharp corners. If the AVIF shows ringing there, the quality setting is too aggressive for that content type.

<figure class="evidence-figure"><img src="/images/evidence/webp-avif-static-sites/evidence.png" alt="Build output showing generated image formats and their sizes"><figcaption>Recorded build for this site. Comparing the emitted files is more reliable than comparing encoder benchmarks, because the result depends on the actual content the site publishes.</figcaption></figure>

## Keep the original source for re-encoding

Codec settings and quality thresholds change. Keeping the source PNG or high-quality JPEG in `src/assets` lets a future build re-encode without compounding artifacts from a previous lossy pass.

Re-encoding a lossy file produces a worse result at the same size, which is why the source is the asset and the output is a build product.

## Verification

Confirm four things after setting up format negotiation. Both formats exist in the build for the images that need them. The HTML contains a `<picture>` with ordered sources and an `<img>` fallback carrying dimensions and alt text. A modern browser fetches one file, not two. And the rendered image is visually acceptable at display size.

Then check the build time before and after enabling AVIF. If it doubled, restrict AVIF to the largest variant or drop it.

## Limitations and recommendation

Format choice is a smaller lever than resizing. A correctly sized WebP at 80 KB beats an oversized AVIF at 200 KB, and the resizing is easier.

The recommendation is to use WebP as the default for photographs and AVIF only where the saving is measured and the build time is acceptable, keep PNG or SVG for screenshots and diagrams, and verify the negotiation in the browser rather than trusting the markup.

Continue with [the image compression workflow](/blog/image-compression-workflow/) and [responsive images for static blogs](/blog/responsive-images-static-blog/).
