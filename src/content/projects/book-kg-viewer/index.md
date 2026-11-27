---
published: true
title: "MetaMatx"
category: "Software I built"
order: 11
summary: "Knowledge graphs of books and courses, built to help me learn."
lede: "Open a book or a course, choose a chapter or lecture, and see what each idea builds on. Then learn any idea with the Tutor."
cover: ./cover.png
coverAlt: "MetaMatx focused on one idea, Exact line search. The ideas it needs are laid out as cards from left to right, and the sidebar shows the notes for it with an equation typeset."
caption: "One idea and the ideas it needs, laid out left to right, with its notes in the sidebar. Screenshot of the running page."
when: "Since October 2026"
builtWith: "TypeScript, Bun, Next.js, RDF, Oxigraph, SPARQL, React Flow, cosmos.gl, KaTeX"
links:
  - label: "Open the library (metamatx.com)"
    href: "https://metamatx.com/"
---

## What you can do with it

- **Browse the library** of books and courses.
- **Open a chapter or a lecture as a graph.** Each idea is a card, with lines to the ideas it needs.
- **Focus on one idea.** Bring in what it needs, or what needs it, one step at a time, or search for an idea by name.
- **Learn it with the Tutor.** Ask about any idea and get help understanding it.
- **See a whole book at once.** Every idea is a dot, and each chapter forms its own island.

<figure>

![The whole-book view: clusters of coloured dots on a dark canvas, one cluster per chapter, with a key listing the chapters.](./whole-book.png)

<figcaption>A whole book at once. Each chapter forms its own island.</figcaption>
</figure>

## How I built it

Each book starts as a set of concept maps, one per chapter, listing the chapter's ideas and what each one needs. A TypeScript pipeline turns them into one graph per book, stored in Oxigraph, an RDF database, and read with SPARQL. The site is built with Next.js. React Flow draws the focused view and cosmos.gl draws the whole book.

## Where it stands

It's live at metamatx.com, and the library keeps growing.
