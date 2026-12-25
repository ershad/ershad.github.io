---
layout: case-study
study: agent
title: "Running an AI agent’s model for 85% less"
lede: "Gumroad's AI agent makes tens of thousands of model calls a day. The model stayed in the same family. Where we ran it changed the bill."
description: "How provider routing and prompt caching cut the model cost of Gumroad's AI agent by about 85% on the same mix of tokens."
permalink: /case-studies/ai-agent-model-costs/
facts:
  - {v: "−85%", k: "cost of the same mix of tokens"}
  - {v: "~96%", k: "of input tokens read from cache"}
  - {v: "$47 → $21", k: "a day from the final switch"}
chart:
  title: "Cost of the same token mix, first provider = 100"
  rows:
    - {k: "Baseten", d: "Until December 13", v: "100", w: 100, tone: before}
    - {k: "Morph", d: "December 13", v: "32", w: 32}
    - {k: "Cloudflare", d: "December 14, newer model", v: "49", w: 49}
    - {k: "Morph", d: "December 16", v: "35", w: 35}
    - {k: "ModelRun", d: "December 20", v: "15", w: 15}
  note: "Priced on December 14's traffic. The last step comes from a later 72-hour comparison. The rise on December 14 was a move to a newer version of the model."
flow:
  title: "What a request goes through now"
  lanes:
    - steps:
        - {t: "Agent", d: "Long, repeated instructions first"}
        - {t: "Gateway", d: "Explicit provider order", tone: new}
        - {t: "Cheapest tested provider", d: "Reuses the cached prefix", tone: new}
        - {t: "Fallbacks", d: "If it is slow or limited"}
---
Gumclaw is an AI agent that works across engineering, support and operations at Gumroad. In one 72-hour period it made 229,000 model calls. Most of its everyday work runs on an open-weight model, DeepSeek Flash, that several companies host at different prices.

## The default was the expensive choice

When the agent moved to new tooling in early December, a setting that listed our preferred providers didn't come with it. Nothing failed. The gateway picked its own default, which charged about three times as much for our traffic. I found it by comparing the gateway's request log with its price list.

{% include cs/flow.html flow=page.flow %}

## Why the headline price is misleading

An agent sends the same long instructions with almost every call. About 96% of our input tokens were repeats that a provider can serve from cache at a fraction of the price. So a provider's cached rate, and whether its cache works in practice, matter more than its advertised input price.

I replayed real usage against each price list: 450 million fresh input tokens, 11 billion cached and 160 million output tokens.

{% include cs/bars.html chart=page.chart %}

## Testing before switching

A cheap provider that drops requests costs more in the end. Each candidate had to pass three checks with fallbacks turned off:

- **Caching.** Six-turn conversations on a 39,000-token prefix. The providers that passed read at least 98% of it from cache from the second turn.
- **Bursts.** 100 requests, 40 at a time. The new provider answered all of them.
- **Tool calls.** The model had to call a tool correctly and use the result.

The cheapest provider was also slower. Its median response in the burst test was 1.4 seconds against 0.7. That's fine for an agent working in the background. It would matter in a chat window.

It also serves a more compressed version of the model. It passed the tool-call test, but quality can slip in ways a short test misses. The next-cheapest option was already chosen in case that happened.

## Result

The same mix of tokens costs about 85% less than it did on December 12. Actual spending fell further because the agent also had less work to do, and I don't count that part. Prices in this market changed three times in a month, so the provider order is something to check regularly.
