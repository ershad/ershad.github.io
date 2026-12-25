---
layout: case-study
study: deploys
title: "Finding the connection limits behind error bursts"
lede: "During deploys and traffic waves, nginx could run out of connections while the servers behind it had little to do."
description: "Three connection limits between the load balancer, nginx and Puma at Gumroad, and how each one was found and raised."
permalink: /case-studies/deployment-reliability/
facts:
  - {v: "1,024 → 8,192", k: "nginx connections per worker"}
  - {v: "60 → 2 s", k: "wait before giving up on a full queue"}
  - {v: "1,024 → 4,096", k: "requests Puma can hold in line"}
flow:
  title: "Three queues in a row, each with its own limit"
  lanes:
    - label: "Before"
      steps:
        - {t: "Load balancer", d: "Opens many connections at once"}
        - {t: "nginx: 1,024 slots", d: "Filled by idle connections", tone: bad}
        - {t: "Up to 60 s wait", d: "Holds a slot the whole time", tone: bad}
        - {t: "Puma queue: 1,024", d: "Overflows next", tone: bad}
    - label: "After"
      steps:
        - {t: "Load balancer", d: "Opens many connections at once"}
        - {t: "nginx: 8,192 slots", d: "Connections to Puma are reused", tone: new}
        - {t: "2 s wait", d: "The slot is freed quickly", tone: new}
        - {t: "Puma queue: 4,096", d: "Room for a short burst", tone: new}
timeline:
  title: "One limit at a time, September 2026"
  rows:
    - {w: "Sep 7", t: "Raise the nginx limit eightfold and reuse connections to Rails."}
    - {w: "Sep 8", t: "Give up on a full queue after 2 seconds, deepen it, and raise the minimum number of servers."}
    - {w: "Sep 10", t: "Spread large email sends over four hours instead of releasing them all at midnight."}
    - {w: "Sep 15", t: "Find that Rails had been ignoring the deeper queue setting. Start Puma directly so it applies."}
hold:
  title: "Time a stuck request held a connection slot, seconds"
  rows:
    - {k: "Before", v: "60.1", w: 100, tone: before}
    - {k: "After", v: "2.0", w: 3.3}
  note: "Measured in a test with Puma's queue held full, using the production nginx configuration."
---
Short bursts of errors sometimes appeared when traffic moved quickly between groups of servers. They affected unrelated pages at the same time. One theory was that large email sends were overwhelming the site, and a fix to slow them down was already written.

## Why the email theory didn't hold

- The endpoint that receives email events was answering in 3.5 ms.
- A larger wave of email events caused no errors at all.
- A deploy had produced the same log message with email traffic at its normal level.

The message was `1024 worker_connections are not enough`.

The load balancer had opened many connections to one group of servers. Each took up a slot in nginx whether or not it was doing anything. When the slots ran out, nginx turned away every page, while Rails behind it had almost nothing to do. A deploy moves traffic between groups of servers, so it could trigger the same thing.

{% include cs/flow.html flow=page.flow %}

## Fixing one limit exposed the next

{% include cs/timeline.html timeline=page.timeline %}

With nginx fixed, the pressure moved to Puma, the Rails server. When its queue was full, nginx waited up to 60 seconds for a place. A few seconds of overload could go on causing trouble for a minute. That connection normally takes about a millisecond, so two seconds is generous.

{% include cs/bars.html chart=page.hold %}

The last step was easy to miss. I'd set Puma's queue to 4,096, but the way we started Rails replaced that setting with the default. It looked right in the code and wasn't true on the servers. The limit that counts is the one on the running machine.

I closed the proposal to slow down email. It would have stretched a six-minute send to 24 minutes and left the real limit in place.

## Result

Each limit now has room for a sudden shift in traffic, and a full queue clears in seconds. Bigger queues only buy time, though. They don't add capacity, so the minimum number of servers went up as well.
