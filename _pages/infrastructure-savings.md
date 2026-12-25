---
layout: case-study
study: savings
title: "Where up to $320K a year of infrastructure savings came from"
lede: "Between September and December 2026 I worked through Gumroad's infrastructure bill line by line. Most of the money was going to things nobody had chosen to pay for."
description: "How up to $320K a year came off Gumroad's infrastructure costs in four months, change by change, and what didn't pay off."
permalink: /case-studies/infrastructure-savings/
facts:
  - {v: "Up to $320K", k: "a year off running costs"}
  - {v: "−31%", k: "AWS bill per 30 days, September to late November"}
  - {v: "4 months", k: "September to December 2026, part-time"}
chart:
  title: "The largest recurring savings, dollars a month"
  rows:
    - {k: "AI agent model routing", d: "At early December volume", v: "$4,900", w: 100}
    - {k: "MySQL Extended Support", d: "Upgrade to 8.4", v: "$3,500", w: 71.4}
    - {k: "Redis to Valkey", d: "Resized and reserved", v: "$2,230", w: 45.5}
    - {k: "Idle preview apps", v: "$1,580", w: 32.2}
    - {k: "Search reservations", v: "$1,410", w: 28.8}
    - {k: "Log cluster", d: "Less data, fewer nodes", v: "$1,290", w: 26.3}
    - {k: "Email webhooks in Go", v: "$1,190", w: 24.3}
    - {k: "Compute Savings Plan", v: "$880", w: 18}
    - {k: "Transcoder downloads", v: "$860", w: 17.6}
    - {k: "Idle CI and staging Redis", v: "$855", w: 17.4}
    - {k: "Product-file storage", v: "$760", w: 15.5}
    - {k: "Sidekiq autoscaling", v: "$760", w: 15.5}
    - {k: "Old container images", v: "$720", w: 14.7}
    - {k: "Unused databases", d: "Supabase", v: "$517", w: 10.6}
  note: "Upper end of each estimate, measured from AWS Cost Explorer, provider invoices and price lists. Smaller items aren't shown, so the bars don't add up to the total."
flow:
  title: "How I handled each line on the bill"
  lanes:
    - steps:
        - {t: "Measure", d: "Daily cost and real usage, not the invoice total"}
        - {t: "Explain", d: "Find the code or setting that causes it"}
        - {t: "Change", d: "Smallest fix, with a way back", tone: new}
        - {t: "Re-measure", d: "Daily cost before and after"}
        - {t: "Commit", d: "Reserve only what is left"}
---
Gumroad serves more than 7 billion requests a month. Its infrastructure had grown for years, and the bill had grown with it. I wanted to bring it down without making the product slower or the on-call work harder.

{% include cs/flow.html flow=page.flow %}

The order matters. A one-year reservation on an oversized cluster locks in the waste, so I resized first and bought commitments last. When I started, some existing reservations were for instance types we no longer ran. They had been covering nothing.

{% include cs/bars.html chart=page.chart %}

## What the waste had in common

- **Fees that arrive on their own.** AWS charges extra to run a database version past its support date. That one fee cost about $3,500 a month.
- **Temporary things with no end date.** Preview apps, container images and snapshots stayed until someone remembered them.
- **Autoscaling on the wrong signal.** Workers launched on short spikes and were shut down while still booting.
- **Polling instead of asking.** A fleet copied every certificate it might need, every 10 seconds.
- **Paying for data to leave AWS.** Uncompressed responses to our own CDN and direct S3 downloads were both billed as internet traffic.

Several fixes also made things faster. Background jobs started sooner on fewer machines, and new custom domains began working on their first request.

## What I decided against

Measuring also stopped changes that sounded like savings:

- Moving file storage to another provider would have cost more than twice as much as S3 for our access pattern.
- MySQL protocol compression made large reads 68–83% smaller but slowed every small one. That added 15–40 ms to a page, so I didn't ship it.
- Halving the size of the Sidekiq Redis would have removed the headroom that had absorbed past queue backlogs.

## How the total is counted

The $320K is a yearly run rate, not cash saved in 2026. It takes the upper end of each estimate and is net of the capacity I added, such as more web servers and database throughput.

Three parts of it could move. About $12,000 depends on file cleanups that finish in early 2027. Another $12,000 comes from returning a worker fleet to its normal size after an import. The AI agent figure uses early December's volume, and at the lower volume later that month it would be about $29,000 a year less.

Leaving all three out gives about $270,000. The 31% fall in the AWS bill is a separate check from Cost Explorer. Traffic also affects that figure.
