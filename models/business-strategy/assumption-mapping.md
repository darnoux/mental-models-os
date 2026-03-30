---
name: Assumption Mapping
slug: assumption-mapping
category: business-strategy
source: "Karl Popper, falsifiability principle (1934); Testing Business Ideas (2019); scientific method"
difficulty: intermediate
decision_types: [strategy, product, risk, investment]
chains_well_with: [bmc, vpc, experiment-design, build-measure-learn, mvp, pre-mortem]
opposite_of: analysis-paralysis
---

# Assumption Mapping

> A technique for surfacing the hidden beliefs underneath a business idea and ranking them by importance and evidence so you know exactly what to test first.

## What It Is

Every business model, strategy or product decision rests on a stack of assumptions: that the customer has this problem, that they'll pay this price, that you can acquire them through this channel, that your cost structure allows a margin. Assumption mapping makes these invisible beliefs visible, then prioritizes them on a two-axis grid: how important is this assumption to the model's success, and how much evidence do you currently have for it?

The key insight is that most teams test what's easy to test rather than what's most critical. A startup can run 50 usability tests on a feature while leaving completely unvalidated the assumption that anyone would pay for the product at all. Assumption mapping forces you to attack your most dangerous unknowns first.

The method pairs directly with the Business Model Canvas: each block in the canvas contains assumptions, and you can systematically extract and map them before a single line of code is written or a dollar is spent.

## When to Use It

Use this model when you're:
- Kicking off a new product or venture and need to sequence your validation work
- Preparing to pitch investors and want to pre-empt the hard questions
- Running a quarterly strategy review and want to surface what you're betting on
- Deciding which experiments to run with limited time and budget
- Post-mortems: identifying which assumption failure caused the outcome

**Don't use it when:** You already have strong market data or you're optimizing an existing, validated business model. At that stage, analytics and A/B testing replace assumption mapping.

## The Walkthrough

### Step 1: Extract assumptions from the business model

Start with your BMC or strategy document. For each block, ask "what would have to be true for this to work?" Generate assumptions without judging them yet. Typical categories:
- Desirability: customers have this problem; they prefer our solution to alternatives; they'll switch from current behavior
- Viability: customers will pay this price; the unit economics work; the revenue model sustains the business
- Feasibility: we can build this; we can acquire the key resource; the partnership will work
- Adaptability: regulations won't block us; the market is large enough; timing is right

Aim for 20-40 raw assumptions before filtering.

### Step 2: Rewrite each assumption as a falsifiable statement

Vague assumptions are untestable. "Customers want a better experience" is not an assumption you can test. "85% of our target customers are currently using spreadsheets to track X and find it painful enough to pay $50/month for an alternative" is testable. For each assumption, ask: what evidence would prove this wrong?

### Step 3: Place assumptions on the importance/evidence grid

Draw a 2x2. X-axis: evidence (low to high). Y-axis: importance (low to high).
- High importance, low evidence (top-left): critical unknowns. Test these first.
- High importance, high evidence (top-right): validated strengths. Protect these.
- Low importance, low evidence (bottom-left): deprioritize. Don't waste experiments here.
- Low importance, high evidence (bottom-right): monitor but don't obsess.

### Step 4: Score importance honestly

Importance means: if this assumption is wrong, the business model fails or requires fundamental change. Ask for each assumption: "If we discovered today that this is false, would we continue on this path?" If no, it's high importance. Teams routinely underrate assumptions that feel embarrassing to admit (e.g., "we assume people will change their behavior").

### Step 5: Design experiments for your top three critical unknowns

For each critical assumption (high importance, low evidence), design the cheapest, fastest test that would give you meaningful signal. Match test type to assumption type: interviews for desirability, landing pages for demand, financial modeling for viability, prototypes for feasibility.

### Step 6: Update the map as evidence accumulates

Assumption maps go stale fast. After each experiment, move assumptions based on new evidence. A critical unknown with strong evidence becomes a validated foundation. A validated assumption that new information undermines becomes a crisis to address immediately.

## Example

**Decision:** A team is building a B2B platform that connects corporate L&D teams with independent executive coaches.

**Applying Assumption Mapping:**
- They extract 28 assumptions from their BMC.
- The team initially wants to test the coach onboarding flow first (because it's built and they're excited about it).
- Mapping reveals their top-left critical unknowns: (1) L&D teams have budget authority to engage coaches outside their vendor list; (2) corporate procurement will approve a platform with individual contractor coaches; (3) coaches want a platform relationship rather than direct client relationships.
- All three are high importance, zero evidence. If any is false, the two-sided marketplace doesn't work.
- The team runs 15 discovery calls with L&D managers before writing more code. They discover assumption 1 is partially false: budget exists but must route through HR, adding a second buyer persona they hadn't modeled. Assumption 3 is false for experienced coaches but true for coaches with under 5 years experience. This reshapes their target segment before they've spent on development.

## Chains Well With

- **Experiment Design** (`/experiment-design`): Assumption mapping tells you what to test. Experiment design tells you how to test it rigorously.
- **Business Model Canvas** (`/bmc`): Use the BMC as your assumption extraction source. Each block is a structured prompt for surfacing beliefs.
- **Pre-mortem** (`/pre-mortem`): Run a pre-mortem after mapping to stress-test: "if this venture failed, which assumption was wrong?" The overlap reveals your blindspots.

## Go Deeper

- Karl Popper, *The Logic of Scientific Discovery* (1934): falsifiability as the standard for meaningful hypotheses
- IDEO Design Kit: Assumption-based testing methods
- Christensen, C. (1997). *The Innovator's Dilemma*: the importance of surfacing and testing assumptions early
