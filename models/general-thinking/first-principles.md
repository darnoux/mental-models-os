---
name: First Principles Thinking
slug: first-principles
category: general-thinking
source: "Aristotle, Posterior Analytics"
difficulty: intermediate
decision_types: [strategy, product, pricing, operations, innovation]
chains_well_with: [inversion, second-order, thought-experiment]
opposite_of: analogy-thinking
---

# First Principles Thinking

> Break a problem down to its foundational truths, then reason up from there instead of borrowing someone else's conclusion.

## What It Is

Most thinking is analogical: you look at how something has been done before and copy the structure. First principles thinking refuses that shortcut. You decompose a problem until you hit facts that cannot be broken down further, then rebuild your solution from those bedrock truths. The result is often a solution that looks nothing like existing ones, because existing ones were built on conventions and assumptions you just discarded.

Aristotle formalized the idea as reasoning from "primary premises." Elon Musk made it famous by applying it to battery costs: instead of accepting the market price of battery packs, he asked what the raw materials cost at commodity prices and realized you could build them for far less. That gap between assumed cost and actual cost was the business opportunity.

The discipline requires two distinct moves. First, the destructive move: interrogate every premise until you find an assumption hiding as a fact. Second, the constructive move: build a solution only from what survived that interrogation. Most people do the first step but skip the second, leaving them with a list of problems instead of a new direction.

## When to Use It

Use this model when you're:
- Entering a market with entrenched incumbents and you need asymmetric strategy, not incremental improvement
- Facing a cost structure that seems fixed but has never been seriously questioned
- Building something where "best practice" produces average outcomes by definition
- Stuck because all the obvious paths have been tried by smarter people

**Don't use it when:** You have a working solution and need speed. First principles thinking is slow and expensive. Using it to decide where to host a website is overkill. It earns its cost on high-stakes, low-reversibility decisions where existing templates genuinely mislead.

## The Walkthrough

### Step 1: State the problem in plain language
Write down exactly what you're trying to solve in one sentence. Avoid jargon and inherited framing. If someone handed you the problem pre-framed ("we need a better sales funnel"), rewrite it at the outcome level ("we need more customers who pay and stay"). Ask yourself: is this the real problem, or is it a proposed solution to the real problem?

### Step 2: List every assumption embedded in the current approach
Write down every belief you're carrying about how this problem gets solved. Include the obvious ones. "We need a sales team." "We need to raise prices to increase revenue." "Users won't pay monthly for this." Challenge each one with: "Is this actually true, or is it true because that's how everyone does it?" Mark each assumption as either FACT (can be verified) or CONVENTION (inherited habit).

### Step 3: Interrogate each CONVENTION with "why"
For every convention, ask why it exists. Then ask why that answer is true. Do this three to five times. You are looking for the moment when the chain of "why" hits either a genuine physical or economic constraint, or a historical accident that nobody questioned. That historical accident is your opportunity. The constraint is your boundary condition.

### Step 4: Build up from what remains
Take only the verified facts and constraints. From those, reason toward a solution without looking at existing approaches. Ask: if I had to solve this from scratch knowing only these facts, what would I build? Write multiple options. At this stage, wild ideas are fine because they're grounded in real constraints.

### Step 5: Synthesize
Compare your from-scratch solution to the existing approach. The delta is your insight. Either implement the new approach, use it to improve the existing one or identify which constraint you would need to eliminate to unlock a better solution entirely.

## Example

**Decision:** Pricing for a new B2B SaaS product in a market where everyone charges per seat.

**Applying First Principles:**

State the problem: "We need a pricing model that maximizes revenue while minimizing churn."

List assumptions: per-seat pricing is standard, customers understand and expect it, it's easy to forecast, enterprise buyers prefer it, it scales with value.

Interrogate conventions: Why per seat? Because software used to be licensed per installation. Does that reflect value delivery? Only if every seat uses the product equally. Do they? No, typically 20% of seats drive 80% of usage. So per-seat pricing charges for access, not value.

What are the actual facts? The product creates value when active users achieve specific outcomes. The company's costs scale with compute and support load, not seat count.

Build up from facts: charge on outcomes or usage volume, not seats. This means pricing aligns with value delivered and the customer's cost is self-justified by ROI.

Delta: competitors charge for dormant seats, creating resentment and churn risk. Outcome-based pricing eliminates that tension and creates a natural upsell path.

## Chains Well With

- **Inversion** (`/inversion`): Use inversion first to identify what failure looks like, then use first principles to build a solution that avoids those failure modes from the ground up.
- **Second-Order Thinking** (`/second-order`): After building your first-principles solution, second-order thinking stress-tests what happens when it's implemented at scale or over time.
- **Thought Experiment** (`/thought-experiment`): Thought experiments let you test first-principles solutions in a zero-cost mental simulation before committing resources.

## Go Deeper

- Aristotle, *Posterior Analytics*, Book I (the original source)
- René Descartes, *Discourse on the Method* (1637): systematic doubt as a first-principles tool
- Richard Feynman on the difference between knowing the name of something and knowing something
- Elon Musk interview with Kevin Rose (2012) on battery cost reasoning
