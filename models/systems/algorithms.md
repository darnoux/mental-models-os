---
name: Algorithms
slug: algorithms
category: systems
source: "Al-Khwarizmi, 9th century; Alan Turing, On Computable Numbers (1936)"
difficulty: intermediate
decision_types: [strategy, product, organizational, hiring]
chains_well_with: [emergence, bottlenecks, feedback-loops, irreducibility, scale]
opposite_of: intuition
---

# Algorithms

> A defined, repeatable sequence of steps that reliably transforms a specific input into a desired output, eliminating variance and replacing judgment for decisions that recur in predictable form.

## What It Is

An algorithm is a recipe for decision-making. It specifies: given these inputs, follow these steps in this order to produce this output. The value of an algorithm is not that it produces better individual decisions than expert judgment in every case. The value is that it produces consistent, auditable, scalable decisions that do not degrade with fatigue, bias or variation in who is applying them.

Research in clinical psychology, hiring and financial forecasting has found repeatedly that simple algorithmic models outperform expert human judgment in domains where the inputs are quantifiable and outcomes are measurable. The reason is not that experts lack knowledge. It is that experts are inconsistent: they apply different weights to the same information depending on whether it's Monday or Friday, whether they're in a good mood and how the last case they saw was framed. Algorithms have no such variance.

The deeper insight is about when to use algorithms vs. when not to. Algorithms work when: the decision recurs frequently, the relevant inputs are observable and quantifiable, the goal is well-defined and historical data exists to calibrate the output. Algorithms fail when: the situation requires genuine creativity or judgment about novel situations, the inputs are qualitative or highly contextual or the cost of a wrong but consistent decision exceeds the cost of human inconsistency.

## When to Use It

Use this model when you're:
- Designing a process that will be executed many times by different people and must be consistent
- Evaluating decisions that feel intuitive but are actually pattern-matching on recurrent inputs
- Diagnosing whether a bottleneck comes from variable human judgment that could be systematized
- Deciding how to scale a quality-dependent process without adding proportional headcount

**Don't use it when:** you're dealing with genuinely novel situations, when the emotional and relational dimensions of a decision are irreducible or when the inputs required by the algorithm cannot be reliably gathered.

## The Walkthrough

### Step 1: Determine if this decision is algorithmizable
The test: has this exact type of decision recurred before? Are the inputs observable before the decision is made? Is there a way to measure whether the output was correct after the fact? If yes to all three, the decision is a candidate for an algorithm. If no to any, human judgment remains necessary.

### Step 2: Map the inputs that actually predict the output
List everything a skilled human considers when making this decision. Then ask: which of these inputs actually improved the decision historically and which are noise that feels important? Historical data is the only way to answer this cleanly. Regression, simple scoring rubrics or even structured analysis of past cases can reveal which inputs carry real predictive weight.

### Step 3: Define the decision rules explicitly
Write the algorithm out as IF-THEN rules or a weighted scoring model. Be specific enough that two different people applying it to the same inputs produce the same output. Test it on historical cases. Where it diverges from expert judgment on cases where the outcome is known, investigate: did the expert see something the algorithm missed or did the expert make a mistake the algorithm would have avoided?

### Step 4: Identify where judgment must remain
No algorithm covers every edge case. Define the conditions under which a human override is appropriate and what authority level that requires. The override should be the exception, not the default. An algorithm that is routinely overridden by judgment is not an algorithm: it is a checklist that people ignore.

### Step 5: Build in a feedback mechanism
Algorithms go stale when the underlying environment changes. Build a review cadence: every N decisions or every quarter, compare algorithm outputs to outcomes and recalibrate. The algorithm should improve over time as more data accumulates and as edge cases reveal gaps in the original specification.

## Example

**Decision:** A VC firm's deal flow has grown to 400 applications per quarter. Two partners are spending 3 days per week on initial screening. They want to know if they should hire a junior analyst or systematize the screening.

**Applying Algorithms:**

Algorithmizable: yes. The inputs are observable before the decision (founder background, market size, product stage, revenue metrics). Outcomes are measurable (did the company raise a Series A within 3 years). The decision recurs frequently.

Predictive inputs: the partners analyze their last 5 years of data. The inputs that predicted "worthy of partner time": founder has built and sold a company before, revenue is over $30K/month or NPS over 70, market size over $500M TAM, team includes a technical co-founder. Inputs they thought mattered but didn't: deck design quality, number of advisors, company age.

Algorithm: score each inbound on 5 binary criteria. Score 4+: auto-schedule first call. Score 3: junior analyst does 30-minute diligence and makes a recommendation. Score 2 or below: auto-decline with template response.

Override conditions: any warm referral from a current portfolio founder, regardless of score, gets a first call.

Feedback mechanism: quarterly calibration. Review all auto-declines where the company subsequently raised capital (a measurable false negative). Adjust scoring thresholds accordingly.

Result: screening time drops 70%, partners spend time only on deals that clear the bar, and junior analyst time is focused on judgment-heavy diligence rather than binary initial screens.

## Chains Well With

- **Emergence** (`/emergence`): Algorithms are local rules deployed at scale. Their aggregate effect is emergent behavior. Designing an algorithm without modeling its emergent properties produces surprises.
- **Bottlenecks** (`/bottlenecks`): Algorithmic decisions process faster than human judgment. If a judgment step is the bottleneck, algorithmizing it can dramatically increase system throughput.
- **Feedback Loops** (`/feedback-loops`): Algorithms without feedback loops drift from optimal over time. The feedback loop recalibrates the algorithm as the environment changes.
- **Irreducibility** (`/irreducibility`): Irreducibility marks the boundary where algorithms end and judgment begins. Some decisions contain genuinely irreducible complexity that algorithms cannot capture.

## Go Deeper

- Daniel Kahneman, *Noise* (why human judgment is inconsistent and algorithms help)
- Paul Meehl, *Clinical vs. Statistical Prediction*
- Brian Christian and Tom Griffiths, *Algorithms to Live By*
