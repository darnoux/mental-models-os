---
name: Randomness
slug: randomness
category: mathematics
source: "Probability Theory; Blaise Pascal and Pierre de Fermat (1654); Kolmogorov axioms (1933)"
difficulty: intermediate
decision_types: [investment, strategy, risk, product, hiring]
chains_well_with: [regression-mean, sampling, margin-of-safety, surface-area, irreducibility]
opposite_of: determinism
---

# Randomness

> Many outcomes that appear to result from skill, strategy or structure are substantially or entirely determined by random variation, and humans systematically confuse luck with ability in both directions.

## What It Is

Randomness is the presence of variation that is not caused by any variable you can observe, measure or control. It is not merely "unknown causes." True randomness is variation that is, in principle, unpredictable for a given outcome even with complete information about the system. The radioactive decay of a single atom. The path of a molecule in Brownian motion. Many financial price movements. The timing of a specific customer's decision to buy.

The human problem with randomness is not mathematical: we can compute probabilities correctly. The problem is psychological. We are pattern-matching machines. We evolved to find signal in noise. When an outcome is random, we manufacture explanations anyway. A trader who made 30% last year "has a system." A startup that succeeded "had a great strategy." A team that won "worked harder." Some of this is true. But when outcomes involve substantial randomness, observed success is a mix of genuine skill and good luck, and we have no reliable way to know the ratio from the outcome alone.

The strategic implication goes in two directions. Against you: you will attribute more skill to successful outcomes than they warrant, which leads to overconfidence and under-preparation for failure modes. For you: if you set up enough at-bats in positive-expected-value situations, randomness will eventually produce some large wins even with modest average skill. Persistence, diversification and repeated exposure to favorable random draws are rational strategies under genuine uncertainty.

## When to Use It

Use this model when you're:
- Evaluating whether a recent success or failure tells you something reliable about skill or strategy
- Designing a portfolio approach to decisions under high uncertainty
- Assessing whether a pattern in data is real or just noise
- Deciding how to respond to a streak of good or bad outcomes

**Don't use it when:** the domain is one with strong, consistent signal. A surgeon's complication rate over 5,000 procedures is not dominated by randomness. A company's 10-year financial trajectory is not mostly random. In low-noise, high-skill domains, outcomes are meaningful signals.

## The Walkthrough

### Step 1: Estimate the signal-to-noise ratio in this domain
How much of the observed variance in outcomes is explained by factors you can observe vs. random variation? Research on mutual fund performance suggests that most year-to-year variation is noise: the majority of managers do not outperform consistently. Research on surgeon outcomes suggests a strong signal: surgeon-specific complication rates are stable over time. Locate your domain on this spectrum before interpreting any single outcome.

### Step 2: Apply the counterfactual test
The randomness test: could the same process have produced a very different outcome? If yes, the outcome carries limited information about the process. A coin flip strategy that happened to win 3 times tells you nothing about whether the strategy is good. An entrepreneur who picked a market that happened to grow 10x carries information about their judgment only if that growth was somewhat predictable. Ask what other outcomes were plausible given the same decisions.

### Step 3: Look for skill indicators that are separate from the outcome
Skill shows up in the process, not always in the outcome. In poker: the decision to call was correct given expected value even if the river card was unlucky. In business development: the targeting logic and personalization quality are skill signals independent of whether this specific deal closes. Identify the process-level indicators of skill that are visible before the random component resolves.

### Step 4: Adjust for sample size
Small samples in noisy domains are near-meaningless for skill assessment. One year of investment returns, one quarter of sales performance, one product launch. As sample size grows in a noisy domain, the true underlying skill level becomes visible through the noise. Ask: how many independent trials am I observing before drawing conclusions? For high-noise decisions, you need many more observations than intuition suggests.

### Step 5: Design for robustness to random downside, exposure to random upside
Once you've calibrated how much randomness is present, design your strategy accordingly. For decisions with high random variance: use small bets, diversify, build reserves to survive the random bad draws and avoid making irreversible commitments based on a single outcome. For opportunities with high random upside potential: maximize number of attempts in positive-expected-value situations, because enough random draws from a favorable distribution will produce large wins even with no special skill.

## Example

**Decision:** A founder reviews their first 3 months of outbound sales. Of 200 cold emails sent, 12 replied and 3 converted. One of those 3 was a deal 10x larger than the others. The team is debating whether to double down on outbound or whether this data is meaningful.

**Applying Randomness:**

Signal-to-noise: outbound cold email has moderate-to-high noise at small samples. A 6% reply rate and 1.5% conversion rate have wide confidence intervals over 200 emails. The large deal may be genuine product-market fit signal or may be random: a decision-maker who happened to be evaluating solutions that week, a competitor who happened to have failed them recently.

Counterfactual test: is there a plausible world where those same 200 emails produce 1 reply and 0 conversions? Yes. Is there a world where they produce 20 replies and 8 conversions? Yes. The outcome is within normal variance for a new cold email sequence. It is not a strong signal in either direction.

Process skill indicators: what can be evaluated independently of outcome? Message personalization quality, targeting precision (did the ICP criteria select decision-makers vs. influencers), subject line engagement rates, meeting-to-proposal conversion ratio. These are process signals that will show up before sample size resolves the outcome noise.

Sample size: 200 emails is too small to distinguish a genuinely good sequence from a lucky one. Industry benchmarks suggest needing 500-1,000 sends before confidence intervals on conversion rate are tight enough to make strategic decisions.

Design for randomness: send the next 500 with systematic A/B variation on messaging, track process metrics (reply rate by ICP segment, meeting show rate, proposal conversion) separately from outcome metrics (deals closed). At 700 total, the signal will be distinguishable from noise. Until then, optimize the process rather than reacting to outcomes.

## Chains Well With

- **Regression to the Mean** (`/regression-mean`): Regression to the mean is caused by randomness. Understanding randomness explains why extreme outcomes are followed by more moderate ones.
- **Sampling** (`/sampling`): Sampling determines how much data you need before random noise averages out and the underlying signal becomes visible.
- **Margin of Safety** (`/margin-of-safety`): Randomness creates variance. Margin of safety protects against the downside of that variance. The two models define the problem and the practical response.
- **Surface Area** (`/surface-area`): Maximizing opportunity surface area is a strategy for converting positive randomness into expected value. More attempts in favorable situations means more exposure to positive random draws.

## Go Deeper

- Nassim Taleb, *Fooled by Randomness*
- Leonard Mlodinow, *The Drunkard's Walk: How Randomness Rules Our Lives*
- Michael Mauboussin, *The Success Equation: Untangling Skill and Luck in Business, Sports and Investing*
