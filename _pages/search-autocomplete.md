---
layout: case-study
study: autocomplete
title: "The autocomplete that searched fourteen years of page views"
lede: "Clicking an empty search box asked every page-view index since 2012 for five recent products."
description: "Bounding one Elasticsearch query at Gumroad cut it from 657 shards to 12 and its median time from 73 to 21 ms."
permalink: /case-studies/search-autocomplete/
facts:
  - {v: "657 → 12", k: "shards searched per call"}
  - {v: "73 → 21 ms", k: "median query time"}
  - {v: "+79%", k: "viewers who get a full list of five"}
flow:
  title: "What one click on the search box looked through"
  lanes:
    - label: "Before: no time limit"
      steps:
        - {t: "Empty search box"}
        - {t: "170 monthly indices", d: "All 657 shards", tone: bad}
        - {t: "Last 5 views", d: "Sometimes one product five times", tone: bad}
    - label: "After: the last 30 days"
      steps:
        - {t: "Empty search box"}
        - {t: "2 monthly indices", d: "12 shards, 645 skipped", tone: new}
        - {t: "Last 5 products", d: "Each listed once", tone: new}
speed:
  title: "Elasticsearch query time, milliseconds"
  rows:
    - {k: "Median, before", v: "73", w: 57.9, tone: before}
    - {k: "Median, after", v: "21", w: 16.7}
    - {k: "90th percentile, before", v: "126", w: 100, tone: before}
    - {k: "90th percentile, after", v: "33", w: 26.2}
  note: "30 random active viewers, two runs each, alternating which version ran first. Measured in production on November 24, 2026."
---
Click the search box on Gumroad's marketplace without typing and it suggests products you viewed recently. Behind that, page views are stored in one search index per month. There were 170 of them.

{% include cs/flow.html flow=page.flow %}

The query asked for the five latest views and gave no time limit. Elasticsearch had no way to know that a 2013 index couldn't contain them, so it checked every shard. With a 30-day limit, it can rule out the old ones before searching.

{% include cs/bars.html chart=page.speed %}

## The bug hiding next to it

The query returned the last five *views*, not the last five *products*. Open one product several times and it could fill the whole list. I grouped the results by product, which another part of the site already did.

I compared the results for 300 recent viewers before and after:

| | Before | After |
|---|---|---|
| Average products shown | 2.77 | 3.07 |
| Viewers with a full list of five | 76 | 136 |
| Viewers who see fewer products | – | 15 (5%) |

The 15 lost only products they'd viewed more than 30 days earlier. That seemed a fair trade.

## What it did and didn't save

Page-view indices took 45% of all shard searches on the cluster, but only 4% of the time spent on queries. Each search was cheap. There were just a great many of them, taking up slots that product search also needs.

So I described this as relieving pressure and making the box faster, and didn't claim it would shrink the cluster.
