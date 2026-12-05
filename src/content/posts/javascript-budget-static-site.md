---
title: "Set a JavaScript Budget for Static Sites"
description: "Define a per-page script budget, measure it in the build, and keep interactivity from spreading across a content site."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Web Performance"
articleType: "tutorial"
tags: ["Web Performance", "PageSpeedLab.io"]
draft: false
seoTitle: "Set a JavaScript Budget for Static Sites"
seoDescription: "Define a per-page script budget, measure it in the build, and keep interactivity from spreading across a content site."
---

A JavaScript budget is a number you agree not to exceed, enforced by a check that fails the build. Without the check it is a preference; with it, it is the only mechanism that reliably prevents a content site from slowly becoming an application.

This tutorial defines a budget in bytes per page, measures it from the build output, and wires the measurement into CI.

## Prerequisites

- A build that emits script bundles under a known directory
- Node 20 or newer
- Optional: a CI pipeline

## Choose the unit before the number

Three units are commonly used and they measure different things.

**Transferred bytes** is what the network carries. It is the easiest to measure and it is affected by compression, which makes it a moving target when you change a bundler setting.

**Parsed bytes** is the uncompressed size of the script. This is the number that correlates with parse time, which is what blocks the main thread.

**Execution time** is what actually costs the reader, and it varies by device, which makes it unsuitable as a build check.

For a build gate, use parsed bytes. It is stable, measurable from the file system, and it tracks the cost that matters.

## Set a budget that reflects the page type

A single site-wide number is too coarse. An article page and an interactive tool have different legitimate costs.

| Page type | Budget (parsed) | Rationale |
| --- | --- | --- |
| Article | 0 KB | No interactivity required to read |
| Archive or index | 0 KB | Static list, no client state |
| Search page | 30 KB | Index fetch plus filter logic |
| Interactive tool | 120 KB | Depends on the feature |

The zero for article pages is not aspirational; it is the correct target. If an article page ships script, something was added to the layout that does not belong there.

## Measure per page, not per bundle

A site-wide total hides the page that carries everything. Read each built HTML file and sum the scripts it references.

```js
// scripts/js-budget.mjs
import { readdir, readFile, stat } from "node:fs/promises";
import path from "node:path";

const budgets = { "/blog/": 0, "/tag/": 0, "/category/": 0 };
const defaultBudget = 120 * 1024;

async function walk(dir) {
  const out = [];
  for (const entry of await readdir(dir, { withFileTypes: true })) {
    const full = path.join(dir, entry.name);
    if (entry.isDirectory()) out.push(...(await walk(full)));
    else if (entry.name === "index.html") out.push(full);
  }
  return out;
}

let failed = false;
for (const file of await walk("dist")) {
  const html = await readFile(file, "utf8");
  const srcs = [...html.matchAll(/<script[^>]*src="(\/[^"]+)"/g)].map((m) => m[1]);
  let total = 0;
  for (const src of srcs) {
    try { total += (await stat(path.join("dist", src))).size; } catch {}
  }
  const route = "/" + path.relative("dist", file).replace(/index\.html$/, "");
  const budget = Object.entries(budgets).find(([prefix]) => route.startsWith(prefix))?.[1] ?? defaultBudget;
  if (total > budget) {
    failed = true;
    console.log(`${route}: ${(total / 1024).toFixed(0)} KB exceeds ${(budget / 1024).toFixed(0)} KB`);
  }
}
if (failed) process.exit(1);
```

The output names the route and the overage, which is what a CI log needs.

## Find where the script came from

A budget failure is only actionable if you can find the component that added the script. Two checks narrow it quickly.

```bash
# Which layout or component imports a client script
grep -rn "client:" src/ --include="*.astro" | head -20
# Which page uses that component
grep -rln "SearchBox\|ThemeToggle" src/pages src/layouts
```

In Astro, `client:load`, `client:idle`, and `client:visible` are the directives that ship a component's JavaScript. `client:visible` is the least costly because it defers until the element enters the viewport, and it is usually the right choice for anything below the fold.

An article page with a script almost always means a component in the shared layout carries a client directive. Moving it to the pages that need it removes the cost from every article at once.

## Make the budget visible in review

A failing build is a gate; a reported number is a habit. Print the largest page's script total on every successful build so the number is visible before it becomes a failure.

```bash
node scripts/js-budget.mjs && echo "js budget ok"
```

A budget that sits at 40 percent of its limit for months is fine. A budget that jumps from 10 to 90 percent in one pull request is the signal to look, and it is visible only if the number is reported.

## Understand the gap between download and parse cost

A 40 KB gzipped bundle is roughly 130 KB of parsed JavaScript, and the parse cost scales with the parsed size. That ratio is why a budget expressed in transfer bytes can look healthy while the main thread is busy for half a second.

Three things inflate the ratio: source maps shipped to production, comments preserved by a misconfigured minifier, and large data structures serialised into the bundle rather than fetched.

```bash
# Compare the served size with the on-disk size
curl -sI https://example.com/_astro/app.abc123.js | grep -i content-length
du -b dist/_astro/app.abc123.js
```

A ratio above about 3.5 to 1 suggests the bundle is not minified as expected. Check the build configuration before adding more budget.

## Report the budget even when it passes

A gate that only speaks when it fails teaches nothing about direction. Print the current total on every successful run so the trend is visible in the CI log.

```bash
node scripts/js-budget.mjs && echo "largest page: $(node scripts/js-budget.mjs --max)"
```

A number that moves from 12 KB to 28 KB over three pull requests is a trend worth interrupting, and it is invisible if the only signal is a pass.

## Account for third-party scripts

A script loaded from another origin is not in your bundle, so a file-system check misses it. Count those separately from the built HTML.

```bash
grep -rhoE '<script[^>]*src="https://[^"]+"' dist --include="*.html" | sort -u
```

Each external script is outside your build gate and inside your performance risk. The budget rule that works: no external script on an article page, and a named owner for any that exist elsewhere.

<figure class="evidence-figure"><img src="/images/evidence/javascript-budget-static-site/evidence.png" alt="Build output showing emitted script bundles and generated pages"><figcaption>Recorded build for this site. Bundle sizes are known at build time, which is what makes a per-page script budget enforceable before deployment rather than measured afterward.</figcaption></figure>

## Verification

Run the budget script and confirm it passes. Then add a client directive to a layout component temporarily and confirm the script fails on article pages, naming the route and the overage.

Remove the directive and confirm it passes again. A budget that has never failed has not been tested.

## Limitations and recommendation

A byte budget does not capture execution cost. A small script that runs a synchronous loop over a large array can be worse than a larger script that does nothing until interaction. Bytes are a proxy, and a good one, but not the whole measure.

The recommendation is to set article pages to zero, allow a small budget on pages with a stated reason, and treat any increase in the article budget as a defect rather than a trade-off. Content sites earn their traffic from reading, and reading requires no JavaScript.

Continue with [reducing third-party scripts](/blog/reduce-third-party-scripts/) and [INP basics for content sites](/blog/inp-basics-content-sites/).
