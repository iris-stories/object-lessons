---
title: Dr. Smith's Sample Essay
order: 1
part: Demo
---

## Introduction

This is my first essay using CB-Essay. I can write in **Markdown** with _formatting_.

Here's a paragraph with a [link](https://example.com).

## Another Section

- Bullet points work
- As expected<sup class="aside-ref"></sup><span class="aside">So do asides!
</span>

### Subsections too

I can add blockquotes:

{% include essay/feature/blockquote.html
   quote="This is a quotation"
   speaker="Someone Important" %}

And I can pull in the objects I've curated: 

{% include essay/feature/aside.html
   objectid="rosejournal001"
   text="This is the example item that I added back when we did our metadata workshop." %}