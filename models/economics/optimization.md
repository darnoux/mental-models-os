---
name: Optimization
slug: optimization
category: economics
source: "Classical Mathematics; George Dantzig, simplex method (1947)"
difficulty: intermediate
decision_types: [strategy, product, operations, pricing, hiring]
chains_well_with: [trade-offs, efficiency, constraints, local-vs-global-maximum, second-order-thinking]
opposite_of: satisficing
---

# Optimization

> You cannot maximize everything at once: every system can be tuned toward one objective, but doing so always means accepting lower performance on something else.

## What It Is

Optimization is the process of finding the best outcome given a set of constraints. In mathematics it is formal: find the value of X that maximizes (or minimizes) some objective function subject to constraints. In practice it is a discipline of being explicit about what you are actually trying to achieve, what you are willing to sacrifice and what is fixed.

The trap most decision-makers fall into is implicit optimization: they try to make everything better without acknowledging that the system has constraints and trade-offs baked in. They want higher quality and lower cost. Faster delivery and more features. Higher growth and higher margin. Some of these combinations are achievable through innovation that shifts the efficiency frontier. But within a given frontier, optimizing one dimension means accepting worse performance on another. Pretending otherwise does not remove the trade-off; it just makes you stop seeing it.

A second critical insight from optimization is the distinction between local and global maxima. A hill-climbing strategy (always do the thing that improves your current position slightly) will get you to the top of the nearest hill, but it may leave you stranded on a small hill while a much larger peak exists elsewhere. Genuinely optimal solutions sometimes require moving through a valley, temporarily accepting worse performance to reach a fundamentally better configuration. This is why optimization is not the same as continuous improvement.

## When to Use It

Use this model when you're:
- Setting strategy and need to define what "winning" actually means for your business
- Running experiments and trying to determine which metric to optimize for
- Diagnosing why a process keeps producing suboptimal results despite everyone working hard
- Deciding whether to incrementally improve an existing approach or start over

**Don't use it when:** You are in the very early stage of exploration where you genuinely do not know what the objective function is yet. Premature optimization locks you into a direction before you have enough signal. In those cases, diversified experimentation is better than local optimization.

## The Walkthrough

### Step 1: Write out the objective function explicitly
What are you actually trying to maximize or minimize? "Grow the business" is not an objective function. "Maximize 12-month net revenue retention among enterprise accounts above $50K ARR" is. The more precise the objective, the more actionable the optimization. If you have multiple objectives, rank them. Which one is the primary goal? Which are constraints that must be satisfied but not necessarily maximized?

### Step 2: List the constraints
What can you not change? Budget, team size, time horizon, regulatory requirements, brand positioning, existing commitments: these are your constraints. Be honest about which constraints are truly fixed and which are actually just defaults you have not questioned. Constraints that look fixed sometimes are not: a budget constraint can be relaxed if the ROI is compelling enough. A time constraint may be negotiable. Identify the ones that are genuinely binding.

### Step 3: Map the trade-off surface
For each lever available to you, ask: if I push this lever further in the direction of my objective, what gets worse? Draw this out if it helps. Cost and quality trade off. Speed and thoroughness trade off. Breadth and depth trade off. Making the trade-offs explicit prevents you from fooling yourself into thinking you can escape them.

### Step 4: Test whether you are at a local or global maximum
Ask: is there a fundamentally different configuration of the system that might dramatically outperform the current approach? This requires looking beyond incremental adjustments. What assumptions about the current approach could be wrong? What would a competitor with no legacy constraints do? If the answer suggests a nearby local maximum, continue optimizing. If it suggests you might be on the wrong hill entirely, consider a discontinuous move.

## Example

**Decision:** A content marketing team is optimizing their output to drive pipeline for a B2B product.

**Applying Optimization:**
- Step 1: Objective function: maximize qualified pipeline from organic content per dollar of content production cost. Secondary constraint: do not damage brand perception.
- Step 2: Constraints: two full-time writers, $8K/month budget, 6-month measurement window, existing content calendar commitments through Q2.
- Step 3: Trade-off map shows: higher SEO volume targets require broader, lower-intent topics, which reduces pipeline quality. Deeper technical content drives higher qualified intent but takes 3x longer to produce, reducing volume. The team cannot have both high volume and high depth with current resources.
- Step 4: Current approach is local maximum: medium-volume, medium-depth content performing mediocrely on both dimensions. A discontinuous option: drop volume by 60%, redirect time to one flagship research report per quarter plus supporting distribution. This may be a higher global maximum because it plays to a differentiation that commodity SEO content cannot replicate. Run a 90-day test on one pillar before full commitment.

## Chains Well With

- **Trade-offs** (`/trade-offs`): Optimization is the formal version of trade-off thinking. Use trade-offs to understand why the constraints exist and optimization to decide how to navigate them.
- **Efficiency** (`/efficiency`): Efficiency is what you get when you optimize resource use relative to output. Use together when diagnosing operational or process decisions.
- **Second-Order Thinking** (`/second-order-thinking`): Optimizing for first-order outcomes often creates second-order problems. Always run second-order thinking alongside optimization to catch unintended consequences.

## Go Deeper

- *The Goal* by Eliyahu Goldratt: optimization through constraint theory in manufacturing and operations
- *Good Strategy Bad Strategy* by Richard Rumelt: strategic optimization with explicit trade-offs
- *Algorithms to Live By* by Brian Christian and Tom Griffiths: explore-exploit trade-off and optimization in everyday decisions
