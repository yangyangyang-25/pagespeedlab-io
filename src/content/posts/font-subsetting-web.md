---
title: "Subsetting Web Fonts Without Breaking Text"
description: "A full font file carries glyphs a page will never use. How to subset safely, what to do about accents and fallback ranges, and the failure that only appears in one language."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "Web Performance"
articleType: "tutorial"
tags: ["Web Performance"]
draft: false
seoTitle: "Subsetting Web Fonts Without Breaking Text"
seoDescription: "A full font file carries glyphs a page will never use. How to subset safely, what to do about accents and fallback ranges, and the failure that only appears in one language."
---

```bash
grep -rc "@font-face" src/ | grep -v ":0" | head -3
```

<figure class="evidence-figure"><img src="/images/evidence/font-subsetting-web/evidence.png" alt="Terminal output showing which files declare web fonts" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The declarations are the place subsetting happens, and the place where a missing range becomes a visible fallback.</figcaption></figure>

A Latin font file is often 200 to 400 kilobytes. A page that uses 80 distinct characters from it downloads all of them, because the browser cannot ask for part of a file.

Subsetting cuts the file to the glyphs the page needs. Done well it is the largest single reduction available for a text-heavy site. Done badly it produces a page where one word renders in a different font and nobody notices until a reader reports it.

## What subsetting removes

A subset keeps a list of characters and discards the rest. The list is either explicit or derived from a range: basic Latin, Latin extended, Cyrillic, Greek.

The savings are large because font files are mostly tables for glyphs, kerning pairs, and hinting that a given page never references. A subset with 100 characters can be under 20 kilobytes.

The risk is the same mechanism. A character outside the list falls back to the next font in the stack, which means a page that looks correct in testing and wrong when a product name contains an accent.

## Subset by range, not by page text

Extracting the exact characters used on one page produces the smallest file and the most fragile result. A new article with a new word breaks it, and the break is invisible in review.

A range-based subset — Latin plus Latin extended — covers the languages the site publishes in, with a small margin. It is slightly larger and it survives new content.

The margin matters. Latin extended adds the accented characters used in French, German, Spanish, and Polish, and it is a few kilobytes. Skipping it to save those kilobytes is a bad trade for a site that ever quotes a name.

## Use unicode-range for multiple subsets

A single font file per weight is the simple arrangement. A better one splits the font into ranges and declares each with `unicode-range`, so the browser downloads only the ranges the page's text needs.

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-latin.woff2") format("woff2");
  unicode-range: U+0000-00FF, U+0131, U+0152-0153;
  font-display: swap;
}
```

The browser matches characters in the document against the ranges and fetches only the files it needs. A page with no Cyrillic never downloads the Cyrillic file, and a page with one Russian word downloads it once.

That is the arrangement the major font services use, and it is worth copying because it makes the failure mode graceful: a missing range falls back to a system font for those characters only.

## Keep the original in the repository

A subset is a build artefact, not a source file. Keeping only the subset means the next change to the character set requires the original back, and a font licence usually does not allow reconstructing it from a subset.

The arrangement that works is to keep the full font in a source directory that is not deployed, and generate the subset into the public directory at build time. The build is reproducible and the original is available.

That also makes the subset reviewable: a diff of the generated file size is visible in the build log, which is how a change to the range becomes a number rather than an opinion.

## Formats and the fallback order

`woff2` is the only format worth shipping. It is supported everywhere that matters and compresses better than the alternatives.

A stack of `woff2`, `woff`, and `ttf` triples the build for browsers that no longer exist in meaningful numbers. The exception is a site that must support an old embedded browser, which is a different project.

The `font-display` value matters as much as the format. `swap` shows text immediately in a fallback and swaps when the font arrives, which is the right trade for body text. `optional` lets the browser skip the font entirely on a slow connection, which is the right trade for a decorative heading.

## The metric mismatch that causes layout shift

A swap changes the width of every line, and a font with different metrics shifts the layout when it arrives.

Two properties reduce it. `size-adjust` scales the fallback to match the web font's x-height. `ascent-override` and `descent-override` adjust the vertical metrics.

The combination does not eliminate the shift; it reduces it below the threshold that counts. That is enough, and it costs three lines per font face.

## Verify with text that is not English

The check that catches a broken subset is a page containing the characters the site claims to support. A product name with an umlaut, a quoted title in French, a currency symbol.

Rendering that page with the font loaded and with the font blocked shows whether the fallback covers the missing glyphs. A character that changes shape between the two states is a character outside the subset.

## Verification

Check four things after subsetting.

The font file is smaller than the original by a meaningful margin. A page with accented characters renders them in the web font rather than a fallback. No layout shift occurs when the font loads, confirmed by a trace. And the total font weight per page is under the budget you set.

```bash
find dist -name "*.woff2" -exec ls -lh {} \; | awk '{print $5, $9}'
```

A file above 60 kilobytes is either not subset or subset by a range wider than the site needs.

## Limitations and recommendation

This guide covers subsetting for a static site with self-hosted fonts. It does not cover variable font axes, which change the calculation, or licensing terms that restrict modification.

The recommendation is to subset by range rather than by page text, declare ranges with `unicode-range`, and verify with accented content. A subset that breaks one word is worse than a file that is 100 kilobytes larger.

Continue with [font loading performance](/blog/font-loading-performance/) and [critical CSS](/blog/critical-css-inline-static/).
