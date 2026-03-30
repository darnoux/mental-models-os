---
name: Product-Market Fit
slug: product-market-fit
category: startup
source: "Andy Rachleff (concept origin, drawing on Don Valentine); Sean Ellis (40% test)"
difficulty: intermediate
decision_types: [strategy, product, investment]
chains_well_with: [customer-development, build-measure-learn, pivot-or-persevere, innovation-accounting, network-effects]
opposite_of: premature-scaling
---

# Product-Market Fit

> The state in which a product satisfies a strong market demand, evidenced by organic growth, high retention and customers who would be genuinely disappointed if the product disappeared.

## What It Is

Product-market fit (PMF) is the point at which a startup has found a customer segment that wants its product badly enough to use it repeatedly, pay for it and tell others about it without being asked. The concept, developed by Andy Rachleff drawing on Don Valentine's work at Sequoia, is captured simply as "being in a good market with a product that can satisfy that market." The important word is "market," not "customer." PMF is not one happy customer or a group of design partners. It is a repeatable pattern of adoption and retention across a definable segment.

Before PMF, startups should not scale marketing or sales. The primary activity is finding PMF through customer development cycles. After PMF, the constraint shifts from finding what works to scaling what works. Premature scaling (growing before PMF is achieved) is one of the most common and expensive startup mistakes: you build a sales team and marketing budget to acquire customers into a product that doesn't retain them.

Sean Ellis operationalized a measurement of PMF with a single survey question: "How would you feel if you could no longer use this product?" If more than 40% of respondents answer "very disappointed," you likely have PMF. Below 40% means you don't, regardless of what growth metrics say. This imperfect but useful threshold has been tested across hundreds of startups.

## When to Use It

Use this model when you're:
- Deciding whether to raise a growth round or hire a sales team (should have PMF first)
- Evaluating whether current retention numbers justify a marketing push
- Running a board meeting and needing to be honest about where you are in the journey
- Diagnosing why paid acquisition isn't converting into retained, paying customers
- Post-pivot: assessing whether the pivot has generated a new, better PMF signal

**Don't use it when:** You're pre-product. PMF is a measurement, not a design tool. Before you have product, use customer development and the VPC to design toward fit.

## The Walkthrough

### Step 1: Define what PMF would look like in your specific context

PMF signals differ by business type. For B2C consumer: DAU/MAU ratio above 50%, D7 retention above 30%, NPS above 50. For B2B SaaS: net revenue retention above 100%, time-to-value under 7 days, logo churn under 5% annually, organic/referral as the dominant acquisition source. Write your specific thresholds before measuring. Don't decide you have PMF after looking at the data.

### Step 2: Run the Sean Ellis survey

Send the PMF survey to users who have used the product at least twice in the last two weeks: "How would you feel if you could no longer use [product]?" Options: Very disappointed / Somewhat disappointed / Not disappointed (it isn't really that useful). Also ask: "What type of person do you think would benefit most from [product]?" and "What is the main benefit you receive from [product]?"

Threshold: 40%+ "very disappointed" = PMF signal. But the more valuable data is in the qualitative responses. The customers who answer "very disappointed" and articulate a specific, consistent reason are your true PMF cohort.

### Step 3: Analyze retention cohorts, not aggregate metrics

Aggregate metrics hide the truth. A product with 40% monthly churn growing at 30% monthly looks fine on a growth chart while it is actually burning through the market. Plot cohort retention curves: take every group of users who started in a given month and track the percentage still active 30, 60, 90 and 180 days later. A flattening retention curve (even at 20-30%) is a strong PMF signal. A retention curve that continues falling toward zero means no PMF for that cohort.

### Step 4: Find the PMF cohort within your user base

If overall PMF metrics are weak, look for sub-segments with strong metrics. Filter by: company size, industry, use case, geographic region, onboarding path, acquisition channel. You are looking for a segment where retention curves flatten, NPS is high and "very disappointed" scores exceed 40%. This is your beachhead segment. PMF may exist for a smaller, more specific market than you originally targeted.

### Step 5: Understand the mechanism of value

Ask your high-retention, high-NPS users directly: what specific problem does this solve for you? What would you do if it disappeared? What triggered you to try it? The answers reveal your core value proposition as customers actually experience it, which is often different from how you'd describe it internally.

### Step 6: Decide what to do with the signal

Strong PMF across a large segment: shift to scaling. Invest in acquisition, hire sales and expand GTM.
PMF in a narrow beachhead: focus on deepening retention and expansion in that segment before broadening. Resist the temptation to expand before you've fully won the beachhead.
Weak PMF overall: continue customer development and product iteration cycles. Do not scale acquisition.

## Example

**Decision:** A B2B project management tool for architecture firms has 200 customers but flat growth and 8% monthly churn.

**Applying the PMF framework:**
- Ellis survey sent to 180 users with 2+ logins in past 30 days. Result: 29% "very disappointed." Below the 40% threshold.
- Cohort analysis reveals: architecture firms under 20 employees have 72% 6-month retention. Firms over 50 employees have 31% 6-month retention.
- Qualitative analysis of "very disappointed" responses: 80% mention "the way it handles sub-contractor collaboration." This feature is used almost exclusively by small firms.
- PMF hypothesis: the product has strong PMF for architecture firms under 20 employees specifically around sub-contractor project handoff. The large-firm acquisition strategy is diluting the metrics of a genuine PMF signal.
- Decision: stop marketing to large firms. Focus sales and product development on small firms. Design the sub-contractor collaboration feature as the primary hook. Re-run Ellis survey in 90 days.

## Chains Well With

- **Customer Development** (`/customer-development`): Customer development is the process for finding PMF. PMF is the destination.
- **Pivot or Persevere** (`/pivot-or-persevere`): If PMF signals are weak after multiple build-measure-learn cycles, the pivot-or-persevere framework guides the next strategic decision.
- **Network Effects** (`/network-effects`): Some products only achieve PMF after reaching network density. Understand which type of network effect you need and what the critical mass threshold is.

## Go Deeper

- Rachleff, A. (2012). "Why You Should Find Product/Market Fit Before Sniffing Around For Venture Money." TechCrunch.
- Ellis, S. & Brown, M. (2017). *Hacking Growth*. Crown Business.
- Blank, S. (2005). *The Four Steps to the Epiphany*: customer development as the method for finding PMF
