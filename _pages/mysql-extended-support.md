---
layout: case-study
study: mysql
title: "Removing a $3,200 monthly MySQL support charge"
lede: "MySQL 8.0 left standard support and AWS began charging by the vCPU-hour. The upgrade removed the fee, and the switchover taught us something the documentation didn't."
description: "Upgrading Gumroad's production MySQL from 8.0 to 8.4 with RDS Blue/Green, removing about $39,000 a year in Extended Support fees."
permalink: /case-studies/mysql-extended-support/
facts:
  - {v: "~$39K", k: "a year in Extended Support fees removed"}
  - {v: "$115 → $0", k: "a day, from October 2"}
  - {v: "4", k: "database instances now on 8.4"}
flow:
  title: "An RDS Blue/Green switchover, and the step we were missing"
  lanes:
    - label: "What the database did"
      steps:
        - {t: "Blue: MySQL 8.0", d: "Serving production"}
        - {t: "Green: MySQL 8.4", d: "Kept in sync by replication"}
        - {t: "Switchover", d: "About 1 second of write downtime"}
    - label: "What the app did"
      steps:
        - {t: "Pooled connection", d: "Drops at switchover"}
        - {t: "Reconnects early", d: "DNS still points at the old primary", tone: bad}
        - {t: "Read-only errors", d: "The pool holds on to the old server", tone: bad}
        - {t: "Reboot the old server", d: "Forces every connection to move", tone: new}
timeline:
  title: "From preparation to zero"
  rows:
    - {w: "Sep 28", t: "The app, CI and migration tooling work on both 8.0 and 8.4."}
    - {w: "Sep 29", t: "Staging switches over, with about 11 seconds of blocked writes."}
    - {w: "Sep 30", t: "Production's 8.4 copy is built and checked."}
    - {w: "Oct 1", t: "Production switches. Some app connections stay on the old primary until it is rebooted."}
    - {w: "Oct 2", t: "The daily Extended Support charge is $0 and stays there."}
chart:
  title: "RDS Extended Support, dollars a day"
  rows:
    - {k: "MySQL 8.0", v: "$115.20", w: 100, tone: before}
    - {k: "MySQL 8.4", v: "$0", w: 0}
---
RDS kept our MySQL 8.0 databases running after standard support ended, for a price. We were paying about $3,200 a month in the invoices I first looked at, and the full daily rate worked out nearer $3,500. It bought no extra capacity or speed.

{% include cs/bars.html chart=page.chart %}

## Making the app work on both versions

I wanted the upgrade day to change only the database. So every code change first had to run on 8.0 as well.

MySQL 8.4 removed the old `SHOW SLAVE STATUS` command. Two things we relied on used it. Our replication monitor would have raised an error, stopping cleanup jobs that slow down when replicas fall behind. The tool that alters large tables would also have failed, blocking deploys. I moved both to versions that work with either server, then switched CI and local development to 8.4.

{% include cs/timeline.html timeline=page.timeline %}

## The step the documentation didn't mention

RDS reported about one second of write downtime. The application took longer to follow.

{% include cs/flow.html flow=page.flow %}

The connection pools had reconnected before DNS moved. They reached the old primary, which was now read-only, and stayed there because the connection itself was healthy. Rebooting the old instances broke those connections, and the pools came back on the new database.

That reboot is now a step in the runbook, right after the switchover.

## Result

The fee stopped the next day, which is worth roughly $39,000 a year. The normal compute and storage costs didn't change. All four instances now run a supported long-term release.
