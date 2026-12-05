---
title: "Catch Performance Regressions Before Publishing"
description: "Detect the changes that quietly add bytes or blocking resources, and fail the build before a slower page reaches readers."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Monitoring"
articleType: "troubleshooting"
tags: ["Monitoring", "PageSpeedLab.io"]
draft: false
seoTitle: "Catch Performance Regressions Before Publishing"
seoDescription: "Detect the changes that quietly add bytes or blocking resources, and fail the build before a slower page reaches readers."
---

## The symptom

The site has been stable for months. One week the field p75 LCP moves from 2.2 seconds to 3.1 seconds, and nobody can say which deploy caused it. Three changes shipped in that window, each small, none obviously related to performance.

This is a regression that a build-time check would have caught, and it is the most common kind: not a dramatic slowdown but an accumulation.

## Identify the four regression shapes

Performance regressions on content sites take a small number of forms. Naming the shape narrows the search.

| Shape | What changed | Signal |
| --- | --- | --- |
| Weight | An image or font got larger | HTML or asset bytes up |
| Blocking | A stylesheet or script moved into the head | Render-blocking count up |
| Discovery | The LCP image lost its priority hint | LCP worse, bytes same |
| Execution | A script now runs on every page | Main-thread time up |

A regression in weight shows up in a byte count. A regression in discovery shows up only in the metric, which is why both kinds of check are needed.

## Measure the build, not the deployment

The cheapest place to catch a regression is the build output, before anything is uploaded.

```bash
npm run build
echo "pages: $(find dist -name 'index.html' | wc -l)"
echo "images: $(find dist/_astro -name '*.webp' | wc -l)"
du -sh dist
du -b dist/blog/example/index.html
```

Record those four numbers on every build and compare with the previous run. A jump in page count usually means archive generation changed; a jump in image count means a variant list changed; a jump in HTML size means something was inlined.

## Compare against the last known-good build

A single measurement is not a regression check. The check is a comparison, and it needs a stored baseline.

```bash
# Store a baseline after a known-good release
node scripts/measure.mjs > work/perf/baseline.json
git add work/perf/baseline.json

# In CI, compare the current build against it
node scripts/measure.mjs > /tmp/current.json
node scripts/compare.mjs work/perf/baseline.json /tmp/current.json
```

```js
// scripts/compare.mjs — fail on a material increase
import { readFile } from "node:fs/promises";
const [base, current] = await Promise.all([
  readFile(process.argv[2], "utf8").then(JSON.parse),
  readFile(process.argv[3], "utf8").then(JSON.parse)
]);
let failed = false;
for (const key of Object.keys(base)) {
  const delta = current[key] - base[key];
  const pct = base[key] ? (delta / base[key]) * 100 : 0;
  if (pct > 10) {
    failed = true;
    console.log(`${key}: ${base[key]} -> ${current[key]} (+${pct.toFixed(0)}%)`);
  }
}
if (failed) process.exit(1);
```

A ten percent threshold is loose enough to ignore noise and tight enough to catch a new font or a larger image.

## Check the blocking count on every template

The most damaging regression is a stylesheet or script added to the shared layout, because it affects every page at once.

```bash
for f in dist/index.html dist/blog/index.html dist/blog/*/index.html; do
  n=$(grep -o '<script[^>]*src=' "$f" | wc -l)
  [ "$n" -gt 0 ] && echo "$n scripts: $f"
done
```

An article page with a script is a regression by definition on a site whose budget is zero. The output names the file, which is the first thing you need.

## Find the commit that introduced it

When the field metric has already moved, the cause is in the deploy window. Bisect the commits rather than reading them all.

```bash
git log --oneline --since="2026-11-01" --until="2026-12-01" -- src/ public/
```

Then check the diff for the shapes above: a changed image path, a new import in the layout, a modified `sizes` attribute.

```bash
git diff <first-commit>^ <last-commit> --stat -- src/ public/
```

A diff that touches `src/layouts/` is the highest-risk change, because it affects every route.

## Add a post-deploy smoke test

Build checks catch what changes in the repository. A deploy can still regress through a header change, a redirect rule, or a cache policy that is applied at the edge.

```bash
#!/usr/bin/env bash
set -e
base=https://example.com
css=$(curl -sI "$base/_astro/app.abc123.css" | grep -i cache-control)
echo "$css" | grep -q immutable || { echo "asset cache policy regressed"; exit 1; }
html=$(curl -sI "$base/blog/example/" | grep -i cache-control)
echo "$html" | grep -q "max-age=0" || { echo "html cache policy regressed"; exit 1; }
first=$(curl -s "$base/blog/example/" | grep -o '<img[^>]*>' | head -1)
echo "$first" | grep -q 'fetchpriority="high"' || { echo "LCP image lost priority"; exit 1; }
echo "smoke ok"
```

Three assertions, one minute to write, and they cover the failures that a build check structurally cannot see. The asset hash in the URL changes per deploy; read it from the built HTML rather than hardcoding it.

## Make the baseline part of the release process

A baseline stored once decays. The correct discipline is to refresh it deliberately after a release that you have verified, and to never refresh it as a way of silencing a failure.

That distinction is the whole value of the check. If a red build can be resolved by regenerating the baseline, the check is a suggestion. If the only way to resolve it is to justify the increase in the pull request, it is a gate.

A workable policy: the baseline is updated in the same pull request that intentionally increases a budget, with a line in the description naming the reason. That keeps the diff honest and leaves a record of when the site got heavier and why.

## Watch for the regressions that do not change bytes

The discovery shape is the one a byte check misses. Adding `loading="lazy"` to the first image, or removing a `fetchpriority` hint, changes nothing about the payload and everything about LCP.

```bash
grep -o '<img[^>]*>' dist/blog/example/index.html | head -1
```

The first image should carry `fetchpriority="high"` and must not carry `loading="lazy"`. That assertion belongs in the same script as the byte checks, because it fails the same way — silently.

<figure class="evidence-figure"><img src="/images/evidence/catch-performance-regressions/evidence.png" alt="Build measurements compared against a stored performance baseline"><figcaption>Recorded comparison for this site. A regression check needs a stored baseline from a known-good release; without one, every measurement is an isolated number with nothing to compare against.</figcaption></figure>

## Treat the check output as the changelog

Every failed comparison is a record of when the site got heavier. Append the failure line to a file in the repository rather than only printing it to a log that expires.

That file becomes the answer to "when did this page grow by 40 percent," which is otherwise reconstructed from memory. It costs one line per failure and it is the only durable artifact a regression check produces.

## Verification

Introduce a deliberate regression — add a stylesheet to the layout, or increase an image width — and confirm the check fails and names the metric. Then revert and confirm it passes.

A regression check that has never failed is indistinguishable from a check that does nothing.

## Limitations and recommendation

Build-time checks catch weight and blocking changes. They cannot catch a CDN configuration change, a third-party script that changed on its own origin, or a server-side header regression. Those need a post-deploy check against production.

The recommendation is two layers: a build comparison against a stored baseline, and a post-deploy smoke test that asserts the headers and the first image's attributes. Between them they cover the four shapes above, which is most of what actually happens.

Continue with [creating a performance changelog](/blog/performance-changelog/) and [the website speed audit checklist](/blog/website-speed-audit-checklist/).
