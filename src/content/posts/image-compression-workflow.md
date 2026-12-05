---
title: "Image Compression Workflow for SEO Content"
description: "A measurable image pipeline: source dimensions, format choice, responsive variants, byte budgets, and verification after the build."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Image Optimization"
articleType: "pillar"
tags: ["Image Optimization", "PageSpeedLab.io"]
draft: false
seoTitle: "Image Compression Workflow for SEO Content"
seoDescription: "A measurable image pipeline: source dimensions, format choice, responsive variants, byte budgets, and verification after the build."
---

Image work on a content site is unusual because the result is measurable to the byte and the fix is usually mechanical. There is no ambiguity about whether a 400 KB screenshot on a 600-pixel-wide column is too large.

This guide sets up a pipeline with four stages — source preparation, format selection, responsive output, and budget enforcement — and treats each stage as something you can verify rather than something you hope worked.

## Stage 1: Fix the source dimensions first

Compression cannot recover what resizing would have avoided. A 2880-pixel screenshot displayed at 720 pixels is carrying four times the pixels it needs, and no encoder setting compensates for that.

Decide the maximum display width for the layout, then set the source to roughly twice that for high-density screens. For an 800-pixel content column, a 1600-pixel source is sufficient.

```bash
# Check what you actually have
sips -g pixelWidth -g pixelHeight src/assets/images/example.png
# Resize to a sane maximum before adding it to the repository
sips --resampleWidth 1600 src/assets/images/example.png --out src/assets/images/example-1600.png
```

Doing this before compression matters because encoders allocate bits to detail. Downscaling a large image after encoding keeps artifacts that were introduced at the larger size.

## Stage 2: Choose the format by content, not by reputation

WebP and AVIF are better than JPEG for photographs. They are not automatically better for screenshots with sharp text, where lossy encoding produces visible ringing around glyph edges.

| Content type | First choice | Fallback | Notes |
| --- | --- | --- | --- |
| Photograph | AVIF, then WebP | JPEG | AVIF saves 20-50% over JPEG |
| UI or terminal screenshot | PNG, then lossless WebP | — | Text edges survive |
| Illustration with flat colour | SVG | WebP | Vector scales without cost |
| Diagram with text | SVG if possible | PNG | Keeps labels crisp |

The rule that resolves most arguments: measure both and keep the smaller one that looks correct at 100 percent zoom. A slightly larger PNG that renders text cleanly is the better outcome.

## Stage 3: Emit responsive variants, and make the browser choose correctly

A single large image served to every viewport wastes bytes on phones and looks soft on large screens if sized too small. The fix is `srcset` plus an accurate `sizes` attribute.

```astro
---
import { Image } from "astro:assets";
import hero from "../../assets/images/hero.png";
---
<Image
  src={hero}
  alt="Build output showing generated asset paths"
  width={1200}
  height={675}
  widths={[480, 800, 1200]}
  sizes="(max-width: 800px) 100vw, 800px"
  format="webp"
/>
```

The `sizes` value must describe the real layout. If the image is constrained to 800 pixels but `sizes` claims `100vw`, the browser picks a variant sized for the viewport, which on a 1440-pixel screen is nearly twice what is needed.

Verify by inspecting the rendered HTML: the `srcset` should contain multiple candidates, and the `sizes` should contain the actual breakpoint.

```bash
grep -o 'srcset="[^"]*"' dist/blog/example/index.html | head -2
```

## Stage 4: Enforce a byte budget in the build

A budget converts compression from a preference into a gate. Without one, images drift upward as articles are added.

```js
// scripts/image-budget.mjs
import { readdir, stat } from "node:fs/promises";
import path from "node:path";

const dir = "dist/_astro";
const files = (await readdir(dir)).filter((f) => /\.(webp|avif|png|jpg|jpeg)$/.test(f));
let total = 0;
const sizes = [];
for (const file of files) {
  const size = (await stat(path.join(dir, file))).size;
  total += size;
  sizes.push([size, file]);
}
sizes.sort((a, b) => b[0] - a[0]);
console.log(`total ${(total / 1024 / 1024).toFixed(2)} MB across ${files.length} files`);
for (const [size, file] of sizes.slice(0, 5)) console.log(`  ${(size / 1024).toFixed(0)} KB ${file}`);
if (total > 12 * 1024 * 1024) process.exit(1);
```

The threshold is site-specific. The mechanism is not: a budget that fails the build is the only kind that survives.

## Decide the quality setting by content, not by a global default

A single quality value applied to every image produces two failures at once: photographs look over-compressed and screenshots still look soft, because the setting that suits one harms the other.

Set quality per content class. Photographs tolerate 50 to 60 in AVIF and 70 to 80 in WebP before artifacts are visible at display size. Screenshots with text need lossless or near-lossless, which means PNG or WebP at quality 90 and above.

