---
name: Inversion
slug: inversion
category: general-thinking
source: "Carl Jacobi, 1841; Stoic philosophy"
difficulty: beginner
decision_types: [strategy, risk, hiring, product, operations]
chains_well_with: [first-principles, second-order, probabilistic]
opposite_of: forward-planning
---

# Inversion

> Instead of asking how to succeed, ask how you would guarantee failure, then avoid doing those things.

## What It Is

Inversion is the practice of flipping your goal and reasoning backward. Rather than plotting a path to success, you imagine the worst possible outcome and ask what specific actions or conditions would reliably produce it. Then you treat that list as a map of landmines to avoid.

The Stoics used a version of this called *premeditatio malorum*, premeditation of evils. Charlie Munger credits German mathematician Carl Jacobi with popularizing the inversion maxim in mathematics: "Invert, always invert." Munger applied it to life: "Tell me where I'm going to die so I won't go there." The insight is that many problems are easier to solve in reverse. Figuring out what destroys value is often more tractable than figuring out what creates it.

What makes inversion powerful beyond its counterparts in forward planning is that it bypasses optimism bias. When you plan forward, you implicitly anchor on success and discount failure scenarios. When you plan backward from failure, you force yourself to confront the mechanisms of catastrophe with equal seriousness. You find risks that forward planning skips entirely, especially the quiet self-inflicted ones: bad incentives, ignored feedback and structural dependencies nobody documented.

## When to Use It

Use this model when you're:
- Building a plan that has lots of moving parts and you want to find the hidden single point of failure
- Evaluating a hire, partnership or acquisition where enthusiasm is making it hard to think clearly
- Designing a system or process and you want to make it robust before it's stressed
- Trying to improve a team or product that's underperforming and the cause isn't obvious

**Don't use it when:** You're early in creative ideation and need generative momentum. Inversion kills bad ideas but it can also kill fragile good ones before they've had time to develop. Reserve it for evaluation and stress-testing, not initial exploration.

## The Walkthrough

### Step 1: Define what you are trying to achieve
Write the goal in one concrete sentence. Not "grow the business" but "close 10 enterprise deals by Q3." The more specific the goal, the more useful the inversion. Vague goals produce vague failure lists.

### Step 2: Invert the goal completely
Rewrite the goal as its opposite failure state. "Close 10 enterprise deals by Q3" becomes "ensure we close zero enterprise deals by Q3 and destroy our pipeline reputation in the process." Commit to the exaggerated version. You are trying to produce a vivid failure, not a mild underperformance.

### Step 3: Brainstorm every path to that failure
Ask: what would we have to do, or fail to do, to reliably produce this outcome? Generate at least 10 specific mechanisms. Include internal actions (ignoring product feedback, changing salespeople mid-deal, setting unrealistic timelines), external conditions (competitor drops price, key champion leaves buyer org) and structural problems (misaligned incentives between sales and product, no clear ICP).

### Step 4: Sort by control and likelihood
For each failure mechanism, ask two questions: How likely is this? How much control do we have over it? The high-likelihood, high-control items are your priority list. These are the self-inflicted wounds you eliminate first.

### Step 5: Build prevention into the plan
For each high-priority failure mechanism, write one concrete action that prevents it or creates an early warning. You are not adding risk mitigation theater. You are changing the actual plan based on what you found.

## Example

**Decision:** Launching a new community-led growth motion for a SaaS product.

**Applying Inversion:**

Goal: build an active community of 500 practitioners that generates qualified leads within 6 months.

Inverted: guarantee the community dies in 3 months and damages the brand.

Failure mechanisms brainstormed:
- Launch before the product has enough value to discuss
- Let the community go quiet for 2+ weeks after launch (nothing kills momentum faster)
- Make it purely promotional, no peer-to-peer value
- Recruit broadly instead of seeding with 20 highly engaged practitioners first
- Assign community management to someone who doesn't use the product
- No clear "win" metric so the team deprioritizes it when things get busy
- Platform choice that creates friction (Slack vs a purpose-built tool)
- No rituals or recurring events to give members a reason to return

Sort: highest control and likelihood issues are the quiet period after launch, promotional content ratio and the wrong community manager.

Prevention: create a 30-day content calendar before launch, set a rule that >70% of posts must be member-generated or educational, and make community manager ownership explicit with 20% of their OKR tied to activity metrics.

## Chains Well With

- **First Principles** (`/first-principles`): Inversion finds what breaks. First principles rebuilds from scratch. Use inversion to clear the field of failure modes, then first principles to design the replacement.
- **Second-Order Thinking** (`/second-order`): Inversion identifies direct failure. Second-order thinking finds the downstream consequences of those failures, including cascades that aren't obvious.
- **Probabilistic Thinking** (`/probabilistic`): After generating your failure list via inversion, probabilistic thinking helps you weight which failures deserve the most defensive investment.

## Go Deeper

- Carl Jacobi, original formulation in algebraic analysis: *Crelle's Journal*, 1841
- Marcus Aurelius, *Meditations* (Stoic premeditatio throughout)
- Seneca, *Letters to Lucilius* (on premeditation of adversity)
- Charlie Munger, *Poor Charlie's Almanack*, the speech on human misjudgment
