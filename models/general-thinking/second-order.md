---
name: Second-Order Thinking
slug: second-order
category: general-thinking
source: "Frederic Bastiat, 1850; Howard Marks, Oaktree Capital"
difficulty: intermediate
decision_types: [strategy, policy, investment, hiring, product, risk]
chains_well_with: [inversion, probabilistic, map-territory]
opposite_of: immediate-gratification
---

# Second-Order Thinking

> Ask not just "what happens next?" but "what happens after that, and who else reacts?"

## What It Is

First-order thinking asks: if I do X, what is the immediate outcome? Second-order thinking asks: if that outcome happens, then what? And who else is affected, and how will they respond, and what does that response cause? It is the discipline of tracing your decision through time and through the reactions of other agents in the system.

Howard Marks, founder of Oaktree Capital, used this framework to explain why most investment decisions fail to outperform: everyone is doing first-order thinking, so all first-order implications are already priced in. Alpha lives in second and third-order consequences that the consensus hasn't traced. The same logic applies outside markets: the first-order effect of a policy, a product feature or a hiring decision is usually obvious. The second-order effects are where the surprises live.

The core trap is that most people stop thinking the moment they find a good answer. "If we lower prices, we'll get more customers" is a good first-order answer. Second-order: more customers at lower margin means more support load, thinner unit economics and potentially a signal to the market that the product is commoditized. None of that negates the decision, but ignoring it guarantees you'll be surprised by the consequences.

## When to Use It

Use this model when you're:
- Making a change to a system where multiple stakeholders have the ability to react to your action
- Setting prices, compensation or incentives (these are the highest-leverage second-order traps)
- Building policy or rules that will govern behavior at scale
- Evaluating an irreversible or hard-to-reverse decision

**Don't use it when:** The system is genuinely simple and other agents cannot materially react to your action. Over-applying second-order thinking to small reversible decisions produces paralysis. Save it for decisions where the downstream consequences have real stakes.

## The Walkthrough

### Step 1: State the decision and the expected first-order outcome
Write the decision and the intended result. Be specific. "We are adding a free tier to convert more trial users" is a decision. "Conversion rate from trial to paid increases from 8% to 15%" is the first-order intended outcome. Separate the action from the result.

### Step 2: Map all affected parties
Who else is in this system and will they notice this change? List every stakeholder: customers, competitors, employees, regulators, partners. For each one, ask: will they respond to the first-order outcome? How?

### Step 3: Trace the second-order consequences
For each affected party, write the most likely response. Then ask: what does that response cause? You are building a short causal chain, not a full system model. Two or three links is usually enough. Watch for:
- Reactions from competitors that erode your advantage
- Behavioral changes in customers you didn't intend
- Internal incentive distortions the change creates
- Feedback loops where the second-order effect amplifies or reverses the first-order one

### Step 4: Identify the dominant second-order effect
Not all second-order effects are equal. One or two will dwarf the others. Find the dominant one: the consequence that, if it materialized, would most significantly change whether your decision was net positive or net negative. Ask yourself: did I already know about this, or did this analysis surface something I was ignoring?

### Step 5: Adjust the decision or build in a circuit breaker
If the dominant second-order effect is bad enough to change the conclusion, revise the decision. If it's manageable, build in a specific trigger point: "if X happens within 90 days, we revisit the decision." Document what X is before you execute.

## Example

**Decision:** A SaaS company gives its sales team a bonus for any deal closed regardless of deal size or customer fit.

**Applying Second-Order Thinking:**

First-order: sales reps are motivated, close rate goes up, short-term revenue increases.

Affected parties: sales reps, customer success, product team, existing customers.

Second-order consequences:
- Sales reps optimize for volume, not fit. They close small or misfit customers who require disproportionate support.
- Customer success gets overwhelmed with high-churn accounts. Their capacity to serve good customers drops.
- Product roadmap gets polluted by feature requests from misfit customers who were sold promises that don't match the product.
- Existing customers notice slower support response and churn at higher rates.
- Net revenue retention declines even as new bookings increase.

Dominant second-order effect: misfit customer acquisition silently destroys NRR and CS capacity, meaning the incentive that was designed to increase revenue is actually accelerating the core metric it was supposed to protect.

Adjustment: revise bonus structure to include a 90-day retention gate. Reps earn the bonus only if their customer is still active and not in escalation 90 days post-close.

## Chains Well With

- **Inversion** (`/inversion`): Inversion finds failure modes. Second-order thinking maps how those failures propagate through the system after they occur.
- **Probabilistic Thinking** (`/probabilistic`): Second-order thinking identifies consequences. Probabilistic thinking weights which of those consequences are actually likely, preventing you from over-preparing for remote outcomes.
- **Map and Territory** (`/map-territory`): Second-order thinking is only as good as your model of how the system works. Map and territory forces you to ask which parts of your causal chain are assumptions versus known behavior.

## Go Deeper

- Frederic Bastiat, "That Which Is Seen and That Which Is Not Seen" (1850)
- Howard Marks, *The Most Important Thing*, Chapter 2 (second-level thinking in investing)
- Donella Meadows, *Thinking in Systems*, Chapter 1 (feedback loops as second-order effects)
- Thomas Sowell, *Applied Economics* (on the political problem of ignoring second-order effects)
