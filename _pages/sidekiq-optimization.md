---
layout: case-study
study: workers
title: "Cutting Sidekiq costs while jobs started sooner"
lede: "The autoscaler reacted to every spike. Servers were launched for work that had finished before they booted."
description: "Fixing Sidekiq autoscaling at Gumroad: p99 queue wait from 74 to 19 seconds with 69% fewer worker host-hours."
permalink: /case-studies/sidekiq-optimization/
facts:
  - {v: "74 → 19 s", k: "p99 wait on the default queue"}
  - {v: "−69%", k: "billed worker host-hours"}
  - {v: "2×", k: "average CPU use per host, now 32%"}
wait:
  title: "Queue wait at the 99th percentile, seconds"
  rows:
    - {k: "Default queue, before", v: "74 s", w: 100, tone: before}
    - {k: "Default queue, after", v: "19 s", w: 25.7}
    - {k: "Critical queue, before", v: "18 s", w: 24.3, tone: before}
    - {k: "Critical queue, after", v: "8 s", w: 10.8}
hours:
  title: "Billed worker host-hours a day"
  rows:
    - {k: "Before", v: "239", w: 100, tone: before}
    - {k: "After", v: "74", w: 31}
flow:
  title: "What a one-minute burst of jobs did"
  lanes:
    - label: "Before: copy the queue every 10 seconds"
      steps:
        - {t: "Burst arrives"}
        - {t: "Launch hosts", d: "About 4 minutes to boot"}
        - {t: "Queue is already empty"}
        - {t: "Shut them down", d: "Many before doing any work", tone: bad}
    - label: "After: wait for a sustained backlog"
      steps:
        - {t: "Burst arrives"}
        - {t: "Two processes per host", d: "Existing hosts absorb it", tone: new}
        - {t: "Still busy after 3 minutes?", d: "Add hosts, sized to the backlog", tone: new}
        - {t: "Quiet for 15 minutes?", d: "Remove hosts", tone: new}
---
Background jobs at Gumroad send receipts, stamp PDFs and update statistics. I wanted to spend less on them without making creators wait. An average would have hidden the slowest jobs, so I tracked the 99th percentile next to the cost.

## Paying for servers that never worked

The autoscaler checked the queue every 10 seconds and set the number of servers to match. In 17 hours it launched 493 of them. Half lived for seven minutes or less. About 45% of the time we paid for went on booting or shutting down.

{% include cs/flow.html flow=page.flow %}

I replaced it with a rule that compares the backlog to the capacity already on its way. It adds servers after three busy minutes and removes them after fifteen quiet ones. Before shipping it, I replayed a week of real queue data through the new rule.

I also ran two Sidekiq processes on each host. A Ruby process mostly uses one CPU core, so half of each machine had been idle.

## The shutdown problem

Two processes per host broke something quietly. When a server is retired, a script tells Sidekiq to stop taking jobs and waits for the current ones to finish. It found the process by hostname. Each process now ran in its own container with its own hostname, so the script saw only one. The other would have kept working until the machine disappeared under it.

I labelled every process with the ID of its server, and the script now drains all of them. I shipped that before turning on the second process.

{% include cs/bars.html chart=page.wait %}

{% include cs/bars.html chart=page.hours %}

## Result

Jobs start sooner on about a third of the host-hours, and worker costs fell by 69%. The best part of the fix was slowing the autoscaler down.
