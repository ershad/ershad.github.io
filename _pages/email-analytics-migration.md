---
layout: case-study
study: analytics
title: "Moving email analytics without changing what a click means"
lede: "We moved 970 million records from MongoDB to DynamoDB. The obvious way to check the migration would have called a correct one broken."
description: "Migrating 970 million email analytics records from MongoDB to DynamoDB at Gumroad: 861 ms to 7.3 ms lookups and 85% lower cost."
permalink: /case-studies/email-analytics-migration/
facts:
  - {v: "970M", k: "items migrated, zero mismatches"}
  - {v: "861 → 7.3 ms", k: "to look up an email's statistics"}
  - {v: "−85%", k: "monthly database cost"}
speed:
  title: "Time to look up email statistics"
  rows:
    - {k: "MongoDB", v: "861 ms", w: 100, tone: before}
    - {k: "DynamoDB", v: "7.3 ms", w: 0.85}
cost:
  title: "Database cost, dollars a month"
  rows:
    - {k: "MongoDB", v: "$1,378", w: 100, tone: before}
    - {k: "DynamoDB", v: "$207", w: 15}
flow:
  title: "Moving a live system in five steps"
  lanes:
    - steps:
        - {t: "Write to both", d: "MongoDB stays the source of truth"}
        - {t: "Pilot one seller", d: "The whole process on a small scale"}
        - {t: "Backfill", d: "970M items"}
        - {t: "Compare", d: "Distinct clicks, not rows", tone: new}
        - {t: "Switch reads", d: "Then retire MongoDB"}
---
When creators email their audience, they want to know who opened it and which links were clicked. Those events lived in MongoDB, the only thing we still ran it for. Loading the statistics for one email took 861 ms.

## Designing for the one question we ask

The statistics page counted events each time someone opened it. In DynamoDB I put everything about an email in one place and kept a running total beside it. Showing the page now means reading one small record.

| Record | What it holds |
|---|---|
| `SUMMARY` | Total opens and clicks for the email |
| `OPEN#recipient` | One per person who opened it |
| `CLICK#recipient#url` | One per person and link |
| `URL#url` | Total clicks for one link |

Repeated clicks land on the same record, so they can't be counted twice.

{% include cs/flow.html flow=page.flow %}

## The check that would have been wrong

The pilot turned up something odd. On large sends, 20–30% of MongoDB's click records were exact duplicates. The rule meant to prevent them had been declared in the code but never created in the production database.

DynamoDB removes duplicates by design, so its counts would be lower and correct. A plain row count would have flagged almost every large email as a failure. Real problems would have been lost among them.

I compared distinct pairs of recipient and link instead. By that measure, all 970 million items matched.

{% include cs/bars.html chart=page.speed %}

{% include cs/bars.html chart=page.cost %}

## Tuning it under load

Very large sends can update the same totals so quickly that DynamoDB pushes back. I changed the code to wait a moment and try again when that happens, and replayed the jobs that had been turned away. One record that everyone updates is fast to read, but it becomes the bottleneck when everyone writes at once. That is the case to load-test before a move like this.

## Result

Lookups are 99% faster, and the monthly cost fell from $1,378 to $207. We also have one less database to patch, back up and understand.
