---
layout: case-study
study: cache
title: "Why the same file missed the cache on every storefront"
lede: "Thousands of sellers use their own domain. The CDN was keeping a separate copy of every static file for each one."
description: "Removing Origin from Gumroad's CloudFront cache key raised the static asset hit rate from 5% to 95% and retired a Worker that ran 139 million times a day."
permalink: /case-studies/cdn-cache-keys/
facts:
  - {v: "5% → 95%", k: "static asset cache hit rate"}
  - {v: "~$11K", k: "saved or avoided a year"}
  - {v: "139M", k: "edge function runs a day, no longer needed"}
flow:
  title: "Two storefronts asking for the same file"
  lanes:
    - label: "Before: the cache key was path + Origin"
      steps:
        - {t: "Two storefronts", d: "Each on its own domain"}
        - {t: "Edge function", d: "Runs on every request to add headers", tone: bad}
        - {t: "CloudFront", d: "A separate copy per domain", tone: bad}
        - {t: "S3", d: "Fetched again for each domain"}
    - label: "After: the cache key is the path"
      steps:
        - {t: "Two storefronts", d: "Each on its own domain"}
        - {t: "Header rule", d: "Static setting, no code to run", tone: new}
        - {t: "CloudFront", d: "One shared copy", tone: new}
        - {t: "S3", d: "Fetched once"}
hit:
  title: "Static asset cache hit rate"
  rows:
    - {k: "Before", v: "5%", w: 5, tone: before}
    - {k: "After", v: "95%", w: 95}
runs:
  title: "Edge function runs a month"
  rows:
    - {k: "Before", v: "4.6 billion", w: 100, tone: before}
    - {k: "After", v: "113 million", w: 2.5}
  note: "The contract includes 3 billion a month. What's left is other Workers."
---
In one hour, our asset CDN handled 978,000 requests for about 3,200 distinct files. That should be nearly all cache hits. Most were misses, and those misses made up most of the S3 read requests in our AWS account.

## Following one file

{% include cs/flow.html flow=page.flow %}

Browsers send an `Origin` header when a page loads a font or script from another domain. CloudFront had been told to include that header in its cache key. To the CDN, the same file requested from two seller domains was two different files.

The setting was there for a reason. S3 only adds cross-origin permission headers when it sees an `Origin`. An edge function had later been added to repair those headers, and it ran on every request, about 139 million times a day.

## Separating the file from its permissions

The file is the same for everyone, and so are its permissions. I removed `Origin` from the cache key and set the permission headers with a static rule at Cloudflare. A rule behaves the same on a hit or a miss and has no usage charge.

This is only safe for shared, public files. If a response changed depending on who asked, this cache key would serve the wrong one.

{% include cs/bars.html chart=page.hit %}

{% include cs/bars.html chart=page.runs %}

## Result

Out of 100 requests, about 95 used to miss. Now about five do. Part of the $11,000 is a lower AWS bill. The larger part is Cloudflare usage above our contract that hadn't been billed yet.
