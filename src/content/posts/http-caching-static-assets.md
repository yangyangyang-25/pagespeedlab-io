---
title: "HTTP Caching for Static Assets"
description: "Cache-Control directives that make a static site fast without going stale: immutable hashed files, revalidated HTML, and the one header that causes most stale-page bugs."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "Static Publishing"
articleType: "tutorial"
tags: ["Web Performance", "Static Publishing"]
draft: false
seoTitle: "HTTP Caching for Static Assets"
seoDescription: "Cache-Control directives that make a static site fast without going stale: immutable hashed files, revalidated HTML, and the one header that causes most stale-page bugs."
---

```bash
grep -rho 'cache-control: [^"]*' dist 2>/dev/null | sort | uniq -c | head
```

<figure class="evidence-figure"><img src="/images/evidence/http-caching-static-assets/evidence.png" alt="Terminal output listing cache control values found in the build" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. Whatever the build emits here is the default the CDN will respect, which is why the header is worth setting at the source.</figcaption></figure>

Caching is the only performance feature that makes a page faster on the second visit without any work on the first. It is also the feature most likely to serve last week's content, because the same mechanism that avoids a request also avoids a check.

The way to get both is to separate the assets that can never change from the ones that change constantly, and to give each a different header.

## Three classes, three headers

Every file a static site serves falls into one of three groups.

**Immutable assets** have a content hash in the filename. `app.9f3c2a.css` and `hero.4b81d.webp` are new URLs when their content changes, so they can be cached forever. `public, max-age=31536000, immutable`.

**Stable assets** keep their path across deploys: a favicon, a logo, a PDF. They can be cached for a week or a month, with the understanding that a change requires a rename or a purge. `public, max-age=604800`.

**HTML** is the entry point and the thing that changes most. It should be storable but revalidated: `public, max-age=0, must-revalidate`, or a short `s-maxage` for the shared cache.

A site that applies one header to all three either serves stale HTML or fails to cache anything.

## Why immutable is safe only with hashes

`immutable` tells the browser not to revalidate even on a reload. That is a promise that the URL's content will never change, and it is only true when the URL contains a hash of the content.

Applying `immutable` to an unhashed file produces the worst kind of bug: a visitor who reloads the page still gets the old CSS, and no amount of cache clearing on the server changes their copy. The only fix is a new filename.

If the build does not hash a file, that file does not get `immutable`. It is a one-line rule and it prevents an entire class of support tickets.

## Revalidation is not the same as no caching

`max-age=0, must-revalidate` reads like "do not cache", and it is not. The response is stored; the browser simply has to check with the server before using it.

That check is cheap. With an `ETag` or `Last-Modified`, the server answers `304 Not Modified` with no body, so the cost is one round trip and a few hundred bytes rather than the whole document.

The practical difference from `no-store` is large. A page with `no-store` is downloaded in full on every navigation, including a back button press. A page with `must-revalidate` is instant on the back button and one conditional request otherwise.

## The header that causes most stale pages

A long `max-age` on HTML is the single most common cause of "the deploy worked but the site is old". The edge is updated, the browser is not, and the browser is the layer nobody can purge.

A CDN purge clears the edge. It cannot reach a copy stored in a browser under a one-day `max-age`, and it cannot reach a service worker's cache at all.

The fix is not a bigger purge; it is a smaller `max-age` on HTML. A site that deploys daily and serves HTML with `max-age=86400` will always be up to a day stale for returning visitors.

## Where to set the header

Three layers can set it, and the closest to the file wins.

A `_headers` file in the output directory is the most reviewable: it ships with the deployment and is versioned with the content. A server configuration does the same for a self-hosted origin. A CDN rule in a dashboard is the least visible and the most likely to drift.

Setting the header in two layers produces a conflict that resolves by precedence rather than by intent. Pick one layer, preferably the one in the repository.

## Version the URL when the header cannot change

Some assets cannot be hashed: a file uploaded by a client, an image referenced from an email, a PDF linked from a partner site. The URL is fixed and the content is not.

For those, the header has to be short and the change has to be explicit. `public, max-age=3600` with an `ETag` means a change is visible within an hour and a returning visitor costs one conditional request. That is acceptable for a file that changes monthly and unacceptable for one that changes hourly.

The alternative is a query string that the build increments, such as `?v=3`. It is not as reliable as a hashed path, because some proxies ignore query strings when caching, but it is better than a long `max-age` on a URL that changes.

## Verification

Check four things after a header change.

A hashed asset returns a long `max-age` with `immutable`. An HTML page returns `max-age=0` and an `ETag`. A conditional request for the HTML returns `304` rather than `200`. And a deploy changes the HTML response without requiring a purge.

```bash
curl -sI https://example.com/ | grep -i 'cache-control\|etag'
curl -sI https://example.com/_astro/app.css | grep -i 'cache-control'
```

The first should show a zero `max-age`; the second should show a year. If both show the same value, one rule is covering everything.

## Limitations and recommendation

This guide covers response caching for static assets. It does not cover service worker caching, which adds a layer the server cannot purge, or CDN-specific features such as stale-while-revalidate at the edge.

The recommendation is to hash assets and cache them for a year, keep HTML on revalidation, and set the headers in the repository. A cache header is a promise about how often the file changes, so it belongs next to the file.

Continue with [critical CSS](/blog/critical-css-inline-static/) and the [static site waterfall analysis](/blog/static-site-waterfall-analysis/).
