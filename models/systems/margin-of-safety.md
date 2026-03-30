---
name: Margin of Safety
slug: margin-of-safety
category: systems
source: "Benjamin Graham, The Intelligent Investor (1949)"
difficulty: beginner
decision_types: [risk, investment, strategy, product, organizational]
chains_well_with: [randomness, equilibrium, diminishing-returns, irreducibility, sampling]
opposite_of: overconfidence
---

# Margin of Safety

> Build in a buffer between your assumptions and the point of failure, because your estimates are always wrong in ways you cannot predict.

## What It Is

Benjamin Graham introduced the term in investing: if you think a stock is worth $100, only buy it at $70. The $30 gap is your margin of safety. It absorbs estimation errors, unforeseen events and bad luck without destroying the investment. The insight extends far beyond finance. Engineers design bridges to hold 4x their expected maximum load. Pilots carry more fuel than flight plans require. Surgeons leave wider margins around tumors than imaging suggests is necessary.

The underlying principle: your model of reality is always incomplete. You will underestimate tail risks, miss dependencies and make arithmetic errors. A margin of safety does not assume you know exactly what will go wrong. It assumes something will go wrong and ensures that the category of "things going wrong" does not map onto the category of "catastrophic failure."

The size of the margin you need is proportional to two factors: how uncertain your estimate is and how irreversible the failure would be. Where estimates are highly uncertain or failure is catastrophic and unrecoverable, margins must be large. Where estimates are precise and failure is easily corrected, a thin margin or none is appropriate.

## When to Use It

Use this model when you're:
- Making an irreversible commitment of significant resources
- Operating in a domain where your historical accuracy is poor
- The downside of being wrong is disproportionately worse than the upside of being right
- Designing a system that others will depend on

**Don't use it when:** excessive conservatism would cause you to miss the opportunity entirely, or when the cost of the buffer exceeds the expected value of the protection. Margin of safety is insurance. Over-insuring destroys returns.

## The Walkthrough

### Step 1: Identify the critical assumption
Every plan rests on a small number of load-bearing assumptions. Which one, if wrong, kills the plan? That is where margin of safety matters most. List the top 3 assumptions and rank them by: (a) confidence in the estimate and (b) consequence of being wrong.

### Step 2: Stress-test against realistic failure scenarios
For each critical assumption, ask: what would it look like if I'm wrong by 20%? By 50%? By 2x? Do not ask what could go wrong abstractly. Construct specific scenarios. "Revenue comes in 40% below plan in month 9." "The key hire doesn't work out and we lose 6 months." Run the numbers with those inputs.

### Step 3: Determine the failure threshold
At what point does underperformance become unrecoverable? In cash terms, this might be the point where you can no longer make payroll. In a project, it might be the delay that causes a client to cancel. In a physical system, it's the load at which structural integrity fails. Name this number explicitly.

### Step 4: Size the buffer
The buffer lives between your base-case estimate and the failure threshold. If your plan requires $500K in runway and the failure threshold is $0, and your revenue estimates have historically been off by 30%, your minimum runway is $650K. Add another 20% for unknown unknowns. Round up. Err toward more buffer for irreversible decisions.

### Step 5: Reassess as conditions change
Margins erode over time as you draw them down or as the environment changes. Build a trigger: "If runway drops below 4 months, we stop all discretionary spend and re-evaluate." The margin of safety should be actively monitored, not set once and forgotten.

## Example

**Decision:** A founder is deciding how much runway to raise in their seed round. Their financial model shows 18 months to profitability.

**Applying Margin of Safety:**

Critical assumptions: enterprise sales cycle is 60 days (historical average in the space is 90-120), team of 6 is sufficient (no key person departures assumed), first three customers are near-closed (two of three still in early discussions).

Stress test: if sales cycles are 100 days instead of 60, revenue is 6 weeks late. If one key person leaves, recruiting and onboarding costs 3-4 months and $40-60K. If only one of three "near-closed" customers converts in Q1, the model is 35% below plan through month 6.

Failure threshold: below 3 months of runway with no clear revenue inflection, the company cannot raise a bridge and goes to zero.

Size the buffer: 18-month model needs to become a 24-month raise to absorb the realistic downside scenarios. This means raising 33% more capital now, which dilutes slightly but eliminates the existential risk.

Decision: raise for 24 months of runway. The dilution cost of the buffer is a fraction of the company value at risk if the base case misses by even 25%.

## Chains Well With

- **Randomness** (`/randomness`): Randomness is the source of most margin of safety violations. The model tells you variance exists; margin of safety tells you how to survive it.
- **Irreducibility** (`/irreducibility`): Some risks cannot be modeled away. Margin of safety is the practical response to genuine irreducibility: you cannot predict the specific failure, so you buffer against the category of failure.
- **Equilibrium** (`/equilibrium`): Systems under stress seek equilibrium, sometimes violently. A margin of safety ensures you can survive the correction when a system snaps back.
- **Diminishing Returns** (`/diminishing-returns`): At some point, adding more buffer produces diminishing safety gains while consuming disproportionate resources. The model helps calibrate where to stop.

## Go Deeper

- Benjamin Graham, *The Intelligent Investor* (chapter on margin of safety)
- Nassim Taleb, *Antifragile* (related concept: building systems that benefit from volatility)
- Henry Petroski, *To Engineer Is Human* (engineering failures and safety factors)
