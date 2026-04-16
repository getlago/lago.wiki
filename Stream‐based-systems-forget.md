Every company reselling AI via API is repricing in real time.

GPT-4 launched at $30/$60 per million tokens. Today GPT-5.4 nano is $0.20/$1.25. But the bigger shift is structural. OpenAI now has separate rates for standard input, cached input (10% of base), batch (50% off), and model-specific ratios that range from 3x to 8x. Anthropic's pricing page went from two columns to five per model: base input, 5-min cache write, 1-hr cache write, cache hit, output. Plus fast mode at 6x, batch at 0.5x, data residency at 1.1x. Google added mandatory spending caps and is deprecating models by June. ([OpenAI](https://openai.com/api/pricing/), [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [Google](https://ai.google.dev/gemini-api/docs/pricing))

### AI provider pricing dimensions over time

_Updated April 2026_

| Provider | 2023 | 2024 | 2025 | 2026 |
|:---------|:-----|:-----|:-----|:-----|
| **OpenAI** | input, output | input, output | input, cached, output, batch | input, cached (0.1x), output, batch (0.5x), regional surcharge (1.1x) |
| **Anthropic** | input, output | input, output | input, cache write, cache hit, output | base input, 5min cache (1.25x), 1hr cache (2x), cache hit (0.1x), output, fast mode (6x), batch (0.5x), data residency (1.1x) |
| **Google** | input, output | input, output | input, output, free tier | input, output, Flash-Lite tier, spending caps, 3 billing tiers, deprecation cycles |

_Dimension count: OpenAI 2 → 6+. Anthropic 2 → 8+. Google 2 → 6+._

If you're building AI products on these providers, your metering absorbs all of this. So you pick a billing vendor that lets you change rates. That works until you need to change the measurement itself.

## The fork

You launched with one metric: tokens consumed. Three months in, input and output need separate rates. Then cached vs non-cached. Then batch vs real-time. Then a new model that didn't exist when you configured billing.

These aren't pricing changes. They're metering changes. Not what you charge. How you measure.

## Stream-based systems forget

Most billing platforms rate events as they arrive. The rated output stays. The raw event flows through. When you change the metric definition, it only applies going forward. One vendor's docs say it plainly: "changes you make only affect future data collection and aggregation. New billable metrics cannot be applied to historical data."

Some vendors handle retroactive price changes well: backdate a rate, recalculate invoices. But that's re-rating. Same metric, different price. Not the same as changing how you measure.

## Raw-event systems remember

The alternative: store every event before transformation. Change the metric definition, re-process history against the new config. Same events, new measurement. More expensive to build (durable event store, re-enrichment pipeline, deduplication). But you can change your mind about measurement, not just price.

## "I can re-process from S3 myself"

You can. The question is what you're re-processing against. Your billing config has per-customer overrides, graduated tiers, wallet interactions, prorated periods. Re-aggregating in a data warehouse gives you a number. Re-rating against a live billing config with all that context is a different problem. The complexity isn't the replay. It's keeping it in sync with a billing system that changes weekly.

## "Who changes metric definitions in production?"

Everyone reselling AI. The providers don't have this problem because they control the timing. When OpenAI introduces cached input pricing, they apply it from day one. There's nothing to re-meter.

The challenge is downstream. You discover three months in that you should have been tracking cached vs non-cached, or that a model has meaningfully different input and output costs. Your provider's pricing page changed. Your metering didn't. That gap is where re-metering matters.

## Re-rating vs re-metering

The billing industry conflates two capabilities:

**Re-rating:** same metric, different price. Every vendor handles this.

**Re-metering:** different metric definition, same raw events. Requires raw event storage plus re-enrichment.

When a vendor says "retroactive changes," ask which kind.

## Three questions that reveal the architecture

1. If I change my metric definition in month 6, can you re-rate months 1-5 under the new definition? Not the price. The definition.
2. Do you store raw events permanently, or only the rated output?
3. If I add a new dimension to an existing metric, does it appear in historical data or only going forward?

If the answer to #1 is "no" or "within X days only," you're on a stream-based system. Fine if your metrics are stable. If you're in AI, they won't be.
