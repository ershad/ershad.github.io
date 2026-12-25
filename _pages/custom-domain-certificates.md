---
layout: case-study
study: domains
title: "Loading certificates on demand for sellers’ own domains"
lede: "Ten servers copied tens of thousands of certificates every ten seconds, in case someone visited."
description: "Replacing a certificate sync loop with on-demand loading at Gumroad: 10 servers to 4, and new domains that work on the first request."
permalink: /case-studies/custom-domain-certificates/
facts:
  - {v: "10 → 4", k: "servers, each one smaller"}
  - {v: "51–83 ms", k: "to load a new certificate"}
  - {v: "~$490", k: "saved a month"}
flow:
  title: "How a server gets a certificate"
  lanes:
    - label: "Before: copy everything, always"
      steps:
        - {t: "Every 10 seconds"}
        - {t: "Compare 70,000 files", d: "About 30% of each server's CPU", tone: bad}
        - {t: "Hope it finishes", d: "It could hang without an error", tone: bad}
        - {t: "Visitor arrives", d: "A new certificate may be missing"}
    - label: "After: ask when needed"
      steps:
        - {t: "Visitor arrives"}
        - {t: "Already in memory?", d: "Serve it"}
        - {t: "If not, fetch one", d: "51–83 ms, then remember it", tone: new}
        - {t: "Re-check later", d: "In the background, for renewals", tone: new}
cpu:
  title: "CPU used by each task on a server"
  rows:
    - {k: "Copying certificates", v: "~30%", w: 100, tone: before}
    - {k: "Serving visitors", v: "~1%", w: 3.3}
---
Sellers can run their Gumroad store on their own domain. Each domain needs its own TLS certificate, and a small fleet of servers handles that traffic. The certificates are stored in S3.

{% include cs/bars.html chart=page.cpu %}

The servers spent about thirty times more effort copying certificates than serving visitors. The fleet's size had been decided by the copying.

It was also unreliable. The copy had no time limit and sometimes hung. That server then stopped seeing new and renewed certificates. The existing workaround was to replace every server once an hour.

## Asking for one certificate

{% include cs/flow.html flow=page.flow %}

When a visitor connects, the server looks in its own memory first. If the certificate isn't there, a small helper fetches that one file. The details were in the failure cases:

- **Unknown names are remembered for a minute.** Otherwise anyone could send made-up domains and have us look up each one.
- **A certificate and key are checked as a pair.** If they don't match, nothing is saved and the current one stays.
- **Fetching has a three-second limit.** A slow answer from S3 can't hold a visitor's connection open.
- **Changes roll out one server at a time.** Before, an update restarted all ten together.

## Fewer servers, and less pointless work

With the copying gone, four small servers were enough. Each is now replaced once a day.

I then looked at the job that requests new certificates. It ran 895,000 times a day, and 99.7% of those runs were for domains that no longer pointed at us. It was meant to wait longer after each failure, but it kept that note in a cache that every deploy cleared. The note now survives deploys, which should cut the runs by about three quarters.

## Result

A new domain works on its very first request. Before, it could wait for the next hourly replacement. The fleet costs about $490 a month less.
