---
name: Local Maxima
slug: local-maxima
category: mathematics
source: "Calculus (Newton and Leibniz, 17th century); Optimization theory"
difficulty: intermediate
decision_types: [strategy, product, investment, organizational]
chains_well_with: [diminishing-returns, equilibrium, algorithms, feedback-loops, compounding]
opposite_of: null
---

# Local Maxima

> An optimization process that only moves uphill will get stuck at the best point in its local neighborhood, even when far better peaks exist elsewhere in the landscape.

## What It Is

In mathematical optimization, a local maximum is a point where every small move produces a worse result, but where moving far enough in some direction would reveal much higher ground. The problem: gradient-following algorithms, and humans acting like them, cannot see far enough to know whether they're at the global maximum (the best point everywhere) or just a local maximum (the best point nearby).

The strategic analogy is direct and consequential. A company that continuously improves its existing product, business model and go-to-market will eventually reach a point where every marginal improvement produces diminishing returns. They are at a local maximum. A genuinely better strategy may require first going downhill, giving up efficiency and optimization in the current approach in order to climb a completely different hill. This is why successful companies often fail to make major transitions: the short-term cost of descending the current hill appears on the income statement immediately, but the potential of the new hill is speculative and far away.

What makes local maxima particularly dangerous is that they look exactly like global maxima from the inside. Every metric improves with every decision you make. The team feels good about its trajectory. Leadership is executing well. The system is operating efficiently. And then a competitor who started on a different hill, or a technology shift that changes the landscape, reveals that the hill you perfected was not the highest one.

## When to Use It

Use this model when you're:
- Evaluating whether to iterate on an existing approach or make a more radical change
- Diagnosing why optimization efforts feel like they're hitting diminishing returns
- Assessing whether a competitor's radically different approach might be on a better hill
- Deciding whether to explore new strategies while your current one is still working

**Don't use it when:** you're still early in the optimization of your current approach and haven't genuinely exhausted its potential. Abandoning a hill before you've climbed it is premature, not strategic.

## The Walkthrough

### Step 1: Map your current hill
What is the approach, business model or strategy you are currently optimizing? What metrics are you improving? What does "higher" mean in this landscape? Be explicit. "We are optimizing a high-touch enterprise sales motion for compliance software targeting Fortune 1000 companies." That is your hill.

### Step 2: Identify the diminishing returns signal
Where in the optimization of this hill are you? If every marginal improvement is producing roughly the same incremental gain, you're still in the productive part of the hill. If improvement is slowing despite greater effort, you may be near the local peak. Gather evidence: what was the improvement per unit of effort 12 months ago vs. today? Has the rate of improvement slowed?

### Step 3: Survey the landscape for alternative hills
What radically different approaches exist? Not incremental variations on your current hill, but genuinely different business models, go-to-market strategies or product architectures. Name 3-5 alternative hills explicitly. For each, estimate: (a) how high the peak might be and (b) how deep the valley between your current position and that hill is. Both matter.

### Step 4: Evaluate the valley crossing cost
Moving from one hill to another requires descending first. What does the descent cost in real terms? Lost revenue, lost customer relationships, internal confusion, brand repositioning, capability gaps. Calculate this explicitly. The valley crossing cost is the primary reason organizations get stuck on local maxima: the descent is visible and immediate; the new peak is distant and uncertain.

### Step 5: Decide: continue climbing, explore the landscape or commit to a crossing
Three options: (1) Continue climbing the current hill if evidence suggests you're not near the peak. (2) Allocate a small team or resources to explore adjacent hills without descending your current position (skunkworks, parallel bets, limited experiments). (3) Commit to the valley crossing when you have sufficient evidence that the current peak is genuinely local and the new hill is genuinely higher. This requires accepting a period of apparent underperformance.

## Example

**Decision:** A SaaS company selling a self-serve product at $79/month has grown to $2.5M ARR. Growth has slowed to 8% per quarter from 25% two years ago. The team is debating between optimizing the self-serve funnel further vs. building an enterprise sales motion.

**Applying Local Maxima:**

Current hill: PLG self-serve motion. Every decision optimizes onboarding, trial-to-paid conversion and monthly expansion. The team is skilled at this. The metrics are all moving in the right direction but at a slower rate each quarter.

Diminishing returns signal: conversion rate has improved from 4.2% to 6.8% over 2 years but moved only 0.3% in the last two quarters despite major onboarding investment. CAC is rising as the most accessible self-serve segment becomes saturated. The current hill is near its peak.

Alternative hills: (1) enterprise sales motion targeting teams of 50+ at $1,500+/month; (2) vertical specialization (build a purpose-built version for one industry with 10x depth); (3) platform play (open APIs and build an ecosystem).

Valley crossing cost for enterprise motion: no sales team exists, the product lacks enterprise features (SSO, audit logs, admin controls), pricing model must change and sales cycles are 6-9 months vs. self-serve instant. The valley is real: 12-18 months of investment before the enterprise motion produces meaningful ARR.

Decision: start exploring the enterprise hill now, while the self-serve hill still produces cash flow. Hire one enterprise AE and run a 90-day experiment with 20 target accounts. Measure whether the enterprise hill is real before committing to the full valley crossing. The worst outcome is waiting until self-serve is truly flat to start: the crossing will be forced rather than chosen and cash flow will be insufficient to fund it.

## Chains Well With

- **Diminishing Returns** (`/diminishing-returns`): Diminishing returns is the signal that you are approaching a local maximum. The models work together to diagnose when to stop optimizing and start exploring.
- **Compounding** (`/compounding`): A genuinely better hill compounds from a higher starting point. The long-run value of finding the right hill exceeds the cost of the transition in most cases.
- **Feedback Loops** (`/feedback-loops`): Local maxima are stabilized by balancing feedback loops. The existing business model generates cash, which funds further optimization, which reinforces the current strategy. Crossing to a new hill requires disrupting this loop.
- **Equilibrium** (`/equilibrium`): A local maximum is a stable equilibrium within the current strategy space. It is stable because small perturbations bring you back. Escaping requires a large perturbation, not a small one.

## Go Deeper

- Clayton Christensen, *The Innovator's Dilemma* (incumbents stuck on local maxima)
- Rita McGrath, *The End of Competitive Advantage* (how to manage hill transitions)
- Stuart Kauffman, *The Origins of Order* (fitness landscapes in biology, the original framing)
