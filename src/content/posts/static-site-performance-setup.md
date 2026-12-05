---
title: "Static Site Performance Setup for New Blogs"
description: "A starting configuration for a new content site: hosting, caching, fonts, images, and the three budgets to set on day one."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Static Publishing"
articleType: "tutorial"
tags: ["Static Publishing", "PageSpeedLab.io"]
draft: false
seoTitle: "Static Site Performance Setup for New Blogs"
seoDescription: "A starting configuration for a new content site: hosting, caching, fonts, images, and the three budgets to set on day one."
---

Performance decisions made in the first week are cheap and decisions made in the second year are expensive. A site that starts with a system font and three image budgets does not need a font migration later; a site that starts with four weights and unbounded images will.

This tutorial is the configuration to apply before the first article, in the order that matters.

## Prerequisites

- A static site generator that emits HTML files
- A host with edge caching and custom headers
- Nothing else

## Choose hosting by header control

For performance, the differences between static hosts are headers and build minutes, not CDN reach.

You need three capabilities: set `Cache-Control` per path, enable compression, and support a redirect file. A host without header control cannot distinguish hashed assets from HTML, which forces one cache policy on both.

Cloudflare Pages, Netlify, and Vercel all support per-path headers. GitHub Pages does not, which is a real limitation for a site that wants immutable caching on assets.

## Set the two cache policies

Hashed assets can be cached forever because their name changes when their content does. HTML must revalidate because editorial corrections need to appear.

```text
# public/_headers (Cloudflare Pages)
/_astro/*
  Cache-Control: public, max-age=31536000, immutable

/*.html
  Cache-Control: public, max-age=0, must-revalidate

/*
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
```

The third block applies to paths not matched above. Order matters: the first matching rule wins, so specific patterns come first.

Verify after the first deploy:

```bash
curl -sI https://example.com/_astro/app.abc123.js | grep -i cache-control
curl -sI https://example.com/blog/first-article/ | grep -i cache-control
```

The first should say immutable; the second should say must-revalidate.

## Start with a system font

The cheapest performance decision is also the one most likely to be reversed later, so make it deliberately: body text in a system stack, no webfont.

```css
:root {
  --font-sans: ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto,
    "Helvetica Neue", Arial, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
}
```

If the design requires a webfont later, add one subset weight for headings only. Starting from zero makes that addition a visible cost rather than a default.

## Pick a hosting plan that includes build minutes

Build minutes are the constraint that appears first on a site with frequent deploys. A platform that includes a generous allowance lets you rebuild on every pull request, which is what makes preview verification practical.

The practical check before committing to a host: does a pull request produce a preview URL automatically, and does it cost anything. A host without preview builds forces verification onto the production domain, which is slower and riskier.

## Decide the URL shape before the first article

Performance and URL structure interact in a way that is easy to miss. A site served from a subdirectory generates longer asset paths and, more importantly, forces a decision about absolute versus relative URLs that affects caching and canonical tags.

Decide now whether the site lives at a domain root or a subpath, and build every URL through one helper. Changing this later means rebuilding every page and re-checking every canonical, which is a day of work for a decision that takes a minute.

```ts
// src/config/site.ts
export const siteConfig = {
  siteUrl: "https://example.com",
  basePath: ""
};
```

An empty `basePath` for a root domain, `/repo-name` for a project site. Every component imports it rather than hardcoding a leading slash.

## Configure images before the first upload

Two settings prevent the most common image problem: putting sources in `src/assets` so they are processed, and setting an explicit width list.

```astro
---
import { Image } from "astro:assets";
---
<Image src={src} alt={alt} widths={[400, 728, 1092]} sizes="(max-width: 780px) 100vw, 728px" format="webp" />
```

The default of serving the original file is what produces 4 MB pages. A component that requires `widths` and `sizes` prevents it.

## Set three budgets on day one

Budgets are easier to keep than to introduce. Set them before there is anything to measure, so they reflect intent rather than current state.

| Budget | Value | Enforced by |
| --- | --- | --- |
| HTML per page | 60 KB | Build script |
| Images per page | 200 KB | Build script |
| Scripts on article pages | 0 | Build script |

```js
// scripts/budgets.mjs
import { readFile, stat } from "node:fs/promises";
const html = await readFile("dist/blog/first-article/index.html", "utf8");
const size = Buffer.byteLength(html);
const scripts = (html.match(/<script[^>]*src=/g) ?? []).length;
if (size > 60 * 1024) throw new Error(`HTML ${size} bytes over budget`);
if (scripts > 0) throw new Error(`${scripts} scripts on an article page`);
console.log("budgets ok");
```

Running it against one page is enough at the start; extend to all pages when the site has more than a handful.

## Add a sitemap and a 404 page before launch

Neither is a performance feature and both affect how the site is evaluated. A sitemap gives crawlers the inventory; a 404 page keeps a broken link from becoming a dead end.

```bash
curl -sI https://example.com/sitemap-index.xml | head -1
curl -sI https://example.com/does-not-exist/ | head -1
```

The second should return 404, not 200. A host that serves the homepage for missing paths produces soft 404s that hide broken links indefinitely.

<figure class="evidence-figure"><img src="/images/evidence/static-site-performance-setup/evidence.png" alt="Initial build output for a static content site with generated pages and assets"><figcaption>Recorded first build for this site. Establishing the baseline before the first article is what makes every later regression measurable against a known starting point.</figcaption></figure>

## Keep the setup document short enough to follow

A launch checklist that runs to forty items gets partially completed. Four sections — headers, fonts, images, budgets — with three to five items each is enough for a content site, and each item is verifiable in a command.

The test for whether an item belongs: can you state, in one line, how you would confirm it. If not, it is a preference rather than a setup step.

## Write the baseline down before launch

A number you remember is not a baseline. Store the four starting measurements in a file in the repository, dated, so every later comparison has a reference that does not depend on anyone's recollection.

## Verification

After the first deploy, confirm five things. HTML revalidates and assets are immutable. The response is compressed. The page has one stylesheet and no scripts. Images have multiple variants and a `sizes` attribute. A missing path returns 404.

Record the four baseline numbers — HTML size, image bytes, blocking count, LCP — in a file in the repository. That file is the reference every later change is compared against.

## Limitations and recommendation

A good starting configuration does not stay good by itself. The budgets need to run in CI, and the baseline needs to be re-measured after template changes.

The recommendation is to spend the first hour on headers, fonts, images, and budgets rather than on a design system. Those four decisions are cheap now and expensive to change later, which is the definition of the right thing to do first.

Continue with [the Astro performance checklist](/blog/astro-performance-checklist/) and [setting a JavaScript budget](/blog/javascript-budget-static-site/).
