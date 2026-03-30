---
name: Value Proposition Canvas
slug: vpc
category: business-strategy
source: "Value Proposition Design (2014); Clayton Christensen, Jobs-to-be-Done theory; Peter Drucker on customer value"
difficulty: intermediate
decision_types: [product, strategy, communication]
chains_well_with: [bmc, customer-development, jobs-to-be-done, mvp, assumption-mapping]
opposite_of: feature-driven-roadmap
---

# Value Proposition Canvas

> A structured tool for achieving fit between what a product does and what customers actually want, built around jobs, pains, gains and the solutions that address them.

## What It Is

The Value Proposition Canvas zooms into two blocks from the Business Model Canvas: the Customer Profile and the Value Map. The Customer Profile has three parts: Jobs (what customers are trying to accomplish, functionally, socially and emotionally), Pains (obstacles, risks and negative outcomes they want to avoid) and Gains (outcomes and benefits they want to achieve). The Value Map also has three parts: Products and Services (what you offer), Pain Relievers (how you reduce or eliminate pains) and Gain Creators (how you produce outcomes customers want).

"Fit" occurs when your Value Map addresses the most important Jobs, Pains and Gains in the Customer Profile. The canvas distinguishes between problem-solution fit (your VP addresses real needs) and product-market fit (customers respond at scale). It is a tool for reaching the first kind before burning resources on the second.

The critical discipline is starting with the Customer Profile without reference to your product. Most teams do this backwards: they describe a product, then rationalize a customer profile to fit it. That produces a canvas that reflects internal assumptions, not external reality.

## When to Use It

Use this model when you're:
- Designing a new product and want to root features in validated customer needs
- Rewriting messaging or positioning that isn't converting
- Entering a new segment and needing to understand how their jobs differ from your current customers
- Running discovery interviews and need a framework to structure what you learn
- Deciding which features to cut from an overloaded roadmap

**Don't use it when:** You already have strong evidence of fit (high retention, low churn, organic referrals). At that stage, optimize execution rather than reexamine fit.

## The Walkthrough

### Step 1: Select one specific customer segment

Do not mix segments on one canvas. Pick the single segment that matters most right now. Write a one-sentence description: role, company type, context. The canvas breaks down when it tries to represent "all customers."

### Step 2: Map Customer Jobs (before mentioning your product)

List everything this customer is trying to do in the context relevant to your business. Separate three types:
- Functional jobs: practical tasks ("track project status across five clients")
- Social jobs: how they want to appear to others ("look competent to my CEO")
- Emotional jobs: how they want to feel ("not be anxious about missing a deadline")

Then rank by importance. Ask: which job, if left undone, causes the most pain?

### Step 3: Map Pains (with specificity)

Pains are not the absence of gains. They are friction, risk and negative outcomes the customer actively wants to avoid. For each pain, note: how severe is it? How frequently does it occur? Ask:
- What wastes their time or money?
- What makes them feel bad?
- What risks do they fear (financial, social, technical)?
- What's blocking them from getting a job done?

Avoid vague pains like "it's too complicated." Get to: "I have to export data manually every Monday morning and it takes 90 minutes."

### Step 4: Map Gains (distinguishing must-have from nice-to-have)

Gains are outcomes and benefits the customer wants. Not everything is equally important. Four levels apply: required gains (minimum expected), expected gains (normal standard), desired gains (would love but don't expect) and unexpected gains (would delight). Ask:
- What would make their job easier?
- What performance level would satisfy them?
- What would make them look good to their boss?

### Step 5: Build the Value Map from the Customer Profile

Now look at your product or proposed solution. For each pain in the Customer Profile, ask: does your product relieve this? How explicitly? For each gain, ask: does your product create this? Then list your products and services in terms of how they address specific pains and gains, not in terms of features.

### Step 6: Assess fit

Draw explicit lines from Pain Relievers to specific Pains. Draw lines from Gain Creators to specific Gains. Count how many important pains and gains are addressed. If your VP strongly addresses the top three pains and top two gains of the most important jobs, you have a plausible fit hypothesis. If you're addressing minor pains and generic gains, you have a positioning problem.

### Step 7: Identify the riskiest assumption

Every line you drew is an assumption until tested. Mark the three connections that have the least evidence. These become your first experiments.

## Example

**Decision:** A B2B SaaS company is building an AI writing assistant for enterprise procurement teams.

**Applying the VPC:**
- Customer Segment: Procurement managers at mid-market manufacturers (100-500 employees) who write RFPs and vendor contracts.
- Jobs: Write RFPs that attract quality vendor responses (functional); ensure contract terms protect the company from risk (functional); be seen as strategic rather than administrative (social); not feel exposed when something goes wrong (emotional).
- Pains: Spend 60% of time on repetitive language copy-pasted from old RFPs; legal reviews take 2+ weeks and create bottlenecks; miss compliance requirements because they're buried in policy documents.
- Gains: First-draft RFPs that need minimal editing; auto-flagged compliance gaps; a paper trail that shows due diligence.
- Value Map: The AI tool relieves the "repetitive copy-paste" pain directly (pain reliever). It creates the "auto-flagged compliance gaps" gain. But the team realizes they haven't addressed the 2-week legal review bottleneck at all, which customers rated as their highest-severity pain. This gap drives a product decision: they need a legal review integration or a way to reduce legal involvement, not just better writing assistance.

## Chains Well With

- **Business Model Canvas** (`/bmc`): The VPC provides the evidence base for the VP and Customer Segments blocks of the BMC. Run VPC first on your target segment, then populate the BMC.
- **Customer Development** (`/customer-development`): Use the VPC as your interview guide. Run customer development interviews to populate the Customer Profile with real observations rather than assumptions.
- **MVP** (`/mvp`): Once fit is hypothesized on the VPC, use the MVP model to design the smallest product that tests whether the fit holds in the market.

## Go Deeper

- Christensen, C. (1997). *The Innovator's Dilemma*: the jobs-to-be-done framing underlying the customer profile
- Moesta, B. & Spiek, C. (2014). *The Jobs-to-be-Done Handbook*. The Re-Wired Group.
- Drucker, P. (1954). *The Practice of Management*: early articulation of the customer value creation imperative
