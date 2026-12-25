---
layout: case-study
study: webhook
title: "Moving one busy email webhook from Rails to Go"
lede: "An endpoint that checks a signature and queues a job was running our whole Rails application on 12 servers."
description: "Replacing a Rails webhook fleet with a small Go receiver at Gumroad: 12 servers to 3 smaller ones, 86% cheaper, same job payload."
permalink: /case-studies/go-webhook-receiver/
facts:
  - {v: "−86%", k: "cost of the webhook servers"}
  - {v: "1.6 GB → 11 MB", k: "memory used per host"}
  - {v: "446K", k: "requests in 3 minutes on 3 hosts, no errors"}
flow:
  title: "Only the receiver changed"
  lanes:
    - label: "Before"
      steps:
        - {t: "Resend", d: "Sends an event per email"}
        - {t: "nginx"}
        - {t: "Full Rails app", d: "12 servers, 1.6 GB each", tone: bad}
        - {t: "Sidekiq job", d: "Updates email stats"}
    - label: "After"
      steps:
        - {t: "Resend", d: "Sends an event per email"}
        - {t: "nginx"}
        - {t: "Go receiver", d: "3 smaller servers, 11 MB each", tone: new}
        - {t: "Sidekiq job", d: "Same payload, same worker"}
cost:
  title: "Webhook servers, dollars a month"
  rows:
    - {k: "Rails", d: "12 × c6a.xlarge", v: "$1,380", w: 100, tone: before}
    - {k: "Go", d: "3 × c6a.large", v: "$186", w: 13.5}
bench:
  title: "Requests a second on 2 CPUs"
  rows:
    - {k: "Ruby (Rack)", v: "11,700", w: 28.5, tone: before}
    - {k: "Go", v: "41,000", w: 100}
  note: "Synthetic benchmark of the same work. Production needs far less than either."
---
When a creator emails their audience, our email provider reports back on every message: delivered, opened, clicked. A send to 400,000 people becomes about a million small requests within minutes.

Each one needs very little. Check the signature, decide whether the event matters, and put a job on a queue. Rails could do it in a few milliseconds, but each server had to hold the entire application in memory. Memory was setting the size of the fleet.

{% include cs/flow.html flow=page.flow %}

## Keeping the change small

I left everything after the queue alone. The Go service writes exactly the job that Sidekiq already understands, so the worker and the statistics code didn't change.

Where the receiver can't decide whether an event matters, it queues it. An extra job costs almost nothing. A dropped one would make a creator's numbers wrong.

If Redis is unavailable, the receiver returns an error. The email provider then retries, so its retry queue becomes our buffer.

## Proving it behaved the same

I sent 54 signed webhooks through both versions and compared the results. They covered every event type, odd encodings and malformed bodies. In 53 cases the outcome and the job were identical. The last was an untracked event with an invalid date, which the provider never sends. Rails drops it, while Go queues a job that does nothing.

I first ran Go on the same servers as Rails, one availability zone at a time, and saved no money at all. Only when every zone was stable did I shrink the fleet. Rails stayed in place as the way back.

{% include cs/bars.html chart=page.cost %}

{% include cs/bars.html chart=page.bench %}

## Result

The service costs 86% less, which is about $14,000 a year. The first large send after the change brought 446,000 requests in about three minutes and no errors.

I looked for other endpoints that deserved the same treatment. What happened when I went further is [a separate story](/case-studies/stopping-a-go-rewrite/).
