---
layout: case-study
study: quantum
title: "Preparing payment data for quantum computers"
lede: "Someone can record encrypted traffic today and wait for a machine that can open it. Bank details stay sensitive for that long."
description: "Moving Gumroad's stored tax IDs, bank details, tokens and TLS connections off encryption that a future quantum computer could break."
permalink: /case-studies/post-quantum-encryption/
facts:
  - {v: "2.9M", k: "rows moved from RSA to AES-256"}
  - {v: "3", k: "production load balancer groups upgraded"}
  - {v: "18 days", k: "from audit to rollout"}
journey:
  title: "The path of a seller's bank details"
  lanes:
    - steps:
        - {t: "Browser to Cloudflare", d: "Already post-quantum in current browsers"}
        - {t: "Cloudflare to AWS", d: "Since December 20", tone: new}
        - {t: "Stored in MySQL", d: "RSA replaced by AES-256", tone: new}
        - {t: "Rails to payment providers", d: "Offered since December 21, used where they support it", tone: new}
twostep:
  title: "Changing a signature without logging anyone out"
  lanes:
    - label: "Deploy 1"
      steps:
        - {t: "Accept old and new"}
        - {t: "Sign with old", d: "Nothing visible changes"}
    - label: "Deploy 2, once every server is ready"
      steps:
        - {t: "Accept old and new"}
        - {t: "Sign with new", d: "Every server can read it", tone: new}
timeline:
  title: "December 2026"
  rows:
    - {w: "Dec 3", t: "Audit every place the code and infrastructure use cryptography."}
    - {w: "Dec 4", t: "New tax IDs and bank account numbers are stored with AES-256. Tokens and webhooks move off SHA-1."}
    - {w: "By Dec 11", t: "All existing rows are converted and checked. The old RSA code and its library are removed."}
    - {w: "Dec 20", t: "The production load balancers offer post-quantum key exchange."}
    - {w: "Dec 21", t: "A newer Debian image brings it to outgoing connections from Rails."}
---
Quantum computers that can break today's public-key encryption don't exist yet. The risk is that data copied now can be opened later. Card numbers get replaced. Tax IDs and bank account numbers often stay the same for decades.

I began with a list of everywhere Gumroad uses cryptography, then sorted it by how long each secret has to last.

{% include cs/flow.html flow=page.journey %}

## Stored data

Tax IDs and bank account numbers were encrypted directly with RSA, using a library last released in 2017. A quantum computer could open every one of them, including those in old backups.

I moved them to AES-256 through the encryption built into Rails. AES isn't exposed to that attack in the same way. New values used it at once, and a background job rewrote 2.9 million existing rows. The app could read both formats during the change. When no RSA values were left, I removed the old format from the code.

One detail needed care. Some versions of OpenSSL return random bytes when RSA decryption fails, instead of an error. During a migration that would quietly save nonsense as someone's bank account. I made sure a failure raised an error, and rows that couldn't be read were set aside and handled separately.

## Tokens

Signed tokens for checkout and uploads used SHA-1. It isn't broken for this purpose, but it was due to go. During a deploy, old and new servers run side by side, so switching in one step would have failed some checkouts.

{% include cs/flow.html flow=page.twostep %}

## Connections

The load balancers needed a one-line policy change. It adds a hybrid key exchange, so an attacker would have to break both the old method and the new one. Rails needed a newer operating system image, because the older one's OpenSSL didn't support it. I confirmed the result by asking a test server which key exchange we had used.

{% include cs/timeline.html timeline=page.timeline %}

## What I left alone

Signed download links still use RSA. They expire within 24 hours, so a copy recorded today is worthless by the time anyone could forge one. CloudFront doesn't offer a post-quantum signature yet, and I'll look again when it does.

Old backups still contain RSA-encrypted values until they expire. Outside services also decide for themselves when to support the new exchange, so "post-quantum" here covers only the parts we control.
