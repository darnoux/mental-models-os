---
name: Churn
slug: churn
category: systems
source: "Systems Dynamics; SaaS business modeling"
difficulty: beginner
decision_types: [strategy, product, pricing, investment]
chains_well_with: [feedback-loops, compounding, critical-mass, equilibrium, regression-mean]
opposite_of: compounding
---

# Churn

> The rate at which a system loses existing members, customers or resources is a structural constraint that determines whether growth compounds or cancels out.

## What It Is

Churn is the percentage of customers, users, employees or any stock who leave in a given period. At 10% monthly churn, you lose and must replace your entire customer base every 10 months just to stand still. At 2% monthly churn, your base compounds meaningfully even with modest acquisition. The difference in these two worlds is not a tactical problem: it is a structural difference in whether the business can exist at scale.

The reason churn matters beyond the obvious revenue impact: churn is the most honest signal you have about whether you're delivering value. Customers who are getting genuine value don't leave. A high churn rate is not a retention problem, it's a product-market fit problem disguised as a retention problem. Every retention tactic you apply to a high-churn product (discounts, re-engagement emails, loyalty programs) is treating the symptom. The signal is telling you that the core value proposition is insufficient for the customers you're acquiring.

The less obvious insight: in a growing system, churn interacts with compounding. A company growing 30% per year with 25% annual churn is roughly flat in value delivered. A company growing 30% per year with 5% annual churn is building a compounding asset. The growth rate is the same. The outcome after 5 years is entirely different.

## When to Use It

Use this model when you're:
- Evaluating a subscription or recurring revenue business for investment or comparison
- Diagnosing why a business is growing in new customers but not in revenue or engagement
- Deciding where to allocate between acquisition and retention spending
- Assessing the long-term viability of a cohort of customers

**Don't use it when:** the business model is transactional with no expectation of repeat purchase. Churn as a metric only makes sense when there's a recurring or ongoing relationship to lose.

## The Walkthrough

### Step 1: Calculate your actual churn rate by cohort
Aggregate churn rates hide the structure. Break down by acquisition cohort: customers acquired in month X, what percentage are still active at month 3, 6, 12? Plot the survival curves. If month-3 retention is 80% but month-12 retention is 30%, the problem is in months 4-12. If month-1 retention is already 60%, the problem is in the first 30 days. The cohort curve tells you where in the lifecycle to intervene.

### Step 2: Separate avoidable from natural churn
Not all churn is preventable. Some customers have naturally completed use cases (project-based software). Some leave due to company closure or acquisition. Natural churn sets a floor you cannot improve past. Avoidable churn is everything above that floor: customers who left because the product didn't solve their problem, who found a better alternative or who weren't the right fit to begin with.

### Step 3: Diagnose the cause category
Run exit interviews or analyze behavioral data before churned customers left. Cluster the reasons into categories: didn't achieve value (product-market fit problem), found a better option (competitive problem), couldn't figure out how to use it (onboarding problem), no longer need the category (ICP problem). Each cause requires a completely different response.

### Step 4: Calculate the LTV impact of a 1-percentage-point improvement
LTV = ARPU / churn rate. At $100/month ARPU and 10% monthly churn, LTV is $1,000. At 9% monthly churn, LTV is $1,111. At 5% monthly churn, LTV is $2,000. Model the compounding impact of churn reduction over 3 years. This anchors how much investment in retention is justified and whether improving churn or acquisition is the higher-leverage problem.

### Step 5: Intervene at the correct lifecycle point
From step 1, you know where churn is highest in the cohort curve. From step 3, you know why. Match the intervention to the cause and the timing. Don't build a loyalty program if churn is highest in month 1 due to onboarding failure. Don't rebuild onboarding if churn is happening at month 9 due to a competitor with a better feature.

## Example

**Decision:** A project management SaaS has 15% monthly churn and is debating whether to invest in a customer success team or in product development.

**Applying Churn:**

Cohort analysis: month-1 retention is 85% (good). Month-3 is 60%. Month-6 is 35%. Month-12 is 20%. Churn is not in the first month. It spikes between months 3 and 6.

Avoidable vs. natural: exit survey shows 8% churned due to company changes (natural). 7% said the product didn't keep up with their growing team's needs (product scaling problem). 3% found a specific alternative feature they couldn't live without. 2% budget.

Cause category: this is primarily a product-market fit problem at the growth stage. Teams start in the product, it works for small teams, but as they scale past 15-20 people they hit limitations and switch to a more robust alternative.

LTV impact: at $60/month ARPU, 15% monthly churn gives LTV of $400. At 8% monthly churn, LTV doubles to $750. At scale, this is the difference between a $40M and $75M ARR business with the same number of customers.

Decision: invest in product development specifically on the scaling features that are causing month 3-6 churn, not in a customer success team. Customer success will identify the problem but cannot fix it. The problem is not onboarding or engagement: it's product capability. Re-evaluate the CS investment decision in 6 months once product improvements are shipped and cohort curves are re-measured.

## Chains Well With

- **Feedback Loops** (`/feedback-loops`): High churn creates a vicious feedback loop: you acquire customers, churn forces re-acquisition at high cost, budget is diverted from product, product falls behind, churn worsens.
- **Compounding** (`/compounding`): Low churn is what converts growth into compounding. Churn is the primary enemy of compounding in any recurring revenue business.
- **Critical Mass** (`/critical-mass`): In network products, churn above a threshold prevents reaching critical mass regardless of acquisition. The retention floor and the critical mass threshold define a solvable or unsolvable growth equation.
- **Equilibrium** (`/equilibrium`): Stable churn is the system finding equilibrium between the value delivered and the value the customer needs. Persistent high churn signals the equilibrium is in a bad place.

## Go Deeper

- David Skok, "SaaS Metrics 2.0" (forentrepreneurs.com, foundational frameworks)
- Patrick Campbell, "The SaaS Churn Bible" (ProfitWell)
- Brian Balfour, cohort analysis writing (reforge.com)
