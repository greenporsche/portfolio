---
published: true
title: "This site"
category: "Software I built"
order: 14
summary: "The portfolio itself, and how it was made."
lede: "A static site that puts my projects in one place."
cover: ./cover.png
coverAlt: "The top of the home page: a grey band listing awards, the name Siddharth Krishna in huge black capitals, a short introduction, then a black Research band above the first project tiles."
caption: "The home page as it is now. Screenshot of the built site."
when: "November 2026"
builtWith: "Astro 7, TypeScript, plain CSS, Bun"
---

## Why I built it

I wanted one place that shows each project and says plainly what I did on it.

## How I built it

I reviewed three design mockups (a lab notebook, a racing "pit wall," and a brutalist one) and chose the brutalist direction. It went through two more passes.

The final design is written down in one file. It uses one typeface (Archivo), five colors and square corners. Links are British racing green, a nod to my handle "greenporsche."

The site is built with Astro as a static site, with plain CSS. Each project is one Markdown file in a single content collection. That one collection drives both the tiles on the home page and each project's own page. The first list of projects came from a small script that also generated the home mockup.

## The hard part

The first passes looked generic. The first version of the brutalist direction had a slogan with one italic word, counter boxes ("2×", "30+"), a scrolling ticker, status badges, "01 / 02" section numbers, small letter-spaced labels and a cream background. All of those were cut. The design file now lists them as things the site must not have. What's left is black rules, heavy type, plain sentences, and my own figures and papers as the only images.

The second problem showed up in review. When a reader turned up their browser's text size, the grid columns would not shrink and long words pushed past the edge of the page. The fix was to let the columns shrink, let long words wrap, and let the breadcrumb row wrap. The same review added a visible focus ring, a main landmark, clearer names for the tile links, a 65-character line length, and type sizes in rem so the reader's text setting applies.

## Where it stands

The site is live at portfolio.siddharthkrishna.com. New projects go live as their pages are finished.
