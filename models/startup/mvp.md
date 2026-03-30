---
name: Minimum Viable Product
slug: mvp
category: startup
source: "Frank Robinson (coined the term, 2001); Toyota Production System; scientific method"
difficulty: beginner
decision_types: [product, strategy, risk]
chains_well_with: [build-measure-learn, customer-development, assumption-mapping, experiment-design, vpc]
opposite_of: big-bang-launch
---

# Minimum Viable Product

> The smallest product that allows a team to collect the maximum amount of validated learning about customers with the least effort.

## What It Is

An MVP is not a rough draft of a product. It is an experiment designed to test the most critical assumptions about a business model as cheaply as possible. The purpose is to generate learning, not to please customers or demonstrate craft. This distinction matters enormously: teams that build "minimum" products to satisfy stakeholders build miniaturized full products. Teams that build MVPs to generate evidence build the smallest thing capable of answering a specific question.

Frank Robinson coined the term in 2001, and the operational concept connects directly to Toyota's lean thinking: build only what's needed to generate learning, discard what doesn't generate value. The most famous MVPs were not software products: Dropbox's MVP was a demo video. Zappos's MVP was buying shoes from local stores and reselling them at retail price. Airbnb's MVP was a website with three air mattresses in the founders' apartment. All three tested a critical assumption (that customers would pay for the thing) without building the infrastructure to deliver it at scale.

The concept corrects two failure modes: building too much before testing (wasting months on features nobody wants) and building so little that there's nothing real to test (prototypes that generate politeness, not truth).

## When to Use It

Use this model when you're:
- Starting a new product or feature and facing pressure to build the full vision
- Deciding how much to invest in a concept before you have customer evidence
- Planning a go-to-market timeline and need to sequence releases against learning goals
- Debating internally whether to add features to an already-planned release

**Don't use it when:** The product requires a minimum level of completeness to generate valid signal (some medical devices, financial instruments or network products need critical mass before generating meaningful data). Also don't use it as an excuse for shipping buggy, broken products to paying customers.

## The Walkthrough

### Step 1: Write the riskiest assumption you're testing

An MVP without a specific hypothesis is a prototype, not an experiment. Write: "We believe [customer segment] will [behavior] because [reason]." The behavior must be observable and ideally involve commitment (sign up, pay, refer a friend, return).

### Step 2: Choose the MVP type that tests that assumption

Different assumptions require different MVP types:
- **Smoke test / landing page:** Tests whether customers express interest before anything is built. "Reserve your spot" with a real email capture.
- **Concierge MVP:** Deliver the service manually to a small group. Tests whether the value proposition works without testing scalability.
- **Wizard of Oz:** Product looks automated; humans run it behind the scenes. Tests customer acceptance of the experience.
- **Prototype / mockup test:** Tests whether customers understand and want the workflow before implementation.
- **Single-feature product:** Strips everything except the core value-creating action. Tests whether that core action generates retention.
- **Pre-sale:** Customers pay before the product exists. The strongest demand signal.

### Step 3: Define what "done" looks like for the MVP

An MVP without exit criteria runs forever. Write: "We will run this MVP with [X] customers over [Y] time period. If [metric] hits [threshold], we proceed. If it doesn't, we stop or pivot."

### Step 4: Build only what's needed for the test

List every feature or element you plan to include. For each one: does removing it make the test invalid? If no, remove it. If yes, keep it. Be ruthless. The average team includes 60% more than is necessary for the test.

### Step 5: Expose the MVP to real customers (not friends, not your team)

The test population matters as much as the test design. Friends and colleagues give you social validation, not market signal. Your target customer segment, with no prior relationship to you, tells you whether the product stands on its own.

### Step 6: Measure against your pre-defined hypothesis threshold

Did the MVP generate the behavior you hypothesized? At the threshold you set? Interpret the result against the hypothesis, not against your expectations. If the threshold isn't met, that's valuable learning, not failure. What specifically didn't happen, and why?

### Step 7: Decide: build on, pivot or kill

Strong validation: the evidence supports continued investment. Define the next assumption to test and the next MVP. Weak validation: some signal but not enough. Refine the hypothesis or the MVP design. Invalidation: the assumption doesn't hold. Use pivot-or-persevere to decide the next move.

## Example

**Decision:** A team wants to build a SaaS platform for freelance contract negotiation. Full build estimate: 6 months and €150,000.

**Applying the MVP:**
- Riskiest assumption: freelancers will pay to have an AI review and redline client contracts before signing.
- MVP type chosen: concierge. A lawyer and the founding team manually review contracts submitted via a Typeform, return marked-up PDFs via email within 24 hours. No platform built.
- Price point: €49 per review. Payment via Stripe link in confirmation email.
- Success criteria: 30 paid reviews in 60 days with a >40% return rate (same customer submits a second contract).
- Build effort: Typeform (2 hours), Stripe link (30 minutes), email templates (1 hour). Total: one afternoon.
- Result: 18 paid reviews in 60 days. Below the 30-review threshold. But 12 of the 18 asked about a monthly subscription. This generates a new hypothesis: the market wants unlimited reviews on retainer, not pay-per-contract. Next MVP: test a €150/month unlimited plan on the same concierge model.

## Chains Well With

- **Build-Measure-Learn** (`/build-measure-learn`): The MVP is the artifact used in the "Build" step of the loop. The two models are inseparable.
- **Customer Development** (`/customer-development`): Customer development informs what assumption the MVP should test. Discovery interviews define the hypothesis; the MVP tests it.
- **Experiment Design** (`/experiment-design`): Experiment design provides the protocol for selecting the right MVP type and defining success criteria.

## Go Deeper

- Robinson, F. (2001): coined the term "minimum viable product" at SyncDev
- Cooper, B. & Vlaskovits, P. (2010). *The Entrepreneur's Guide to Customer Development*. Self-published.
- Fitzpatrick, R. (2013). *The Mom Test*: how to get honest feedback when testing assumptions
