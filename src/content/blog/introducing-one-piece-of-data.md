---
title: "Introducing One Piece of Data: the One Piece world, explored through data"
date: 2026-12-09
description: "One Piece of Data turns the One Piece manga into a cross-linked database of chapters, characters, arcs, devil fruits and bounties, with analytics, daily games, an AI chat, and data-driven reels."
tags: ["One Piece", "Data Visualization", "Python", "React", "Supabase", "Side Project"]
category: "Development"
draft: true
toc: true
ogImage: "/media/onepieceofdata.jpg"
---

I have been reading One Piece for a long time, and at some point the questions I had stopped being about the story and started being about the numbers. Who appears in the most chapters? Which arc is the longest? Which characters vanished before the time skip and never came back?

So I built [**One Piece of Data**](https://onepieceofdata.com/): a data-exploration site for the One Piece universe, where chapters, characters, arcs, devil fruits and bounties are all cross-linked and ready to dig into.

![One Piece of Data home page](/media/onepieceofdata.jpg)
*One Piece of Data: your Log Pose to Laugh Tale*

- **Explore it:** [onepieceofdata.com](https://onepieceofdata.com/)
- **Studio (reels and carousels):** [viz.onepieceofdata.com](https://viz.onepieceofdata.com/)
- **Follow along:** [@onepieceofdata on Instagram](https://instagram.com/onepieceofdata)
- **Source:** [data pipeline](https://github.com/ismailsunni/onepieceofdata), [website](https://github.com/ismailsunni/onepieceofdata-react), [studio](https://github.com/ismailsunni/onepieceofdata-studio)

## What you can do with it

**Explore.** Every character has a detail page with their bio, appearances, devil fruit, haki, affiliations and occupation. The character table can be sorted and filtered by saga, arc, chapter, or which side of the time skip they appear on. Devil fruits, affiliations, occupations, sagas, arcs, volumes and chapters all have their own pages, linked to each other.

**Analyse.** There are dashboards for bounties, appearances, demographics, the story and character rankings, plus interactive tools: compare characters, browse the character network, follow the timeline, or watch an appearance race. Each character also gets a calendar of their appearance streaks.

**Play.** Because the data is all there, it was hard to resist building games on top of it: *Guess the Character* from a portrait, *Who Am I?* with progressive hints, *Name Them All* for an arc or saga against the clock, and daily games like *Mystery Character*, *Chop-Chop Hangman* and *Poneglyph*, a scrambled crossword of character names.

**Ask.** An AI chat assistant answers questions about the story using the same database.

## How it is built

The project has three parts.

**The data pipeline** ([onepieceofdata](https://github.com/ismailsunni/onepieceofdata)) is the oldest part, written in Python. It scrapes chapters, volumes, characters, arcs and sagas from the [One Piece Fandom Wiki](https://onepiece.fandom.com/), validates every record with Pydantic, and stores it in [DuckDB](https://duckdb.org/). Fourteen post-processing steps enrich the data with birth dates, affiliations, devil fruits, haki, occupations, appearance analytics and an importance score. The result is exported to PostgreSQL on Supabase. The same pipeline also embeds the wiki text for retrieval and extracts a knowledge graph of characters and their relationships with an LLM, which powers the AI chat.

**The website** ([onepieceofdata-react](https://github.com/ismailsunni/onepieceofdata-react)) is a React 19 and TypeScript app on top of Supabase, using TanStack Query and Table for data, Recharts for charts, and Sigma.js for the character network. It is deployed on Cloudflare.

**The studio** ([onepieceofdata-studio](https://github.com/ismailsunni/onepieceofdata-studio)) makes short, data-driven reels and carousels with [Remotion](https://www.remotion.dev/): the ten lowest bounties revealed bottom-up (Chopper's ฿1,000 as the punchline), a bar-chart race of character appearances, every arc ranked by length, and characters who vanished before the time skip. Each one queries Supabase once at build time, so the same data always renders the same frames. These are what I post on [Instagram](https://instagram.com/onepieceofdata), and you can preview all of them in the [online gallery](https://viz.onepieceofdata.com/).

## What's next

<!-- TODO: add your plans for the project here -->

If you are a One Piece fan, give it a try at [onepieceofdata.com](https://onepieceofdata.com/), and let me know which question about the story you would like the data to answer next.
