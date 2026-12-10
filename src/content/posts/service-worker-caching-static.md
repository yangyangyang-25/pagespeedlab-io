---
title: "A Service Worker for Repeat Visits"
description: "A service worker can make a second visit instant or serve a stale site forever. The cache strategy that fits a static site, and the update path that avoids a stuck version."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "Static Publishing"
articleType: "tutorial"
tags: ["Web Performance", "Static Publishing"]
draft: false
seoTitle: "A Service Worker for Repeat Visits"
seoDescription: "A service worker can make a second visit instant or serve a stale site forever. The cache strategy that fits a static site, and the update path that avoids a stuck version."
---

```bash
find dist -name "*.html" | wc -l
```

<figure class="evidence-figure"><img src="/images/evidence/service-worker-caching-static/evidence.png" alt="Terminal output counting the pages a service worker would need to manage" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The page count decides the strategy: a handful of templates can be precached, a growing archive cannot.</figcaption></figure>

A service worker sits between the page and the network. It can answer a request from a cache the browser keeps, which makes a repeat visit nearly instant, and it can keep answering after the site has changed.

That second capability is the risk. A service worker is a cache the server cannot purge, and a badly written one serves last month's site to a visitor who has no way to know.

## What it is worth on a static site

The benefit is narrow and real. A static site already caches assets in the browser via `Cache-Control`, so the service worker adds less than it would for an application.

What it adds is control over HTML. A static site serves HTML with a short cache lifetime, so every navigation costs a conditional request. A service worker can serve the cached HTML instantly and update it in the background, which removes that request from the critical path.

The second benefit is offline. A reader on a train can open a page they have already visited. For a documentation site, that is a genuine feature; for a marketing page, it is not.

## Three strategies, and where each belongs

**Cache first** answers from the cache and never checks the network. It is right for hashed assets whose URLs change with their content, and wrong for HTML.

**Network first** tries the network and falls back to the cache. It is right for HTML when freshness matters more than speed, and it fails slowly on a bad connection.

**Stale while revalidate** answers from the cache immediately and updates it in the background. It is the best fit for HTML on a content site: the reader never waits, and the next navigation gets the new version.

A single worker can apply all three, keyed on the request path. That is the arrangement worth writing, because a single strategy applied to everything is either stale or slow.

## The update path is the hard part

A service worker updates when the browser checks for a new version, which happens on navigation and at most once per day in some browsers. Until it updates, the old worker controls the page.

Two consequences. A deploy is not visible to a controlled client until the new worker activates, and an old worker that caches aggressively can hold a site back for days.

The standard fix is `skipWaiting` plus `clients.claim`, which activates the new worker immediately. The cost is that a page loaded with the old assets may request a file the new worker no longer has, which produces an error in the middle of a session.

The safer pattern is to prompt: detect the new worker, show a small "reload to update" notice, and let the reader decide. More code, fewer surprises.

## Version the cache, not the URLs

A cache name such as `site-v1` is the mechanism that lets a new worker discard the old cache. Without a version in the name, the new worker opens the same cache and inherits stale entries.

The version can be the build timestamp, injected at build time. That makes every deploy a new cache and every old cache collectable, which is the behaviour you want.

The failure mode to avoid is a cache name derived from something that never changes, such as the site name. That worker updates its code and keeps its stale data.

## Test the update path deliberately

The update path is the part that fails silently, so it should be exercised rather than assumed.

The test is to load the site, deploy a visible change, reload twice, and watch when the new content appears. A worker that shows the change on the second reload is working. One that shows it after a day is holding the site back.

Running that test once per release is enough to catch a cache name that never changes, which is the bug that turns a service worker into a permanent stale copy.

## What not to cache

Three categories.

**Anything authenticated.** A cached response for a logged-in user can be served to the next visitor on a shared device. Static sites rarely have this, and a site that adds a members area should exclude those paths explicitly.

**Form endpoints.** A `POST` is not cacheable, but a `GET` to an API that returns user-specific data is, and a worker that caches it leaks data.

**Large media.** A video or a large image fills the cache quota, and the browser evicts entries without asking. The worker then serves a page whose assets are missing.

## Verification

Check four things after adding a worker.

The first visit registers the worker and the second is served from the cache, confirmed in the application panel. A deploy produces a new worker version and a new cache name. An authenticated or form path is excluded. And clearing the site data restores a normal network load.

```bash
curl -s https://example.com/sw.js | head -5
```

The file must be served from the origin root or a scope that covers the pages it controls. A worker at `/assets/sw.js` cannot control `/blog/`.

## Limitations and recommendation

This guide covers a service worker for a static content site. It does not cover background sync, push notifications, or the details of the cache storage quota.

The recommendation is to use stale-while-revalidate for HTML, cache-first for hashed assets, and a build-stamped cache name. Then treat the update path as a feature rather than an afterthought, because a stuck worker is invisible until a reader reports an old page.

Continue with [HTTP caching](/blog/http-caching-static-assets/) and [field data](/blog/field-data-performance/).
