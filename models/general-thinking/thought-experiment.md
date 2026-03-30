---
name: Thought Experiment
slug: thought-experiment
category: general-thinking
source: "Galileo Galilei; Albert Einstein; John Rawls"
difficulty: intermediate
decision_types: [strategy, product, ethics, innovation, policy]
chains_well_with: [first-principles, inversion, second-order]
opposite_of: pure-empiricism
---

# Thought Experiment

> Build a mental laboratory where you can test ideas under conditions that don't exist yet, or can't be safely created.

## What It Is

A thought experiment is a structured act of imagination: you construct a hypothetical scenario, impose constraints and reason through what would logically follow. Unlike empirical experiments, you don't need equipment, budget or time. Unlike abstract theorizing, you are working with concrete scenarios rather than general principles. The result is a kind of low-cost simulation that can reveal implications, test consistency or generate insights unavailable through direct observation.

The method has an illustrious track record. Einstein imagined riding alongside a beam of light and discovered that Newtonian mechanics couldn't account for what he observed, which led directly to special relativity. Newton imagined a cannon on a mountaintop firing horizontally and derived the concept of orbital mechanics. Rawls asked what principles you would choose if you didn't know your place in society, and built an entire theory of justice from the answer.

What makes thought experiments productive rather than merely speculative is structure. You must define the scenario precisely enough that different people reasoning through it would reach similar conclusions. Vague scenarios produce vague insights. A well-designed thought experiment constrains what you're allowed to assume and forces the logic to do all the work.

## When to Use It

Use this model when you're:
- Evaluating a decision whose consequences won't be visible for months or years
- Testing whether a principle you hold is consistent when applied to edge cases
- Exploring a product or business model that doesn't exist yet
- Trying to understand an opponent's strategy by reasoning from their position

**Don't use it when:** The scenario is so far from reality that the constraints of the thought experiment don't hold in practice. A thought experiment that ignores the relevant friction, cost or human behavior of the real situation produces elegant but useless conclusions. Always check: what real-world factor would break this reasoning if I introduced it?

## The Walkthrough

### Step 1: Define what you want to learn
A thought experiment has a question it's trying to answer. State it precisely. Not "how would our product work at scale?" but "if we had 10x our current customers tomorrow, which part of our system would fail first and why?" The more specific the question, the more useful the experiment.

### Step 2: Construct the scenario with explicit constraints
Define the hypothetical situation in detail. Specify what is different from reality and what is held constant. Name the constraints: "assume unlimited budget but the same team size." "Assume the technology exists but the customer behavior is exactly as it is today." Constraints are what make the reasoning tractable and the conclusions meaningful.

### Step 3: Reason through the scenario step by step
Work through what would logically happen, in sequence. Don't jump to conclusions. Trace the chain of causes and effects as if you were narrating events as they unfold. At each step, ask: given what's been established so far, what must follow? Where are there multiple possible outcomes and which is most likely given the constraints?

### Step 4: Identify what the scenario reveals
Step back and ask: what does this thought experiment tell you that you didn't know before? There are four types of answers: it confirms your intuition (the logic supports what you believed), it challenges your intuition (the logic leads somewhere you didn't expect), it reveals a hidden assumption (the scenario only works if you accept something you hadn't made explicit) or it exposes a gap (you can't complete the reasoning because you're missing a key fact).

### Step 5: Test the conclusion against reality
Take what the thought experiment revealed and ask: what would be true in the real world if this conclusion is correct? Is there any evidence for or against it? Can you run a small empirical test to validate the key assumption? The thought experiment generates the hypothesis. Reality tests it.

## Example

**Decision:** A B2B software company is considering making its entire product free and monetizing through a professional services layer. The CEO wants to test this logic before running a real experiment.

**Applying the Thought Experiment:**

Question: if the product were free tomorrow, what would actually happen to revenue, growth and unit economics over 12 months?

Scenario construction: assume all current customers are on free tier immediately. New customers can sign up with no friction. Professional services (implementation, training, custom integrations) are priced at a 40% margin. Hold team size constant. Assume sales team shifts from product sales to services sales.

Reason through: Month 1, existing customers stop paying. Revenue drops to near zero. Services revenue exists but is lumpy and requires a different sales motion. Inbound signups increase because free removes barrier. But free users don't have urgency to implement. Implementation rate drops because there's no payment commitment.

Month 3: large backlog of free signups who aren't using the product. Services team is selling to a small subset. CAC for services deals is high because you're selling services to people who haven't experienced the product. Churn rate for free tier is unknowable in this scenario because "churn" means something different.

Month 6: you've built a two-speed business. High volume, low-engagement free tier. Small, high-touch services business. The services business is profitable but small. The free tier is a distribution mechanism that isn't converting to revenue.

What this reveals: the model only works if free product usage reliably generates services demand. That's an assumption, not a certainty. The hidden assumption is that the product is compelling enough to drive implementation without a payment commitment. That's the hypothesis that needs to be tested empirically.

Test: run a 60-day pilot offering free access to 20 qualified prospects who previously dropped off due to price. Track implementation rate and services conversion. That data tells you whether the thought experiment's key assumption holds.

## Chains Well With

- **First Principles** (`/first-principles`): First principles generates the building blocks of a solution. Thought experiments test how those building blocks behave when assembled and run under specific conditions.
- **Inversion** (`/inversion`): Run the thought experiment in reverse: construct the scenario where everything goes wrong and reason through how it happens. This combines inversion's failure-finding with thought experiment's structured reasoning.
- **Second-Order Thinking** (`/second-order`): Thought experiments are a natural vehicle for second-order thinking. The scenario gives you a concrete situation; second-order thinking traces the downstream effects within it.

## Go Deeper

- Albert Einstein's collected thought experiments, summarized in *Einstein: His Life and Universe* by Walter Isaacson
- John Rawls, *A Theory of Justice* (the veil of ignorance as a political thought experiment)
- Galileo Galilei, *Dialogues Concerning Two New Sciences* (falling bodies thought experiment, 1638)
- Derek Parfit, *Reasons and Persons* (philosophical thought experiments on identity and ethics)
