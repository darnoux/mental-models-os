---
name: Innovation Accounting
slug: innovation-accounting
category: startup
source: "W. Edwards Deming, plan-do-study-act cycle (1950s); Toyota Production System; applied by lean startup methodology"
difficulty: advanced
decision_types: [strategy, product, investment, risk]
chains_well_with: [build-measure-learn, pivot-or-persevere, experiment-design, innovation-funnel, product-market-fit]
opposite_of: vanity-metrics
---

# Innovation Accounting

> A measurement framework for startups and innovation teams that tracks validated learning rather than vanity metrics, allowing teams to demonstrate real progress even when traditional accounting shows only losses.

## What It Is

Innovation accounting addresses a fundamental problem: traditional financial accounting measures the outputs of a working business model. Early-stage ventures don't have a working model yet. Measuring revenue, profit or user growth at this stage produces "vanity metrics": numbers that go up and feel good but don't tell you whether the business is fundamentally sound.

The innovation accounting framework tracks three things instead: the learning milestones that reduce uncertainty in the model, the rate at which the team is moving through build-measure-learn cycles and whether the key indicators are moving in the right direction as the model is refined. The goal is to separate two types of progress: product development progress (are we building?) and business model progress (is our model working?).

The framework creates accountability for the right things in an exploration context. A team can show a board or investor: "We had 12 critical assumptions at the start of the quarter. We've validated 7 and invalidated 3. The 3 invalidations led to specific model changes. Here's the current state of our model and our next 3 experiments." This is more meaningful than "we added 4 features and got 200 signups."

## When to Use It

Use this model when you're:
- Managing a team or portfolio where traditional revenue metrics aren't yet meaningful
- Reporting to investors or stakeholders on the progress of an early-stage venture
- Running quarterly reviews for an innovation team inside a larger organization
- Deciding how to allocate time and budget across multiple unproven initiatives
- Detecting whether a team is actually learning or just executing

**Don't use it when:** Your business model is validated and you're scaling. At that point, traditional financial metrics (CAC, LTV, MRR, churn) are the right measures.

## The Walkthrough

### Step 1: Define your learning milestones

A learning milestone is a specific assumption that moves from unvalidated to validated (or invalidated). Write out the top 10 assumptions in your model (from your assumption map). Each one is a potential learning milestone. For each, define: what evidence would validate it? What evidence would invalidate it?

Example learning milestones: "Validate that target customers have the problem we described (evidence: 70% of discovery interviews confirm problem severity)." "Validate that customers will pay €X/month (evidence: 5 pre-sales at full price with no discount)."

### Step 2: Establish a baseline with current metrics

Before you start testing, measure the current state of your key leading indicators: activation rate, day-7 retention, conversion from free to paid, average revenue per account. This is your baseline. All future iterations are tested against this baseline. Without a baseline, you can't tell if you're improving.

### Step 3: Design experiments that move specific metrics

For each experiment you run, specify in advance: which metric are we trying to move? By how much? Within what time frame? This connects experiments to model progress rather than running experiments for their own sake.

### Step 4: Build a "cohort-by-cohort" view

Track every iteration of the product as a separate cohort. Compare: did cohort 2 (after the product change) have better activation than cohort 1? Did cohort 3 have better retention? If each cohort shows improvement on the metric that experiment was designed to move, that is demonstrable progress. If cohorts are not improving, the experiments are not working or are testing the wrong thing.

### Step 5: Decide the "engine of growth" being optimized

Three engines of growth can be tracked: sticky (high retention keeps growing the installed base), viral (each new customer brings more customers, coefficient > 1) and paid (lifetime value > customer acquisition cost). Innovation accounting means tracking the specific metric that measures your engine: for sticky, track retention rate; for viral, track viral coefficient; for paid, track CAC vs. LTV ratio. You cannot optimize what you haven't named.

### Step 6: Report progress as assumption portfolio state

In investor or board updates, frame progress as: "We started this quarter with X unvalidated assumptions in our top-10. We now have Y validated and Z invalidated. The invalidations led to [specific model changes]. Our current model has the following remaining critical unknowns: [list]. Next quarter's experiments target: [list]."

This creates a transparent, honest picture of where you are in the validation journey.

### Step 7: Recognize when you've exhausted optimization

If three full build-measure-learn cycles against the same metric fail to show improvement, you are not facing an optimization problem. You are facing a pivot decision. Innovation accounting makes this visible: if your baseline conversion is 2% and after three experiments it's still 2%, the metric is not responding to product changes. The assumption underlying the metric may be wrong.

## Example

**Decision:** An innovation team inside a large insurance company is building a digital broker platform. The CFO wants to see "business results."

**Applying Innovation Accounting:**
- The team defines 8 learning milestones for Q1: validate that independent brokers want a digital workflow tool; validate that compliance managers will approve a digital-first process; validate that brokers will pay €500/year; validate that the core workflow reduces processing time by 40%.
- Baseline metrics: zero (no product exists yet).
- Q1 experiments and outcomes: 20 discovery interviews validate broker desire for digital workflow (milestone 1 validated). Compliance manager interviews reveal a regulatory blocker: the process requires wet signatures for contracts above €50,000 (milestone 2 partially invalidated; working model requires hybrid digital/physical for large contracts). 5 of 8 brokers offered a pre-sale declined (milestone 3 invalidated: price sensitivity is higher than expected, €200/year is the right price). Concierge MVP reduced processing time by 55% (milestone 4 validated).
- Q1 learning report: 2 fully validated, 1 partially invalidated with a clear workaround, 1 invalidated with model implication (price €200 not €500).
- CFO receives a coherent map of validated assumptions and remaining unknowns, rather than a revenue number that would be meaningless at this stage.

## Chains Well With

- **Build-Measure-Learn** (`/build-measure-learn`): Innovation accounting provides the measurement structure for the Measure phase of each loop.
- **Pivot or Persevere** (`/pivot-or-persevere`): The cohort-by-cohort view and assumption portfolio state generated by innovation accounting are the primary inputs to the pivot-or-persevere decision.
- **Experiment Design** (`/experiment-design`): Each experiment should be designed to advance a specific learning milestone. Innovation accounting and experiment design form a closed loop.

## Go Deeper

- Deming, W. E. (1986). *Out of the Crisis*: the statistical process control and plan-do-study-act cycle that underpins innovation accounting
- Ohno, T. (1978). *Toyota Production System*: the lean thinking foundation
- Croll, A. & Yoskovitz, B. (2013). *Lean Analytics*. O'Reilly.
- McClure, D. (2007). "Startup Metrics for Pirates: AARRR." slideshare.net.