```bash
# Compare two settings on the same source
cwebp -q 75 sample.png -o /tmp/q75.webp
cwebp -q 90 sample.png -o /tmp/q90.webp
ls -l /tmp/q75.webp /tmp/q90.webp
```

Open both at display size. If the difference is invisible, take the smaller file; if the text looks soft at 90, the image should be PNG.

## Check what the page actually downloads

A build can emit correct variants and the page can still request the wrong one. Verify the request, not the output directory.

```bash
grep -o 'srcset="[^"]*"' dist/blog/example/index.html | head -2
grep -o 'sizes="[^"]*"' dist/blog/example/index.html | head -2
```

Then load the page at two viewport widths and confirm the network panel shows different files. If the same file is requested at 390 and 1440 pixels, `sizes` is being ignored.

## Handle the LCP image differently

The image above the fold should not be lazy-loaded, and it should be discoverable early. Two attributes do that.

```astro
<img src={heroUrl} width={1200} height={675} fetchpriority="high" alt="Build output showing generated asset paths" />
```

`fetchpriority="high"` tells the browser to prioritize this request over others in flight. It is the single highest-leverage attribute for an image LCP, and it costs nothing.

Do not preload the same image as well. A preload plus a `fetchpriority` hint on the same resource causes a duplicate request in some browsers, which is worse than either alone.

## Crop before you compress

Compression removes redundant data. Cropping removes content the reader does not need, which is a larger saving and a better image.

A terminal screenshot often carries 30 to 40 percent empty background, a browser window chrome that adds nothing, and a status bar. Cropping to the region that proves the claim reduces both bytes and the reader's decoding effort.

```bash
# Crop to a region, then resize, then encode
sips --cropToHeightWidth 700 1100 sample.png --out /tmp/cropped.png
sips --resampleWidth 1100 /tmp/cropped.png --out /tmp/resized.png
```

Do the crop first, at full resolution, then resize. Cropping after resizing throws away the detail you paid for.

## Measure the page, not the file

Per-file sizes are easy to check and easy to mislead. What matters is the total for a page, because that is what a reader downloads.

```bash
grep -o '/_astro/[^"]*\.\(webp\|avif\|png\|jpg\)' dist/blog/example/index.html \
  | sort -u \
  | while read -r p; do du -b "dist$p"; done \
  | awk '{s+=$1} END {printf "%.0f KB\n", s/1024}'
```

Run this for the heaviest three articles. If one page is three times the others, it has a hero image that was never resized, and fixing that one image is worth more than tuning encoder settings everywhere.

<figure class="evidence-figure"><img src="/images/evidence/image-compression-workflow/evidence.png" alt="Build output showing processed image variants and their generated paths"><figcaption>Recorded build for this site. Image processing happens during the build, so variant count and output format are confirmed before deployment rather than assumed from the source files.</figcaption></figure>

## Keep a record of the source to output ratio

For each article image, note the source dimensions, the largest output width, and the byte size. Three numbers per image, and they answer the question that recurs: is this page heavy because the image is large or because it is displayed large.

When the ratio of source to display width exceeds two to one, the source is oversized and resizing before the build is the fix. When it is close to one and the page is still heavy, the format or quality setting is the cause.

## Verification

After a pipeline change, confirm four things. The build emits the number of variants you requested. The page's HTML contains a `srcset` with more than one candidate and a `sizes` value that matches the layout. The total image bytes for the heaviest page are within budget. And at 100 percent zoom, text in screenshots is still readable.

Then load the page on a throttled connection and confirm the browser selects a smaller variant on a narrow viewport. If it always picks the largest, `sizes` is wrong.

## Decide when to keep the original file

Not every image should be re-encoded. A diagram with large flat areas and thin lines often compresses worse after conversion, because the encoder spends bits on the edges and the flat areas were already cheap in PNG.

The test is a visual comparison at 100 percent zoom on the area with the most detail. If the converted file shows ringing around text or banding in a gradient, the original is the better output even at twice the size. A 90 KB PNG that renders cleanly beats a 45 KB WebP that looks damaged.

Keep the original in `src/assets` either way. The source is what a future re-encode starts from, and re-encoding a re-encoded file compounds artifacts.

## Limitations and recommendation

This pipeline optimizes files that already exist in the article. It cannot tell you that a screenshot is 60 percent empty space, that a chart could be a table, or that the image is decorative and should be removed. Those are editorial decisions with larger effects than encoder settings.

The recommendation is to fix source dimensions and format first, add responsive output second, and enforce a budget last. In that order, each stage is verifiable, and the budget catches the drift that follows.

Continue with [responsive images for static blogs](/blog/responsive-images-static-blog/) and [lazy loading without hurting LCP](/blog/lazy-loading-images-guide/).
