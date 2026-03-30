---
name: Availability Bias
slug: availability-bias
category: psychology
source: "Amos Tversky & Daniel Kahneman (1973); Daniel Kahneman - Thinking, Fast and Slow (2011)"
difficulty: beginner
decision_types: [risk, strategy, hiring, investment, product]
chains_well_with: [confirmation-bias, anchoring, loss-aversion, pre-mortem, base-rates]
opposite_of: reference-class-forecasting
---

# Availability Bias

> The tendency to assess the likelihood or importance of an event based on how easily examples come to mind, rather than on statistical frequency or objective evidence.

## What It Is

Availability bias (or the availability heuristic) occurs when the mind substitutes "how easily can I recall an example of this?" for "how common is this actually?" Events that are vivid, recent, emotionally charged or personally experienced feel more common and more probable than they statistically are. Events that are abstract, distant or unreported feel rarer and less probable than they are.

Tversky and Kahneman demonstrated this by asking people whether more words in English start with the letter K or have K as the third letter. Words starting with K come to mind more easily; three-letter K words are harder to generate. Most people answer K-first is more common. It is not.

In business, availability bias shapes risk perception constantly. A founder who recently read about a startup that failed due to a co-founder dispute becomes irrationally concerned about co-founder disputes. A team that experienced one high-profile competitor launch overweights competitive threats in their planning. Investors who've seen several AI failures recently underweight AI opportunities. The most recent, vivid or emotionally resonant data drives decisions regardless of its statistical representativeness.

## When to Use It

Use this model when you're:
- Assessing risk for a new venture or investment
- Running a competitive analysis and noticing your concerns are driven by specific news events
- Making a hiring decision after a recent bad hire has made you over-cautious
- Writing a market forecast and noticing your numbers cluster around recent events
- Prioritizing product risks in a roadmap after a specific incident

**Don't use it when:** The recent event is actually a leading indicator of a real trend. Sometimes vivid recent data is statistically significant, not just memorable. The model prompts you to check, not to dismiss.

## The Walkthrough

### Step 1: Identify the judgment being made and the examples informing it

Write down: what is the probability or importance estimate you're forming? Then ask: what specific examples or stories am I drawing on? List them. This makes the availability pool visible.

### Step 2: Ask: are these examples representative or just memorable?

For each example in your availability pool: is it statistically representative of the population, or is it memorable for non-statistical reasons (it was dramatic, it was recent, it personally affected you, it was widely covered in media)? Airplane crashes, startup failures and fraud cases are dramatically overrepresented in people's mental availability pools relative to their actual frequency.

### Step 3: Find the base rates

The debiasing technique for availability bias is reference class forecasting: instead of estimating from available examples, look up the actual statistical frequency. If you're estimating the probability of a co-founder dispute causing company failure, don't estimate from the three stories you remember. Find the actual data on co-founder splits across a large population of startups.

Ask: is there a study, database or industry dataset that gives the actual frequency of the event I'm assessing?

### Step 4: Check for systematic gaps in your availability pool

Availability bias has a second effect: events that are under-reported or not personally salient are systematically underweighted. Slow, undramatic, common failures (gradual market share erosion, slow customer dissatisfaction, incremental team morale decline) are invisible in the availability pool. They kill more companies than the dramatic failures but receive less attention.

Ask: what risks are not generating stories or media coverage that might be equally or more important?

### Step 5: Widen your sample deliberately

Run a structured search for examples beyond your natural availability pool. If you're estimating market risks, read about failures from industries adjacent to yours, not just your own. If you're estimating talent risks, look at retention data from comparable-stage companies, not just the departures you personally remember. A wider sample reduces the distortion from any single memorable event.

### Step 6: Separate risk prioritization from risk amplification

After debiasing, re-rank risks based on objective frequency and impact. Ask: if I had no knowledge of any specific event and only had the base rate data, how would I rank these risks? Compare to your original ranking. Adjust.

## Example

**Decision:** A SaaS founder is writing a risk section of an investor update after reading three high-profile stories about B2B SaaS companies being displaced by cheaper AI alternatives in the past month.

**Applying Availability Bias:**
- Availability pool: three recent vivid stories of established SaaS companies losing revenue to AI alternatives. These stories are recent, dramatic and personally salient.
- Representative check: do three stories in one month represent the statistical reality of the AI displacement risk in B2B SaaS? The founder checks: across the 5,000+ B2B SaaS companies, how many have reported material revenue loss from AI substitutes in the past 12 months? She finds: approximately 45 public examples, concentrated in specific categories (point solutions with thin data moats, consumer-adjacent products, high-volume content tools). Her category (sales workflow) has 4 public cases.
- Base rate: 4 displacement cases out of approximately 200+ sales workflow SaaS companies = approximately 2% observed displacement rate over 12 months. The risk is real but much smaller than the availability pool suggested.
- Systematic gap: while obsessing over AI displacement, she hasn't risk-assessed slow acquisition growth, which her own cohort data shows is the actual leading risk for her business.
- Revised risk ranking: acquisition efficiency is the priority risk (base rate data: most Series A SaaS failures stem from CAC/LTV deterioration, not category disruption). AI displacement is a monitored risk, not an immediate threat. Risk section updated accordingly.

## Chains Well With

- **Confirmation Bias** (`/confirmation-bias`): Availability bias and confirmation bias reinforce each other: memorable confirming examples come to mind easily and feel like evidence. Debiasing both requires explicit reference to base rates and disconfirming data.
- **Pre-mortem** (`/pre-mortem`): A pre-mortem forces you to generate a wider set of failure scenarios, including the slow-motion and non-dramatic failures that availability bias hides.
- **Anchoring** (`/anchoring`): Vivid available examples often become implicit anchors. A recent competitive entry becomes the reference point for evaluating all competitive threats.

## Go Deeper

- Tversky, A. & Kahneman, D. (1973). "Availability: A Heuristic for Judging Frequency and Probability." Cognitive Psychology.
- Kahneman, D. (2011). *Thinking, Fast and Slow*. Farrar, Straus and Giroux, Chapter 12.
- Lovallo, D. & Kahneman, D. (2003). "Delusions of Success." Harvard Business Review.
