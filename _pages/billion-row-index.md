---
layout: case-study
study: index
title: "Building an index on a billion-row table while deploys kept running"
lede: "A creator asked which files their customers had downloaded. We had the data, in a table too large to search."
description: "Adding a covering index to a 1.04 billion row MySQL table online at Gumroad, and why the first swap failed."
permalink: /case-studies/billion-row-index/
facts:
  - {v: "1.04B", k: "rows indexed online"}
  - {v: "2–3 s", k: "replica lag during the copy"}
  - {v: "~230 GiB", k: "freed in each database afterwards"}
flow:
  title: "How an online index build works"
  lanes:
    - steps:
        - {t: "Empty copy", d: "Same table, new index"}
        - {t: "Copy in small pieces", d: "Slows down if replicas lag"}
        - {t: "Triggers", d: "Send new writes to both tables"}
        - {t: "Swap names", d: "Needs a brief lock on the table", tone: new}
        - {t: "Drop the old table"}
timeline:
  title: "The build in November 2026"
  rows:
    - {w: "Before", t: "Deploy checks now block only changes to the table being copied, so other migrations carry on."}
    - {w: "Nov 15", t: "The copy finishes, but all 60 attempts to swap the tables fail.", tone: bad}
    - {w: "Nov 15", t: "Restart the build, this time stopping before the swap."}
    - {w: "Nov 16", t: "Swap by hand at a quiet moment. It works first time, and download counts go live for everyone."}
---
Gumroad records an event each time someone downloads a file. The table behind it had 1.04 billion rows. Counting downloads for one seller meant reading every event their files had ever had, then throwing most of them away.

## An index that holds the whole answer

The report needs four things: the file, the type of event, the date and the purchase. I put all four in one index, in that order. MySQL can then answer from the index alone and read only the dates asked for.

It starts with the same column as an existing index, so it could replace that one. The table still has a single index on that column.

## Building it without stopping anything

{% include cs/flow.html flow=page.flow %}

The copy was going to take a long time, and our deploy process refused to run any migration while one was under way. The rule was there to stop two schema changes colliding. It would also have blocked every deploy for the length of the build.

I narrowed it. While a copy is running, changes to that table are refused and everything else goes ahead. The old rule had an override switch, but the deploy never passed it on, so it had never been usable. I removed it.

{% include cs/timeline.html timeline=page.timeline %}

## Why the swap failed

Swapping two table names takes an instant, but it needs a moment when no query is using the table. A five-minute count was running on the primary. The tool tried 60 times and gave up before that query finished.

So I split the job. The copy runs unattended and stops when it's ready. A person then checks for long queries and does the swap.

## What it cost

For a while each database held the table twice. That triggered automatic storage growth of 600 GiB on both, and RDS storage can't be reduced afterwards. We'd have needed the space eventually, but it arrived a few weeks early and adds about $210 a month. The autoscaling threshold is worth checking before a copy this size.

## Protecting the numbers

One more thing had to change before creators could rely on the report. A public endpoint accepted download events from anyone, so counts could be inflated. The server already records real downloads itself, and the endpoint now rejects that type.

Creators have been able to see downloads for each file since November 16.
