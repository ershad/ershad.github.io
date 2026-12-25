---
layout: case-study
study: previews
title: "Giving preview apps and old images an expiry date"
lede: "Every branch got its own copy of Gumroad. Nothing ever took one away."
description: "Parking idle preview environments and cleaning up container images at Gumroad: preview hosts from about 85 to 5–9, registry cost down 85%."
permalink: /case-studies/preview-environments/
facts:
  - {v: "85 → 5–9", k: "preview hosts after parking"}
  - {v: "~$1,580", k: "saved a month on previews"}
  - {v: "−85%", k: "container registry cost, in a day"}
flow:
  title: "The life of a preview app"
  lanes:
    - steps:
        - {t: "Push a branch", d: "A preview app starts"}
        - {t: "Work stops", d: "14 idle days, or the pull request closes"}
        - {t: "Parked", d: "Server released, database kept", tone: new}
        - {t: "Push again", d: "It wakes with its data"}
        - {t: "Branch deleted", d: "Everything is removed"}
hosts:
  title: "Servers running preview apps"
  rows:
    - {k: "Before", v: "about 85", w: 100, tone: before}
    - {k: "After parking", v: "5–9", w: 10.6}
  note: "Early October 2026. The bar shows the top of the range."
ecr:
  title: "Container registry, dollars a day"
  rows:
    - {k: "September 24", v: "$29.18", w: 100, tone: before}
    - {k: "September 26–30", v: "$4.44", w: 15.2}
---
Each branch of the Gumroad codebase gets a working preview with its own database. They're useful for reviews, and most branches go quiet long before anyone deletes them. We were running about 85 servers for previews, mostly for finished or abandoned work.

## Parking instead of deleting

Deleting old previews would have been simpler. But someone returning to a branch after three weeks would lose the test data they'd set up. Servers cost real money and a small idle database costs very little, so I separated the two.

{% include cs/flow.html flow=page.flow %}

If the job can't read the list of branches, it parks nothing on that run. A cleanup script should do less when it's unsure.

{% include cs/bars.html chart=page.hosts %}

By December active development had brought the count back to 32. Of those, 15 belonged to closed pull requests or to branches that only stored screenshots. I taught the job to park those straight away too, which was worth about another $460 a month.

## Seven thousand forgotten images

Every build also stores a container image. A cleanup job existed, but it had deleted nothing since a repository was renamed. It never reported a failure. About 7,000 images had piled up.

{% include cs/bars.html chart=page.ecr %}

## Recent isn't the same as in use

My rewritten cleanup kept the images from recent deploys. One group of workers wasn't part of the normal deploy and was still running an older image. The cleanup deleted it, and those workers couldn't restart until we rolled them forward.

The cleanup now asks the scheduler which images are in use and keeps all of them. If it can't get an answer, it deletes nothing.
