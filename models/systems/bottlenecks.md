---
name: Bottlenecks
slug: bottlenecks
category: systems
source: "Eliyahu Goldratt, The Goal (1984); Theory of Constraints"
difficulty: beginner
decision_types: [strategy, product, organizational, hiring]
chains_well_with: [feedback-loops, algorithms, diminishing-returns, scale, critical-mass]
opposite_of: null
---

# Bottlenecks

> The throughput of any system is determined entirely by its single slowest or most constrained component, making all other improvements irrelevant until that constraint is addressed.

## What It Is

Eliyahu Goldratt formalized this insight as the Theory of Constraints: every system has exactly one binding constraint at any moment. If you improve anything other than that constraint, you improve nothing measurable in overall output. The bottleneck is not merely a problem to fix, it is the highest-leverage point in the entire system.

The counterintuitive part: making non-bottleneck steps more efficient actually makes things worse. If your sales team closes faster but the bottleneck is legal contract review, you've just created a bigger pile-up upstream of legal. Efficiency gains before the bottleneck produce inventory accumulation, not output. Efficiency gains after the bottleneck produce idle capacity and wasted investment.

Bottlenecks also migrate. When you fix the current constraint, the system immediately develops a new one. This is not failure. It is the normal progression of improvement. The goal is to continuously identify and exploit the current constraint, then elevate it, then find the next one.

## When to Use It

Use this model when you're:
- A project is running late despite everyone appearing busy
- You've added resources but throughput hasn't improved
- You want to know where to invest to grow revenue or capacity fastest
- Diagnosing why a process has unpredictable cycle times

**Don't use it when:** the system has multiple truly parallel outputs with no shared resources. In that case, each parallel track has its own bottleneck and must be analyzed separately.

## The Walkthrough

### Step 1: Define the goal metric
What does the system exist to produce? Revenue closed, features shipped, patients treated, orders fulfilled. Every subsequent step is evaluated against this metric. Efficiency in sub-processes that don't affect this metric is noise.

### Step 2: Map the full process flow
Trace the end-to-end process from input to output. List every stage where work waits, accumulates or requires a human decision. If you cannot map it, you cannot find the constraint. A simple swimlane diagram or list of stages with their average cycle time and queue depth is sufficient.

### Step 3: Find where work accumulates
The bottleneck is always upstream of the largest pile of waiting work. Ask: where is the biggest backlog? Where do people say "we're waiting on X"? Where is utilization closest to 100%? That stage is your current constraint.

### Step 4: Exploit before you elevate
Before adding resources to the constraint, squeeze maximum throughput from what it already has. Eliminate anything the constraint does that a non-constraint could do instead. Reduce setup time, defects, rework and interruptions at the constraint. This is exploitation. Only after exploitation is exhausted do you invest in elevating (adding capacity at the constraint).

### Step 5: Identify what moves next
Once the constraint is resolved, immediately ask: where is the new pile-up forming? The system will tell you within one cycle. Re-run steps 2-4 on the new constraint.

## Example

**Decision:** A B2B software company has 12 sales reps but only closes 8 deals per month. They want to hire 4 more reps.

**Applying Bottlenecks:**

Map the process: lead generation, qualification call, demo, proposal, legal review, signature, onboarding.

Measure queue depth at each stage: 200 leads in qualification, 45 demos scheduled, 31 proposals sent, 28 in legal review, 8 signed per month. Legal review has a 3-week average cycle time with one in-house lawyer.

The bottleneck is legal, not sales. Adding 4 reps will increase demos and proposals, pushing 40+ deals into legal simultaneously and stretching cycle time to 6+ weeks. Close rate falls, pipeline ages out and reps get demoralized.

Exploit first: standardize contract terms to reduce negotiation time by 60%, allow reps to send pre-approved MSA templates on sub-threshold deals. This alone could lift closed deals to 14/month. Then evaluate whether to hire a second lawyer or use outside counsel for overflow. Only after legal is no longer the bottleneck does it make sense to hire more reps.

## Chains Well With

- **Feedback Loops** (`/feedback-loops`): The bottleneck determines the speed of every reinforcing loop in the system. Fix the bottleneck to accelerate the flywheel.
- **Algorithms** (`/algorithms`): Most process algorithms are designed to hide bottlenecks through parallelism. Understanding why helps you spot when an algorithm is papering over a constraint rather than eliminating it.
- **Scale** (`/scale`): As systems scale, bottlenecks shift. What constrains a 10-person team is different from what constrains a 200-person team. Anticipate the next constraint before hitting it.
- **Diminishing Returns** (`/diminishing-returns`): Investing in non-bottleneck capacity produces diminishing returns immediately. The model tells you why and where to stop.

## Go Deeper

- Eliyahu Goldratt, *The Goal*
- Eliyahu Goldratt, *The Theory of Constraints*
- Gene Kim et al., *The Phoenix Project* (fictional but operational)
