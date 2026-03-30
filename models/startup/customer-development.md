---
name: Customer Development
slug: customer-development
category: startup
source: "Scientific method applied to business; Peter Drucker on customer understanding; The Four Steps to the Epiphany (2005)"
difficulty: intermediate
decision_types: [product, strategy, communication]
chains_well_with: [vpc, mvp, build-measure-learn, product-market-fit, jobs-to-be-done, assumption-mapping]
opposite_of: build-it-and-they-will-come
---

# Customer Development

> A four-phase process for getting out of the building and validating that a customer segment, problem and solution exist before building, scaling or selling at scale.

## What It Is

Customer development is a counter to the product development process: while the engineering team is building in parallel, the founders simultaneously run a process of discovering, validating and testing customers, their problems and the proposed solution in the real world. The core discipline is that product intuitions are hypotheses, not facts, and hypotheses must be tested with real customers before being encoded in product or strategy. Peter Drucker articulated the underlying principle decades earlier: the purpose of a business is to create a customer, and you cannot do that without understanding what the customer actually values.

The four phases are: Customer Discovery (do the problem and customer exist as hypothesized?), Customer Validation (can you build a repeatable, scalable sales model?), Customer Creation (create end-user demand) and Company Building (transition from startup to company). The first two phases are explicitly about testing and potentially invalidating the business model. The second two are about scaling what was validated.

The famous instruction is "get out of the building." No amount of internal analysis substitutes for direct customer conversations. The failure mode it corrects is the "false positive" startup: a team that is certain they understand the customer because they've talked to colleagues, advisors and investors, all of whom said "great idea," none of whom are the target customer.

## When to Use It

Use this model when you're:
- Considering building a new product and haven't yet validated the problem with target customers
- Wondering why your product isn't growing despite good features
- Writing a sales playbook and unsure how to articulate value to different buyer types
- Entering a new market segment or geography
- Running a go-to-market strategy for a pivot

**Don't use it when:** You have overwhelming evidence of product-market fit (high NPS, low churn, strong organic growth). At that stage, customer development shifts to retention and expansion interviews rather than discovery.

## The Walkthrough

### Step 1: Write your hypotheses before talking to anyone

Before any interview, write down: who exactly is the target customer (role, company type, context), what is the problem you believe they have, how severe is it, how are they solving it today and why is that insufficient? These are your starting hypotheses. The interviews test them, not confirm them.

### Step 2: Identify who to talk to (and who not to)

Your first interviews should be with people who exhibit the behavior you're targeting, not people who fit your demographic description. If you're building for procurement managers who struggle with contract compliance, find procurement managers who have actively complained about contract compliance in online forums, reviews or industry communities. People with a live problem are more useful than people who might have the problem.

Avoid: friends, family, colleagues, warm intros from investors (they may soften feedback), and people who agreed immediately when you pitched the idea (they may be people-pleasers).

### Step 3: Conduct problem interviews (not solution pitches)

The goal of the first round of interviews is to understand the customer's world, not to validate your solution. Use the Mom Test principles (Rob Fitzpatrick): ask about past behavior, not future hypotheticals. "Tell me about the last time you dealt with a compliance issue in a contract" generates truth. "Would you use a tool that auto-flagged compliance issues?" generates politeness.

Interview guide:
- "Walk me through how you currently handle [problem area]."
- "What's the hardest part of that process?"
- "Tell me about the last time [problem] happened. What did you do?"
- "How much time does this take you? What does it cost when it goes wrong?"
- "What have you tried to fix it? Why didn't those solutions work?"

### Step 4: Listen for the signal in what they don't say

The most valuable customer development data often comes from what customers consider too obvious to mention. If they say "of course we always do X before Y," that X-before-Y sequence may be a constraint your product is violating. If multiple people mention the same workaround, that workaround describes both the problem and the standard of comparison.

### Step 5: Synthesize across at least 15 interviews

Single interviews produce anecdotes. Patterns across 15-20 interviews produce insights. Look for: which problems came up unprompted in more than 50% of interviews? What workarounds are universal? What outcomes were most emotionally charged? Update your hypothesis document after each batch of five interviews.

### Step 6: Move to solution interviews only after validating the problem

Once you have strong evidence that the problem is real, severe and unsolved, introduce your proposed solution. This is not a sales pitch. It is a test. Show the concept, prototype or description and ask: "Does this address the problem you described? What would have to be true about this for you to use it?" Pay close attention to anything that generates hesitation.

### Step 7: Define the transition to customer validation

You've completed customer discovery when: you can articulate the customer segment, problem and buying process with specificity, at least three target customers have said they would pay for a solution like yours and you have a clear hypothesis about what the minimum viable product needs to do. Now test whether you can repeatedly find and close that customer: customer validation.

## Example

**Decision:** A team believes HR directors at fast-growing tech startups are struggling to maintain culture during hypergrowth.

**Applying Customer Development:**
- Hypotheses: HR directors at 50-200 person tech startups feel culture dilution during rapid hiring; they don't have tools to measure culture in real time; they'd pay for a culture analytics product.
- Interviews (20 HR directors, sourced from LinkedIn outreach): 85% validated that culture dilution is a concern. But the trigger event is not "rapid hiring" broadly; it's specifically the first remote hire or the first hire in a new country.
- Unexpected finding: HR directors are not the decision maker. They can champion the tool but procurement requires CFO sign-off above €2,000/year. This means two distinct customer development tracks: HR director (user buyer) and CFO (economic buyer).
- Revised hypothesis: the product needs a value frame that works for both HR (culture metrics) and CFO (cost of bad hires, retention rates). The original single-buyer assumption was wrong.
- Outcome: no prototype has been built. The team has spent 3 weeks and €0 on development. They have invalidated two major assumptions and refined their go-to-market model before writing a line of code.

## Chains Well With

- **Value Proposition Canvas** (`/vpc`): Customer development interviews populate the Customer Profile section of the VPC with real observations rather than assumptions.
- **MVP** (`/mvp`): Customer validation (phase 2) of customer development uses MVPs to test whether you can repeatably sell.
- **Product-Market Fit** (`/product-market-fit`): Customer development is the process; product-market fit is the destination. You run customer development until you achieve fit.

## Go Deeper

- Blank, S. (2005). *The Four Steps to the Epiphany*. Cafepress.
- Blank, S. & Dorf, B. (2012). *The Startup Owner's Manual*. K&S Ranch.
- Fitzpatrick, R. (2013). *The Mom Test*. Self-published.
- Drucker, P. (1954). *The Practice of Management*: early articulation of understanding customers before building products
