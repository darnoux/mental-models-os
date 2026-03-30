---
name: Map and Territory
slug: map-territory
category: general-thinking
source: "Alfred Korzybski, Science and Sanity (1933)"
difficulty: beginner
decision_types: [strategy, research, product, risk, operations]
chains_well_with: [probabilistic, circle-of-competence, second-order]
opposite_of: overconfidence
---

# Map and Territory

> The map is not the territory. Every model, plan and belief is a simplified representation of reality, not reality itself.

## What It Is

Alfred Korzybski coined the phrase in 1931 as a warning about language and abstraction: the word "fire" is not hot, the map of a city is not the city and the financial model of a business is not the business. Every representation we use to navigate the world leaves things out. That selective omission is useful, because full complexity is unnavigable. But it becomes dangerous when we forget we're working from a simplification and start treating our map as if it were the territory.

The practical consequence is that every plan, mental model or analysis has a domain of validity. It works well within that domain and breaks down outside it. The danger is that the boundaries of that domain are invisible until you cross them. A pricing model built on historical data breaks when the competitive environment shifts. A hiring rubric built for one stage of a company breaks at the next stage. A product roadmap built on customer interviews breaks when customers behave differently in the real product than they did in conversation.

What separates good thinkers from bad ones is not the quality of their maps, it's how frequently they compare their maps to the territory and update them. The best operators hold their models loosely: they use them hard but interrogate them constantly.

## When to Use It

Use this model when you're:
- Acting on a plan that was built weeks or months ago without checking if the underlying conditions have changed
- Relying heavily on second-hand data, reports or dashboards rather than direct observation
- Noticing that predictions from your model keep being wrong in the same direction
- Making a decision in a domain where you've been very confident for a long time

**Don't use it when:** You need to act quickly and don't have time to verify assumptions. Maps exist because territory inspection is expensive. The point isn't to abandon maps, it's to know which parts of the map are reliable and which aren't.

## The Walkthrough

### Step 1: Name the map you're using
Make explicit the model or belief you're relying on. "Our ICP is mid-market B2B SaaS companies with 50-200 employees" is a map. "Remote teams are less productive" is a map. "This market will grow 20% per year" is a map. If you can't state it explicitly, you probably can't interrogate it.

### Step 2: Identify what the map leaves out
Every simplification omits something. Ask: what assumptions did the person who built this map make? What data wasn't available to them? What edge cases did they exclude for simplicity? What has changed since this map was made? Write at least three things the map doesn't capture.

### Step 3: Find the map's boundary conditions
Ask: under what conditions does this map reliably work? Under what conditions does it break? Most maps have implicit scope: they describe behavior in normal conditions and fail at extremes. Identify the conditions and ask whether you're currently operating inside or outside them.

### Step 4: Check the map against the territory
Do a direct reality check. This means going to primary sources: talking to actual customers, running an experiment, looking at raw data instead of the dashboard, or spending time in the field rather than in the boardroom. What does the territory actually look like right now? Where does it match the map and where does it diverge?

### Step 5: Update or annotate the map
If you found divergence, update the map. If you can't update it immediately, annotate it: note what conditions would break this model and create a trigger to recheck it. The goal is a map that is useful but held lightly, with known failure modes flagged.

## Example

**Decision:** A growth team builds its entire acquisition strategy around a channel mix (paid search, content SEO and referral) that delivered strong results in year one.

**Applying Map and Territory:**

The map: these three channels produce CAC below $400 and high-intent buyers. Allocate 80% of budget there.

What the map leaves out: the competitive environment at the time of the original data, the product's maturity then vs. now, the audience segments that were converting and whether they are still the target.

Boundary conditions: the map was valid when the company was in a less competitive keyword space and when the product had a strong early-adopter positioning. Both conditions may have shifted.

Check against territory: run a cohort analysis of the last 90 days vs. 18 months ago. CAC on paid search has risen 60%. SEO traffic is up but conversion rate has dropped. Referral is still performing. The map is partially broken.

Update: the map was built on a competitive environment that no longer exists for paid search. Revise channel allocation. Stop treating historical CAC benchmarks as current targets. Build a monthly CAC reality check into the growth process.

## Chains Well With

- **Probabilistic Thinking** (`/probabilistic`): Map and territory reminds you that your model is incomplete. Probabilistic thinking quantifies how much you should trust it given that incompleteness.
- **Circle of Competence** (`/circle-of-competence`): Circle of competence tells you where your maps are most likely to be reliable. Outside your circle, your maps are almost certainly worse than you think.
- **Second-Order Thinking** (`/second-order`): Your causal chains in second-order thinking are maps too. Map and territory asks: are those chains accurate representations of how the system actually behaves?

## Go Deeper

- Alfred Korzybski, *Science and Sanity*, 1933 (original source)
- George Box: "All models are wrong, but some are useful" (statistical modeling)
- Nassim Taleb, *The Black Swan*, on how models fail at the tails
- Ludwig Wittgenstein, *Tractatus Logico-Philosophicus* (the limits of language as map)
