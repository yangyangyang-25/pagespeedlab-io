---
title: "Improve Static Site Build Speed as Content Grows"
description: "Find what makes an Astro build slow, cache the expensive steps, and keep build times predictable as articles accumulate."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Static Publishing"
articleType: "tutorial"
tags: ["Static Publishing", "PageSpeedLab.io"]
draft: false
seoTitle: "Improve Static Site Build Speed as Content Grows"
seoDescription: "Find what makes an Astro build slow, cache the expensive steps, and keep build times predictable as articles accumulate."
---

Build time is not a reader-facing metric, which is why it is easy to ignore until it becomes a workflow problem. A build that takes four minutes makes a one-line fix expensive, and expensive fixes get batched into larger, riskier changes.

This tutorial finds the slow step, fixes the usual causes, and sets a build-time budget so the regression is visible.

## Prerequisites

- A repository you can build locally
- Node 20 or newer
- A stopwatch, or the build's own timing output

## Measure before optimizing

Astro prints per-route timings, which is enough to see whether the time is in content processing, image transformation, or page rendering.

```bash
npm run build 2>&1 | tee /tmp/build.log
grep -E "Completed in|built in" /tmp/build.log | tail -10
```

Three patterns are distinguishable from that output. A slow content sync means frontmatter parsing and schema validation. A slow image step means transforms. A slow route section with many pages means per-page data loading.

For a coarser split, time the phases separately:

```bash
time npx astro sync
time npx astro build
```

## The most common cause: image transforms

Every `<Image>` with multiple widths generates one file per width, per image, per build. A site with fifty images and four widths processes two hundred files.

```bash
# Count how many image files the build produced
find dist/_astro -name "*.webp" -o -name "*.avif" | wc -l
```

Two fixes apply. Reduce the variant count where the design does not need it — three widths instead of five is often indistinguishable. And cache transforms between builds.

Astro caches processed images in `node_modules/.astro` by default within a build, not across builds. A CI cache keyed on the source image hashes plus the build configuration makes the second build much faster.

```yaml
      - uses: actions/cache@v4
        with:
          path: node_modules/.astro
          key: astro-images-${{ hashFiles('src/assets/**') }}
```

## Separate the build from the deploy

A build that takes ninety seconds and a deploy that takes three minutes is a six-minute feedback loop, and the deploy half is invisible in local timings. Measure both.

```bash
time npm run build
time npx wrangler pages deploy dist --project-name example
```

Deploy time is dominated by upload and by the platform's own processing. Two things reduce it: fewer files, and smaller files. Consolidating archive routes and reducing image variants both cut the file count, which is why they help twice.

A site that uploads two thousand small files is slower to deploy than one that uploads three hundred, even when the total bytes are identical.

## Content collection overhead

Schema validation is cheap per file and adds up. More importantly, code that reads the whole collection inside a page's `getStaticPaths` runs once per page, which is quadratic.

```ts
// Runs once per generated page — avoid
export async function getStaticPaths() {
  const all = await getCollection("posts");
  return all.map((post) => ({ params: { slug: post.slug } }));
}
```

That specific pattern is unavoidable in Astro's API, but the work inside it is not. Filtering, sorting, and computing related posts for every page is where the time goes.

```ts
// Compute once at module scope, reuse across pages
let cache;
async function getAllPosts() {
  if (!cache) {
    const { getCollection } = await import("astro:content");
    cache = (await getCollection("posts")).filter((p) => !p.data.draft);
  }
  return cache;
}
```

Module-scope caching works because the build process is a single Node process. It is not safe in dev mode where modules reload, so guard it or accept a stale cache during development.

## Decide whether the build should be incremental

Incremental builds trade correctness for speed: they reuse output for pages whose inputs did not change. Astro does not do this by default for page rendering, and for good reason — a change to a shared layout invalidates every page, so the reuse is often illusory.

The cases where it pays are narrow and specific: a large image set where only one image changed, or a content collection where one article was edited and nothing else. For a site under a few hundred pages, the complexity of tracking invalidation correctly usually exceeds the saving.

The simpler win is to avoid rebuilding at all during writing. A dev server with hot reload is faster than any production build, and the only reason to run a full build locally is to verify the output before pushing.

## Reduce the page count that matters

Every archive page, pagination page, and tag page is a rendered page. On a 22-article site with 46 tags, the tag pages outnumber the articles and double the build.

That is the same problem as thin archives, viewed from a different angle: consolidating the taxonomy improves both the content set and the build time.

```bash
find dist -name "index.html" | wc -l
```

If that number is more than three times the article count, archives are dominating the build.

## Set a build-time budget

A budget makes the regression visible before it becomes painful.

```bash
start=$(date +%s)
npm run build > /dev/null 2>&1
end=$(date +%s)
echo "build took $((end - start))s"
[ $((end - start)) -gt 180 ] && echo "over budget" && exit 1
```

Three minutes is a reasonable ceiling for a site under a few hundred pages. Above that, contributors stop running builds locally and start pushing to see whether CI passes.

<figure class="evidence-figure"><img src="/images/evidence/static-site-build-speed/evidence.png" alt="Astro build timing output showing per-route generation and total build duration"><figcaption>Recorded build for this site. Per-route timings identify whether the cost is in content processing, image transforms, or page rendering, which determines which of the fixes above applies.</figcaption></figure>

## Do not run the production build in watch mode

A dev server is for iterating; a production build is for verifying. Running a full build on every file save trains you to ignore its output, which defeats the purpose of having it.

Run the build before pushing, and let CI run it on the pull request. The local build exists to catch the failure before it costs a review cycle, not to run continuously.

## Verification

Record the build time before and after each change, on the same machine with a warm dependency cache. Confirm the change reduced the phase you targeted rather than shifting cost elsewhere.

Then confirm the output is unchanged: same page count, same image variant count, same sitemap entries. A faster build that produces fewer pages is not an optimization.

## Limitations and recommendation

Build time is a developer-experience metric. A four-minute build on a site that changes weekly is not a problem worth solving; the same build on a site that changes hourly is.

The recommendation is to fix image transforms first, cache them in CI second, and only then look at page-level code. Most slow Astro builds are image pipelines, and most attempts to optimize rendering before checking images produce no measurable change.

Continue with [the image compression workflow](/blog/image-compression-workflow/) and [performance-friendly templates](/blog/performance-friendly-templates/).
