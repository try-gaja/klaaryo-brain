---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-27 | company | home in three languages, agent, product, customers, guide, demo and careers pages | curl -sL raw HTML: a Framer site, server-rendered, full text, no scraper credit | none |
| 2026-11-27 | company | seed release PDF, a business case, a podcast page, the LinkedIn company page and posts | Exa fetch | none |
| 2026-11-27 | company | founders' profiles, press, directories | Exa search | none |
| 2026-11-27 | company | founders' LinkedIn member ids | Firecrawl fullenrich people/match, 3 credits | none |
| 2026-11-27 | competitors | competitor homes, pricing and sector pages, Inaz's ATS page | curl -sL raw HTML | Paradox /pricing returned its home; Inrecruiting pricing behind Cloudflare |
| 2026-11-27 | competitors | reviews, ownership, rivals' pages about the company, agency fees | Exa search, one Exa fetch, one Firecrawl scrape | bluco.ai: curl 114 characters, Firecrawl and Exa fetch empty, read through search highlights |
| 2026-11-27 | audience | customers' privacy notices, QSRP reports, posts, forms, the logo strip | curl for the site and the inline SVG names, Exa search and fetch | La Piadineria careers page CRAWL_NOT_FOUND; Big Mamma careers HTTP 500; nordsee.klaaryo.com returned only a loader |
| 2026-11-27 | audience-deep | Reddit threads | Firecrawl search with includeDomains reddit.com, excerpts only | Firecrawl scrape refused reddit.com, 3 of 3 |
| 2026-11-27 | audience-deep | trade press, surveys, job ads, reviews | Exa search excerpts, one Firecrawl scrape of G2 | none |
| 2026-11-27 | narrative | site claims, case studies, the white paper form | curl -sL raw HTML | none |
| 2026-11-27 | narrative | Meta and LinkedIn ad libraries | Chrome, Playwright held by another chat; Meta by the domain in quotes and by keyword, LinkedIn by name plus a sector word | LinkedIn ad detail pages empty on a second pass |
| 2026-11-27 | voice | site copy, inline CSS and font declarations, the careers site | curl -sL raw HTML, the hex values counted; Firecrawl branding on two pages as the cross-check | no press kit, seven routes 404 |
| 2026-11-27 | voice | company page and founders' posts | Exa search | none |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
