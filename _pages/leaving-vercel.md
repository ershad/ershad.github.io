---
layout: case-study
study: vercel
title: "Moving every live site off Vercel, Neon and Supabase"
lede: "Years of experiments had left 63 projects across three platforms. The hard part was knowing what was still alive."
description: "Consolidating 63 Vercel projects and the Neon and Supabase databases behind them onto Cloudflare Workers, D1, R2 and KV."
permalink: /case-studies/leaving-vercel/
facts:
  - {v: "63 → 0", k: "Vercel projects"}
  - {v: "11", k: "live sites moved to Cloudflare Workers"}
  - {v: "~$630", k: "saved a month"}
flow:
  title: "What happened to each project"
  lanes:
    - label: "Still used"
      steps:
        - {t: "Back up to S3", d: "Row counts checked"}
        - {t: "Move the data", d: "D1, R2 and KV", tone: new}
        - {t: "Move the site", d: "Cloudflare Workers", tone: new}
        - {t: "Verify, then delete", d: "Compared with the backup"}
    - label: "No longer used"
      steps:
        - {t: "Back up to S3", d: "Code and data"}
        - {t: "Redirect old links", d: "Where people still visit", tone: new}
        - {t: "Delete"}
chart:
  title: "Monthly cost of the three platforms"
  rows:
    - {k: "Supabase", d: "October invoice", v: "$517", w: 100, tone: before}
    - {k: "Vercel usage and a seat", v: "$70", w: 13.5, tone: before}
    - {k: "Neon", v: "$46", w: 8.9, tone: before}
  note: "All three are now $0. Vercel's base plan, $80 a month, was still due to end when this was written."
---
Gumroad's parent company tries a lot of ideas. Each new one tended to get its own Vercel project, and often its own database. By November there were 63 projects. Only a few had real visitors, and nobody had a full list of what depended on what.

{% include cs/flow.html flow=page.flow %}

I ranked the projects by traffic and paying users. Eleven sites were worth moving. The rest were prototypes or idle, and I archived them before deleting anything.

I also priced a move to our own servers. It would have cost up to $35 a month more than staying, once the unused projects were gone. Cloudflare Workers suited small sites that are quiet most of the day.

## A product that had ended but whose links hadn't

One retired product, gum.new, had fallen to about 100 new pages a month. Sellers had shared its links widely, though, and they still brought about 11,000 visitors. I replaced the whole app with one small Worker that redirects 161,000 old links. Of those, 122,000 go straight to the live product.

{% include cs/bars.html chart=page.chart %}

## What the inventory missed

A list of settings doesn't show everything that depends on a database or a domain. One internal site kept its tables in another app's database. Another app's domain was still being resolved through Vercel's old DNS records after its project had gone.

The backups covered the first, and moving the records fixed the second. A safer order is to turn a database off for a few days before deleting it. Anything still connected then fails while it can be switched back on.
