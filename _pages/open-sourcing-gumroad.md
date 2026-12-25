---
layout: case-study
study: opensource
title: "Making a payments codebase safe to publish"
lede: "In April 2025 Gumroad opened its source code. Before that, everything that relied on being private had to be found."
description: "The security and technical work behind open-sourcing Gumroad: removing secrets, a third-party audit and tests that run without internal access."
permalink: /case-studies/open-sourcing-gumroad/
facts:
  - {v: "9,680", k: "files in the first public commit"}
  - {v: "15+", k: "security findings fixed before launch"}
  - {v: "10,300+", k: "GitHub stars by December 2026"}
flow:
  title: "What had to be true before publishing"
  lanes:
    - steps:
        - {t: "No secrets", d: "Code, settings and recorded tests"}
        - {t: "No known holes", d: "Internal testing and an outside audit", tone: new}
        - {t: "Runs for anyone", d: "Tests pass without our credentials"}
        - {t: "Fresh history", d: "One new first commit"}
---
Gumroad handles payments for creators and processes more than $100 million in sales a year. Its codebase had been private for over a decade. Publishing it meant that anyone could study how checkout, payouts and logins work.

I led the technical and security work to get it ready.

{% include cs/flow.html flow=page.flow %}

## Secrets in unexpected places

Passwords and keys in settings files are the easy ones to find. The larger problem was our tests. They replay recorded conversations with payment providers and other services, and those recordings can contain real tokens and account details. I cleaned 3,261 of them.

We published a new first commit of 9,680 files, not the original history. Something deleted years ago is still readable in old commits, and proving that a long history is clean is much harder than proving it for one snapshot.

## Assuming attackers would read it too

I ran several rounds of security testing before launch, including an audit by an outside firm. We fixed more than 15 findings. They included:

- requests that could be pointed at internal systems
- pages that showed one user's records to another
- ways to gain more access than an account should have
- cross-site scripting and cross-site request forgery
- comparisons that leaked information through their timing

None of these were caused by opening the code. They were already there, and publishing gave us a date to fix them by.

## Making it usable

A repository nobody can run isn't much use to contributors. The test suite had assumed access to our internal accounts. I changed it to run without them, so outside contributors can run them too.

I later did the same for two sister products, Helper and Flexile.

## Since then

The [repository](https://github.com/antiwork/gumroad) has passed 10,300 stars and 2,100 forks. Day-to-day work still happens there. The pull requests linked from these case studies are the real ones.

Being public keeps paying off in small ways. In 2026 I found a licence key for a location database written directly into a public build file, and changed the build so it no longer needs one. Preparing to publish isn't a one-time task.
