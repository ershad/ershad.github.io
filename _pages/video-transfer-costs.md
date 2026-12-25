---
layout: case-study
study: video
title: "Changing how the transcoder fetched videos from S3"
lede: "Our video transcoder ran outside AWS, so every source video it downloaded was billed as internet traffic."
description: "Routing a Hetzner video transcoder's S3 downloads through signed CloudFront URLs cut about $860 a month of egress at Gumroad."
permalink: /case-studies/video-transfer-costs/
facts:
  - {v: "~$860", k: "saved a month"}
  - {v: "$25.60 → $2.40", k: "S3 internet egress a day"}
  - {v: "1", k: "new field in the request"}
flow:
  title: "The same video by a cheaper route"
  lanes:
    - label: "Before"
      steps:
        - {t: "S3", d: "Source video"}
        - {t: "Public internet", d: "Billed at the S3 egress rate", tone: bad}
        - {t: "Transcoder on Hetzner"}
    - label: "After"
      steps:
        - {t: "S3", d: "Source video"}
        - {t: "CloudFront", d: "No transfer fee from S3", tone: new}
        - {t: "Signed link", d: "Lower rate, expires in 24 hours", tone: new}
        - {t: "Transcoder on Hetzner"}
chart:
  title: "S3 internet egress, dollars a day"
  rows:
    - {k: "Direct from S3", v: "$25.60", w: 100, tone: before}
    - {k: "Through CloudFront", v: "$2.40", w: 9.4}
  note: "The remaining S3 egress comes from other uses. The $860 also accounts for what the CloudFront route costs."
---
Creators upload video in many formats, and a transcoder turns it into something every device can stream. Ours runs on a dedicated server at Hetzner because the same work costs much less there. But S3 charges for every gigabyte that leaves AWS. In September those downloads cost $935.

{% include cs/flow.html flow=page.flow %}

AWS doesn't charge for transfer from S3 to CloudFront. CloudFront charges for the second leg, but at our negotiated rate that is far less than S3's.

## Rolling it out without coordinating two systems

The Rails app tells the transcoder what to convert. I added one optional field to that request, a signed CloudFront link. The original S3 reference stayed.

An older transcoder ignores the new field, and a newer one uses it when it's there. Either side could be deployed first. A feature flag sent the link for 10% of videos, then all of them, and turning it off was the whole rollback plan.

Two details took some thought:

- **The link lasts 24 hours.** After that a retry is sent elsewhere, so a longer link would never be used. Each retry gets a new one.
- **It skips our main file domain.** Source videos are read once. Sending them through the customer-facing cache would push out files people download often.

{% include cs/bars.html chart=page.chart %}

## Result

The charge fell the day the flag reached 100%, saving about $860 a month against September. The numbers depend on your transfer rates, so check those first. The question works anywhere: which of my servers read from S3 over the internet?
