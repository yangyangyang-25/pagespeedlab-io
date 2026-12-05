---
title: "Performance-Friendly Templates for SEO Sites"
description: "Design article and archive templates whose default state is fast, so writers cannot accidentally ship a heavy page."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Static Publishing"
articleType: "tutorial"
tags: ["Static Publishing", "PageSpeedLab.io"]
draft: false
seoTitle: "Performance-Friendly Templates for SEO Sites"
seoDescription: "Design article and archive templates whose default state is fast, so writers cannot accidentally ship a heavy page."
---

Performance problems on content sites are rarely caused by writers. They are caused by templates whose default state is expensive: a layout that loads three stylesheets, a related-posts block that ships a client script, an image component that defaults to the original file size.

The fix is to make the cheap option the default and the expensive option an explicit, reviewable decision.

## Prerequisites

- A template system with a shared layout
- A build you can measure per page
- Agreement on what an article page is allowed to load

## Set the default to zero scripts

An article page needs no JavaScript to be read. Starting from zero means every script that appears was added deliberately, which makes review possible.

```astro
---
// src/layouts/PostLayout.astro
const { post, headings } = Astro.props;
---
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link rel="stylesheet" href="/styles/site.css" />
  </head>
  <body>
    <slot />
  </body>
</html>
```

One stylesheet, no script tag. If a component later needs interactivity, it carries a `client:` directive and the script appears only on pages that use that component.

The review question becomes concrete: does this pull request add a script to article pages. A yes is a decision, not an accident.

## Make the image component require a decision

An image component that defaults to `loading="lazy"` will eventually be wrong on the first image. One that defaults to eager will load images the reader never sees.

Neither default is safe, so require the caller to state priority.

```astro
---
const { src, alt, priority } = Astro.props;
if (priority === undefined) throw new Error("Image requires an explicit priority prop");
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

Throwing at build time is aggressive and effective. A missing prop fails the build with a message that names the component, which is better than a page that silently loads everything.

## Make the header cheap too

The header appears on every page, so anything it loads is paid for site-wide. Two habits keep it light.

Do not put a search field in the header unless search exists. A disabled input suggests a feature and adds nothing; an enabled one usually pulls in a script.

And render the navigation as plain links. A menu that requires JavaScript to open is a menu that does not exist for a reader whose script failed, and it adds a script to every page for a behaviour that CSS can handle with a `details` element.

## Keep the archive template free of per-card work

An archive page renders many cards, so any per-card cost multiplies. Three things cause trouble: reading a collection entry's rendered content to compute reading time, generating a unique image variant per card, and attaching a client component to each card.

```ts
// Compute reading time from the raw body once, at build time
const minutes = Math.max(1, Math.round(post.body.split(/\s+/).length / 220));
```

Store the value in the collection entry rather than recomputing it in the template. If the computation is cheap today, it will not be when the archive has two hundred cards.

## Cap what the related block can load

A related-posts component is the most common place a content site adds weight without noticing. If it renders card images, a page with three related posts downloads three more images.

Two rules keep it cheap: render related posts as text links without images, and never attach a client component to the block. If images are required for the design, use a fixed small variant rather than the article's full-size image.

## Prefer CSS to script for layout behaviour

Every behaviour a template implements in JavaScript is a script on every page that uses the template. A disclosure menu, a sticky header, a back-to-top control, and a responsive table can all be done in CSS with no script at all.

```html
<details>
  <summary>On this page</summary>
  <nav>...</nav>
</details>
```

That markup gives an accessible disclosure with keyboard support and zero JavaScript. Reaching for a component before checking whether the platform already provides the behaviour is how templates accumulate weight.

## Verify per template, not per page

Measure one page per template and treat the numbers as the template's budget.

```bash
npm run build
for p in dist/index.html dist/blog/index.html dist/blog/example/index.html; do
  echo "== $p"
  echo "html $(wc -c < "$p") bytes"
  echo "scripts $(grep -o '<script[^>]*src=' "$p" | wc -l)"
  echo "styles $(grep -o 'rel="stylesheet"' "$p" | wc -l)"
done
```

An article page with more than one stylesheet or any script is a template defect, not a content defect. Fix it once and every article improves.

## Make the cheap path the visible path

A template is a set of defaults, and defaults are what most pages use. If the fast option requires extra work, most pages will be slow.

That principle has a corollary worth stating: do not add a feature to the shared layout unless it is needed on every page. Search belongs on a search page. A theme toggle belongs in a header component that only appears where the theme is stored. A newsletter prompt belongs at the end of an article, not in the layout that wraps the homepage.

<figure class="evidence-figure"><img src="/images/evidence/performance-friendly-templates/evidence.png" alt="Build output showing generated pages from a performance-oriented template"><figcaption>Recorded build for this site. Measuring one page per template is sufficient because the template is what determines the default cost; a single heavy article is a separate, smaller problem.</figcaption></figure>

## Verification

After a template change, rebuild and check three page types: article, archive, homepage. Confirm the script count is zero on article and archive pages, the stylesheet count is one, and the HTML size has not grown by more than a few kilobytes.

Then open one article on a throttled connection and confirm text is visible before any image loads. That is the practical definition of a fast template.

## Limitations and recommendation

A template can only control what it renders. A writer who embeds a third-party iframe or a 4 MB screenshot will produce a slow page regardless, which is why the content audit and the image pipeline matter alongside the template.

The recommendation is to enforce the defaults in the build: zero scripts, one stylesheet, explicit image priority. A template that requires a decision for anything expensive will stay fast; one that permits defaults will drift within a quarter.

Continue with [setting a JavaScript budget](/blog/javascript-budget-static-site/) and [the Astro performance checklist](/blog/astro-performance-checklist/).
