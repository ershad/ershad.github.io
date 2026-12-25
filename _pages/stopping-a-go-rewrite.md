---
layout: case-study
study: gostop
title: "Stopping a Go rewrite that worked"
lede: "After one endpoint did well in Go, I moved more of them. They matched Rails, and I removed them anyway."
description: "Why I stopped and removed a Go service that was correctly serving production traffic at Gumroad."
permalink: /case-studies/stopping-a-go-rewrite/
facts:
  - {v: "4", k: "routes moved to Go at 100% of traffic"}
  - {v: "8,046 of 8,046", k: "product pages matched Rails"}
  - {v: "2 weeks", k: "from first deploy to removal"}
chart:
  title: "Requests the Go service handled in its last 24 hours"
  rows:
    - {k: "robots.txt", v: "2.78M", w: 100}
    - {k: "License checks", v: "1.66M", w: 59.7}
    - {k: "Media locations", v: "0.94M", w: 33.8}
    - {k: "Product pages", d: "5% of traffic", v: "0.20M", w: 7.2}
    - {k: "PayPal webhooks", v: "2,800", w: 0.1}
flow:
  title: "Two endpoints that looked alike"
  lanes:
    - label: "The email webhook: worth moving"
      steps:
        - {t: "Its own servers", d: "12 of them"}
        - {t: "Move to Go", tone: new}
        - {t: "3 small servers", d: "The old fleet is gone"}
    - label: "Everything else: not worth it"
      steps:
        - {t: "Shared web servers", d: "Sized for sudden bursts"}
        - {t: "Move to Go"}
        - {t: "Same web servers", d: "Plus a second codebase", tone: bad}
---
Moving [one email webhook to Go](/case-studies/go-webhook-receiver/) had cut its cost by 86%. The obvious next question was how much more of the Rails app could go the same way.

I built a Go service and moved routes one at a time, comparing its answers with Rails before raising the traffic. License checks, PayPal webhooks, media locations and `robots.txt` reached 100%. Product pages reached 5%, after 8,046 out of 8,046 sampled pages matched.

{% include cs/bars.html chart=page.chart %}

## What the matching results didn't show

The new code was correct. To get there it had to copy a lot of Rails' behaviour, including sessions, parameter parsing, error pages, time zones and the exact way Ruby writes JSON. All of that now existed twice. Every later change to those routes would have to be made in both places, by people who mostly write Ruby.

The savings weren't there either.

{% include cs/flow.html flow=page.flow %}

The webhook had its own fleet, so making it efficient removed servers. These routes shared the main web servers, and that fleet's minimum size is set by sudden bursts. Handing everything back added about 15% more requests to it, which it had room for.

It also added a moving part to every deploy. The Go service had to know which group of Rails servers was shutting down before passing a request on. I handled that, but we hadn't needed to before.

## Taking it out properly

On November 15 I sent every route back to Rails. The code and servers stayed for a short time in case we needed to reverse. Then I deleted 352 files, the build steps, the alarms and the fleet. The last version is tagged in Git.

The email webhook receiver stayed in Go, because the reason for it still holds.

## What I took from it

The question to ask first is which servers would disappear. If a rewrite removes no machines and fixes no problem users have, what you get is a second codebase to maintain.

Two weeks was a reasonable price for the answer. Keeping it because it already worked would have cost far more.
