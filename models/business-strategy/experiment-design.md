---
name: Experiment Design
slug: experiment-design
category: business-strategy
source: "Scientific method; Karl Popper, falsifiability (1934); W. Edwards Deming, plan-do-study-act cycle"
difficulty: advanced
decision_types: [product, strategy, risk]
chains_well_with: [assumption-mapping, build-measure-learn, mvp, innovation-accounting, a-b-testing]
opposite_of: gut-feel-decision
---

# Experiment Design

> A structured protocol for converting a business assumption into a testable hypothesis, running the cheapest valid test and interpreting results to make a go/no-go decision.

## What It Is

Experiment design in a business context is the discipline of testing assumptions before committing resources, using the scientific method adapted for the speed and constraints of business. The core components are: a hypothesis (a falsifiable statement predicting an outcome), a test (the method that generates the evidence) and success criteria (defined in advance so you can't move the goalposts).

Business experiment design catalogs distinct experiment types ranging from five-minute customer interviews to multi-month pilot programs. The key insight is that different assumptions require different experiment types. Testing whether a problem exists requires discovery interviews. Testing whether customers will pay requires a smoke test or pre-sale. Testing whether a channel converts requires a landing page experiment. Matching test type to assumption type is the core skill.

The failure mode this model corrects is "fake validation": running experiments that feel rigorous but don't actually test the critical assumption. The most common example is the demo: showing customers a polished prototype and asking "would you use this?" generates social politeness, not purchase intent. A pre-sale landing page with a real checkout generates a signal you can actually believe.

## When to Use It

Use this model when you're:
- Facing a high-stakes decision with significant uncertainty
- About to commit budget to building, hiring or entering a market
- Running a quarterly product planning cycle and want to structure your discovery sprint
- Evaluating two competing strategic directions with unclear evidence
- Building a culture of evidence-based decision making in a team

**Don't use it when:** The cost of the experiment exceeds the cost of just trying the thing. Sometimes building is the fastest test.

## The Walkthrough

### Step 1: Write the hypothesis in standard form

Use this template: "We believe [specific customer] will [observable behavior] because [reason]. We will know this is true when [measurable outcome] is achieved within [time or volume constraint]."

The observable behavior must be an action, not an attitude. "Customers like it" is not a hypothesis. "25% of visitors who see the pricing page will click 'start trial'" is a hypothesis.

### Step 2: Classify the assumption type

Four types drive different test choices:
- Desirability: do customers want this? (use: interviews, landing pages, pre-sales, shadow tests)
- Viability: does the economic model work? (use: financial modeling, pricing tests, cohort analysis)
- Feasibility: can we build and deliver it? (use: prototypes, concierge, technical spikes)
- Adaptability: do external factors permit it? (use: regulatory research, market sizing, competitive analysis)

### Step 3: Select the test type by evidence strength vs. cost

Tests exist on a spectrum. Discovery interviews are cheap but weak signal (customers tell you what they think they want). A/B tests with real purchase decisions are stronger signal but more expensive. Concierge MVPs (manual delivery of the service) are expensive to run but generate the richest learning. Map where your assumption falls on importance vs. evidence (from assumption mapping) to decide how strong your test needs to be.

### Step 4: Define success criteria before running the test

Write: "If [metric] reaches [threshold] with [sample size], the assumption is validated. If it falls below [floor], we invalidate the assumption and reconsider the model." This prevents post-hoc rationalization. If you don't pre-define the pass threshold, every result feels like partial validation.

### Step 5: Control for confounds

Ask: what else could explain the result besides the assumption being true? A high conversion rate on a landing page could mean the offer is compelling or it could mean your existing network is unusually supportive. A low interview score could mean the problem isn't real or the framing was wrong. Design tests to isolate the variable you're testing.

### Step 6: Run the test with minimum viable effort

The goal is signal, not perfection. A Wizard of Oz test (simulating automated functionality manually) is often faster and cheaper than building the real thing and generates equivalent learning about customer behavior.

### Step 7: Interpret and log findings

After the test: did you hit the success criteria? What did you learn beyond the binary outcome? What new assumptions did this test surface? Log the experiment with hypothesis, method, results and decision. This prevents your team from re-running the same experiments twelve months later.

## Example

**Decision:** A team wants to validate demand for an AI-powered competitive intelligence tool for B2B sales teams before building a six-month MVP.

**Applying Experiment Design:**
- Hypothesis: "Sales directors at Series B-D B2B SaaS companies (50-500 employees) will pay $500/month for automated competitive battlecard generation. We will know this is true when 10 qualified prospects pre-pay for a 3-month pilot within 30 days."
- Assumption type: primarily desirability (will they pay?) and viability ($500/mo covers costs?).
- Test selected: pre-sale with a Figma mockup demo call and a Stripe payment link. No product is built.
- Success criteria defined: 10 pre-payments at $500. Below 5 invalidates the assumption at this price point.
- Confound control: exclude the founder's own network from the test cohort. Source leads from cold outbound to ensure the signal is repeatable.
- Result: 7 pre-payments in 30 days, 3 of which requested a lower price tier of $200/month. The binary test "failed" but the data supports a revised hypothesis: demand exists at $200/month, not $500. The team re-runs the viability test with the lower price and adjusts the cost model before building.

## Chains Well With

- **Assumption Mapping** (`/assumption-mapping`): Assumption mapping identifies what to test. Experiment design specifies how to test it.
- **Innovation Accounting** (`/innovation-accounting`): Use innovation accounting to track experiment results across a portfolio of tests and decide when to pivot vs. persevere.
- **Build-Measure-Learn** (`/build-measure-learn`): The build-measure-learn loop is the operational rhythm. Experiment design is the protocol for each cycle.

## Go Deeper

- Karl Popper, *The Logic of Scientific Discovery* (1934): falsifiability as the standard for meaningful hypotheses
- W. Edwards Deming, *Out of the Crisis* (1982): plan-do-study-act as the original structured learning cycle
- Gothelf, J. & Seiden, J. (2013). *Lean UX*. O'Reilly.
