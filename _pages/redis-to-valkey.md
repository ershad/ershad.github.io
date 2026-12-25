---
layout: case-study
study: valkey
title: "How we cut Gumroad’s ElastiCache bill by 69%"
lede: "Valkey is a fork of Redis that AWS prices about 20% lower. The rest of the saving came from paying for the capacity we used."
description: "Moving Gumroad's production Redis to Valkey, resizing and reserving it: 69% off the ElastiCache bill with no application changes."
permalink: /case-studies/redis-to-valkey/
facts:
  - {v: "−69%", k: "production ElastiCache cost"}
  - {v: "~$27K", k: "saved a year"}
  - {v: "0", k: "application code changes"}
chart:
  title: "ElastiCache bill by month, 2026"
  rows:
    - {k: "September", v: "$3,550", w: 100, tone: before}
    - {k: "October", d: "Migration month", v: "$2,867", w: 80.8, tone: before}
    - {k: "November", d: "First full month on Valkey", v: "$1,042", w: 29.4}
  note: "September also includes about $300 a month of old staging Redis, removed on October 2. That is why this chart falls slightly further than 69%."
flow:
  title: "Three changes, in this order"
  lanes:
    - steps:
        - {t: "Change engine", d: "Redis 7 to Valkey 7.2, about 20% cheaper per node"}
        - {t: "Resize", d: "Sized to survive past queue backlogs, not average use", tone: new}
        - {t: "Reserve", d: "11 nodes for one year, once sizes were settled"}
timeline:
  title: "One cluster at a time"
  rows:
    - {w: "Before", t: "Audit every command production runs. Move local development and CI to Valkey so the whole test suite runs against it."}
    - {w: "Before", t: "Rehearse failover and rollback on staging while writes are running."}
    - {w: "Oct 21–25", t: "Move one cluster at a time behind a deploy freeze, checking each node's role before a failover."}
    - {w: "After each", t: "Run reconciliation scripts to find and finish any work caught in the middle."}
---
Gumroad uses Redis for background jobs, rate limits, push notifications and feature flags. The clusters had been sized for older workloads and nobody had looked at them for a while.

{% include cs/bars.html chart=page.chart %}

## Why the engine was the easy part

Valkey speaks the same protocol as Redis, so the app needed no changes. AWS prices it about 20% lower. If I'd stopped there, we would still have been renting far too much memory.

{% include cs/flow.html flow=page.flow %}

Average memory use looked tiny. It was also misleading, because a job queue needs room for its worst day. If workers stall, jobs pile up in memory, and a full Redis refuses new ones. I looked at five past backlogs and picked a node size that would have absorbed four of them. I then added two alarms, one for half-full memory and one for fast growth, so there is time to react to the fifth.

I tested the growth alarm against 45 days of history. At the chosen threshold it fired once, at the start of a real backlog.

## Moving production

{% include cs/timeline.html timeline=page.timeline %}

A failover is short, but short isn't zero. I wrote the reconciliation scripts before starting, because some work was likely to be caught in the middle. The first cluster also showed that DNS can keep pointing at the old node after a failover, so checking roles first became part of the routine.

## Result

The bill for the production clusters fell from about $3,250 to $1,040 a month. The engine discount explains only part of that. Sizing and reservations did the rest.
