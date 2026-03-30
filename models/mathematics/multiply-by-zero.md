---
name: Multiply by Zero
slug: multiply-by-zero
category: mathematics
source: "Classical Mathematics; Brahmagupta, rules for zero (628 AD)"
difficulty: beginner
decision_types: [strategy, risk, hiring, product, investment]
chains_well_with: [margin-of-safety, bottlenecks, irreducibility, feedback-loops, local-maxima]
opposite_of: compounding
---

# Multiply by Zero

> A single zero-value factor in a multiplication chain eliminates all value from every other factor in the chain, regardless of how large those other factors are.

## What It Is

Any number multiplied by zero equals zero. This is elementary mathematics but its strategic implications are routinely ignored. If your business model has ten inputs, nine of which are excellent and one of which is zero (or near-zero), the output is zero. A spectacular product with a broken payment system. An extraordinary team with a fatally flawed market. An excellent athlete with a character defect that destroys team chemistry. Ten times ten times ten times ten times zero equals zero.

The insight reverses the usual optimization logic. Most improvement effort goes to making good things better: optimizing the product, improving the team, refining the strategy. But if any factor in your system can go to zero, optimizing everything else is irrelevant. You should spend the first unit of effort eliminating the zeros before the last unit of effort optimizing the nines.

This is different from bottlenecks. A bottleneck limits throughput. A zero factor does not limit it: it eliminates it. A one-hour legal review bottleneck delays delivery by one hour. A fraudulent CEO multiplies the whole organization's output by zero regardless of how efficiently everything else operates.

## When to Use It

Use this model when you're:
- Doing pre-mortem analysis and trying to identify what could kill a plan entirely
- Evaluating an investment or business where you need to identify disqualifying risks
- Hiring for a critical role and assessing whether a candidate's weaknesses in one dimension are fatal
- Designing a customer experience and trying to find the step that, if broken, destroys value regardless of how good the rest is

**Don't use it when:** you're in genuine trade-off territory where factors add rather than multiply. Not every business model is multiplicative. In a simple product-led business, bad copywriting reduces conversion but doesn't eliminate it.

## The Walkthrough

### Step 1: Map the value chain multiplicatively
Write your value creation process as a multiplication, not an addition. "We generate value by acquiring the right customers AND converting them AND delivering a product they find excellent AND retaining them." Each AND is a multiplication. List every factor that must be non-zero for the whole chain to work.

### Step 2: Identify the potential zeros
For each factor, ask: what would make this factor zero? Not just poor: zero. Physical safety failure zeroes a food business. Security breach zeroes a fintech. Complete cultural misalignment zeroes a leadership hire. Key person dependency zeroes a business if that person departs. Write these zero-conditions explicitly.

### Step 3: Rate each factor by likelihood and detectability
Some potential zeros are low probability but would be instantly visible when they occur. Others are slow-moving and invisible until they've already zeroed the system. Rank each zero-risk by: (a) current probability of going to zero, (b) how quickly you would detect it and (c) reversibility if detected. Invisible, slow-moving, irreversible zeros are the most dangerous.

### Step 4: Decide on zero elimination before optimization
For any factor whose zero-condition is plausible within your planning horizon, establish a minimum viable threshold that takes zero off the table. In a business: runway that covers the worst-case scenario. In a hire: non-negotiable character or capability baseline that you will not hire below regardless of excellence in other areas. In a product: the one flow (checkout, core action, data security) that must work before any other feature is built.

### Step 5: Build monitoring for creeping zeros
Zeros rarely arrive all at once. They usually degrade gradually: trust erodes, a key customer relationship cools, a regulatory environment shifts. Build leading indicators that give you warning before a factor reaches zero. A declining NPS trend, unusual employee turnover in a critical function, slower contract renewals in a key segment: these are signals that a factor is moving toward zero.

## Example

**Decision:** A bootstrapped SaaS company is growing 15% month-over-month with $180K ARR. The founder is deciding whether to hire two engineers or build a bigger cash reserve.

**Applying Multiply by Zero:**

Value chain multiplication: revenue = (market demand) × (product functionality) × (customer trust/security) × (operational continuity) × (sales process).

Potential zeros: product can't scale to handle enterprise customer load (technical zero), a security incident destroys trust (trust zero), founder health or burnout causes extended absence (operational zero), customer who represents 60% of ARR churns (revenue concentration zero).

Rate by likelihood and detectability: the 60% ARR concentration is the highest-probability, least-visible risk. If that customer churns, MRR drops by 60% immediately and the business is not viable at current burn. The founder is currently the only person who manages that relationship.

Zero elimination vs. optimization: hiring engineers increases product capability (optimizing a factor already at 8/10). Building cash reserve and diversifying the customer concentration eliminates a plausible zero. The optimization has higher expected value in the base case. The zero elimination has much higher value in the tail scenario.

Decision: maintain 9 months of cash runway before hiring. Actively pursue 5 new mid-market customers to reduce concentration. Only after the revenue base is distributed across 10+ customers does hiring engineers become the right optimization. One concentrated customer at 60% of ARR is a multiply-by-zero risk that overrides any growth optimization argument.

## Chains Well With

- **Margin of Safety** (`/margin-of-safety`): Margin of safety is one of the primary tools for keeping factors away from zero. The buffer exists to prevent an adverse event from reaching the zero threshold.
- **Bottlenecks** (`/bottlenecks`): Bottlenecks and zeros are different. A bottleneck limits throughput. A zero eliminates it. Distinguishing between them determines whether to optimize or eliminate first.
- **Feedback Loops** (`/feedback-loops`): A vicious feedback loop can drive a factor toward zero over time even when it starts well above it. Trust, culture and product quality can compound downward as well as upward.
- **Irreducibility** (`/irreducibility`): Some zero risks are genuinely irreducible: you cannot model all the ways a factor can go to zero. This is where margin of safety compensates for what analysis cannot predict.

## Go Deeper

- Nassim Taleb, *The Black Swan* (catastrophic tail risks and survival)
- Charlie Munger (invert: ask "what would destroy this?" before asking "how do I grow this?")
- Gary Klein, *Sources of Power* (pre-mortem methodology for finding zeros before they occur)
