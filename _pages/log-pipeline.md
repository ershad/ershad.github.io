---
layout: case-study
study: logs
title: "Halving log volume, then shrinking the cluster behind it"
lede: "About half of our log data was the full text of search requests and responses. A default setting in a library was writing them."
description: "One logging change cut Gumroad's daily log volume by 58%, which let the OpenSearch cluster shrink and saved about $1,290 a month."
permalink: /case-studies/log-pipeline/
facts:
  - {v: "−58%", k: "log data stored a day"}
  - {v: "~$1,290", k: "saved a month"}
  - {v: "6 → 4", k: "data nodes"}
volume:
  title: "Daily log index, GB including its replica"
  rows:
    - {k: "October 17–29", v: "290 GB", w: 100, tone: before}
    - {k: "October 31 on", v: "122 GB", w: 42.1}
savings:
  title: "Where the monthly saving came from"
  rows:
    - {k: "First disk shrink", v: "$560", w: 100}
    - {k: "Second disk shrink", v: "$312", w: 55.7}
    - {k: "Six nodes to four", v: "$244", w: 43.6}
    - {k: "One-year reservation", v: "$171", w: 30.5}
flow:
  title: "What one search wrote to the logs"
  lanes:
    - label: "Before"
      steps:
        - {t: "Search request"}
        - {t: "Summary line", d: "Index, status, time"}
        - {t: "Full request body", tone: bad}
        - {t: "Full response body", d: "Tens of KB, split across lines", tone: bad}
    - label: "After"
      steps:
        - {t: "Search request"}
        - {t: "Summary line", d: "Index, status, time", tone: new}
timeline:
  title: "Shrinking in steps as old logs expired"
  rows:
    - {w: "Oct 16", t: "Production logs move from Elasticsearch 6.7 to OpenSearch 3.7."}
    - {w: "Oct 30", t: "The quieter logging is deployed."}
    - {w: "Nov 2", t: "Disks go from 2,048 to 1,280 GB on each of six nodes."}
    - {w: "Nov 10", t: "Six nodes become four, with disks temporarily at 1,920 GB to hold the older, larger logs."}
    - {w: "Nov 22", t: "Disks return to 1,280 GB as those logs age out. The four nodes are then reserved for a year."}
---
Our production logs lived on Elasticsearch 6.7, a version old enough to carry an extra support fee. Moving to OpenSearch 3.7 was overdue. Once it was done, I looked at what we were storing.

## Reading the logs about the logs

{% include cs/flow.html flow=page.flow %}

The search client's logging option writes at debug level unless told otherwise. So each search logged its whole request and response. A response can be tens of kilobytes, and Docker splits long lines into several more.

The change was to log at info level. The summary still shows which index was searched, the status and the time. I also stopped writing backtraces for ordinary 404s, because the request line already records them.

There is a cost. Full search bodies can no longer be looked up after the fact in production. Developers can still turn them on locally.

{% include cs/bars.html chart=page.volume %}

## Turning less data into a smaller bill

Writing less doesn't save money by itself, because a cluster costs the same half empty. We keep logs for 25 days, so the old, larger days had to expire before all the space was free.

{% include cs/timeline.html timeline=page.timeline %}

The nodes had averaged 15–22% CPU and refused no writes, so disk was the real limit. The disk grew in the middle step so that four nodes could hold what six had. The cluster stayed healthy throughout.

{% include cs/bars.html chart=page.savings %}

## Result

The log cluster costs about $1,290 a month less than it did on November 1. The code change behind it was a few lines.
