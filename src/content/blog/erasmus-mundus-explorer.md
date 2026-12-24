---
title: "Erasmus Mundus Explorer: find your Erasmus Mundus master, faster"
date: 2026-12-24
description: "A faster, filterable explorer for the 200 Erasmus Mundus Joint Masters, with deadlines, scholarships and tuition fees pulled from each programme's website."
tags: ["Erasmus Mundus", "Scholarship", "Data Visualization", "Side Project"]
category: "Development"
toc: true
ogImage: "/media/erasmus-mundus-explorer.jpg"
---

In 2018 I got an Erasmus Mundus scholarship for the [Master in Geospatial Technologies](http://mastergeotech.info/), studying in Münster and Castellón. It changed my life. Since then, many friends have asked me how to find a programme and how to apply.

The official [EACEA Erasmus Mundus catalogue](https://www.eacea.ec.europa.eu/scholarships/erasmus-mundus-catalogue_en) lists every Joint Master, but it is hard to search and compare. The things applicants actually care about, like deadlines, tuition fees and scholarship amounts, sit on each programme's own website. So I built [**Erasmus Mundus Explorer**](https://ismailsunni.id/erasmus-mundus-explorer/) to put them all in one place.

![Erasmus Mundus Explorer home page](/media/erasmus-mundus-explorer.jpg)
*Search 200 joint master programmes, with deadlines, scholarships and fees*

- **Explore it:** [ismailsunni.id/erasmus-mundus-explorer](https://ismailsunni.id/erasmus-mundus-explorer/)
- **Insights:** [the catalogue in numbers](https://ismailsunni.id/erasmus-mundus-explorer/insights.html)
- **Source:** [github.com/ismailsunni/erasmus-mundus-explorer](https://github.com/ismailsunni/erasmus-mundus-explorer)

## What you can do with it

**Search and filter.** Full-text search covers titles, summaries, universities, cities and specialisations. The filters show live counts, and you can filter by field of study, duration, country (any or all of them), university, teaching language, selection year, upcoming deadline, deadline before a date, maximum non-EU tuition, and whether there is a scholarship.

**Compare.** Sort by the soonest deadline, tuition, newest, or number of universities. Switch between cards and a sortable table, and open any programme in a detail panel to see its mobility path, languages and entry requirements.

**Shortlist and share.** Star the programmes you like (the shortlist stays in your browser), export the results to CSV, or share a filtered view with a link.

**See the big picture.** The [Insights](https://ismailsunni.id/erasmus-mundus-explorer/insights.html) page shows the whole catalogue in numbers: 200 programmes, 438 universities and partners in 63 countries, and a typical scholarship of €1,400 a month. Most deadlines fall in January and February, so now is a good time to start looking. Click any bar to see the programmes behind it.

![Erasmus Mundus Explorer insights page](/media/erasmus-mundus-explorer-insights.jpg)
*The catalogue in numbers*

## How it is built

The data comes in three steps, each a small Python script:

1. **Catalogue.** Scrape the official EACEA catalogue for the programme list, plus the countries, universities, fields, duration and selection years.
2. **Websites.** Fetch each programme's own website: the home page and its most relevant sub-pages.
3. **Extraction.** Use Claude (Haiku, through Claude Code) to pull structured details out of those pages: deadlines, scholarship, tuition, languages, mobility path and entry requirements.

The website itself is plain static HTML and JavaScript, served by GitHub Pages. No framework, no backend.

Because the details are extracted automatically, they can be wrong or outdated. Always check the programme's website before you apply. If you find a mistake, please [open an issue](https://github.com/ismailsunni/erasmus-mundus-explorer/issues).

## The response

I shared it on X with a short note in Indonesian: one of the legal and relatively relaxed routes for [#KaburAjaDulu](https://x.com/hashtag/KaburAjaDulu) is to apply for an Erasmus scholarship, there are lots of programmes, and you move between countries. The official website is a bit hard to use, so I built this.

[![My tweet about Erasmus Mundus Explorer](/media/erasmus-mundus-explorer-tweet.png)](https://x.com/ismailsunni/status/2133400136680398998)

I did not expect much, but [the tweet](https://x.com/ismailsunni/status/2133400136680398998) got more than 87,000 views, 4,700 likes, 668 reposts and 4,300 bookmarks. Erasmus+ Indonesia also [shared it on Instagram](https://www.instagram.com/p/DhUWK-OHzng). Thank you to everyone who shared it, and to everyone who sent feedback.

If you are thinking about studying abroad, give it a try. Good luck with your application! 🎓
