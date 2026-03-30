---
name: Sampling
slug: sampling
category: mathematics
source: "Statistics; Karl Pearson and Ronald Fisher, sampling theory (early 20th century)"
difficulty: intermediate
decision_types: [strategy, product, hiring, investment, risk]
chains_well_with: [randomness, regression-mean, algorithms, surface-area, margin-of-safety]
opposite_of: null
---

# Sampling

> Any conclusion drawn from a subset of a population is only as reliable as the sample size, the selection method and the degree to which the sample represents the underlying population.

## What It Is

Sampling is how we learn about things we cannot observe in their entirety. You cannot talk to every customer, test every decision, read every relevant document or wait for every possible outcome. You sample: you observe a subset and draw inferences about the whole. The validity of those inferences depends entirely on the quality of the sample.

There are two fundamental failure modes. First: small samples. Random variation is not averaged out in a small sample. Three customer interviews, five sales calls, one quarter of financial data: all produce conclusions with enormous uncertainty bands that intuition systematically ignores. Second: biased samples. Even a large sample is useless if it systematically over or under-represents parts of the population. Surveys that only reach people who answer surveys, user interviews that only include power users, A/B tests that only run during peak hours, reviews that only reflect customers who care enough to write them: all produce confidently wrong conclusions.

The invisible failure mode is survivorship bias: a specific form of sampling bias where you only observe the survivors (successes, winners, persisting companies) and draw conclusions about the full distribution from what is actually a heavily filtered subset. The businesses you see thriving represent a sample in which all the failures have been removed. The strategies that "worked" are a sample in which all the identical strategies that failed are invisible.

## When to Use It

Use this model when you're:
- Drawing conclusions from customer research, user interviews or sales data
- Interpreting A/B test results and deciding whether findings are reliable
- Making hiring decisions based on a small number of interviews
- Using case studies or success stories to guide strategy

**Don't use it when:** you actually have complete data (a census rather than a sample). If you have all the data, sampling considerations don't apply. Focus on the quality of the data itself.

## The Walkthrough

### Step 1: Define the population you're sampling from
The population is everything you want to draw conclusions about. If you're trying to understand all potential customers, the population is all potential customers. If you're trying to understand why enterprise customers churn, the population is churned enterprise customers. Confusion between the sample and the population is the source of most sampling errors. Name the population precisely before evaluating any sample.

### Step 2: Identify selection biases in how the sample was gathered
Who ended up in the sample and who didn't? Were there systematic reasons that certain members of the population were more likely to be included? Surveys favor people who respond to surveys (engaged, opinionated, with time). Customer interviews favor customers who agreed to an interview (usually successful users or very unhappy ones). Sales pipeline data favors deals that reached the stage where data was captured. List the selection mechanisms and their likely biases.

### Step 3: Check for survivorship and availability bias
What is missing from the sample because it didn't survive or isn't available? Failed experiments that weren't written up. Companies that went bankrupt before they could be studied. Customers who churned silently without giving feedback. Candidates who didn't apply. Strategies that were abandoned without data. The absence of data is itself data. Estimate what the invisible part of the population looks like and how it would change your conclusions.

### Step 4: Evaluate sample size relative to expected variance
The sample size you need depends on how variable the underlying population is and how precise your conclusion needs to be. High-variance populations (diverse customer segments, volatile markets) need larger samples. Low-variance populations (homogeneous groups, stable processes) need smaller ones. The rule of thumb: you need roughly 30+ observations before normal distribution approximations apply and hundreds before estimating rare events reliably. Calculate whether your current sample size can support the precision of the conclusion you're drawing.

### Step 5: State conclusions with calibrated confidence
Do not strip the sample quality information out of your conclusions. Instead of "customers prefer option A," say "in our sample of 23 power users who agreed to be interviewed, 18 expressed preference for option A. This sample likely over-represents engaged users. Confidence in this as a signal for the broader user base is moderate." This preserves the information content without false precision. Decisions made on this basis are better decisions than those made on stripped-down confident claims.

## Example

**Decision:** A product team conducted 10 user interviews after a major feature release. 8 of 10 users said they loved the new feature. The team is debating whether to double down on this direction for the next quarter.

**Applying Sampling:**

Population: all users of the product, current and future.

Selection bias in the sample: users were recruited from the in-app "would you like to give feedback?" prompt. This selects for users who are engaged enough to respond to prompts, have strong opinions about the product and have time to talk. Silent churned users are absent. New users who haven't formed opinions are absent. Users who use the product minimally are likely absent.

Survivorship: the 10 users interviewed are all current users. If the feature was off-putting enough to cause churn, the churned users are invisible in this sample. The 8/10 positive response is drawn from a population with negative responders potentially removed by churn.

Sample size vs. variance: the product has 3,400 active users with diverse use cases. 10 interviews is less than 0.3% of active users. For a high-variance user base, this is insufficient to draw confident quantitative conclusions. It is sufficient to generate qualitative hypotheses that need validation.

Calibrated conclusion: "Among 10 engaged users who opted into feedback, 8 expressed positive sentiment about the new feature. This is consistent with the feature being well-received, but does not rule out significant dissatisfaction among less-engaged users or among users who may have churned. Recommend: (a) run a quantitative in-app survey to all active users to get a larger, less-biased sample; (b) review churn data from the two weeks post-release; (c) use the 10 interviews as qualitative input only."

Decision: the team should run the quantitative validation before committing the full next-quarter roadmap to this direction. The qualitative signal is useful for generating hypotheses; the decision requires better-sampled confirmation.

## Chains Well With

- **Randomness** (`/randomness`): Sampling and randomness interact directly. In noisy domains, larger samples are needed to distinguish signal from random variation. Understanding randomness helps calibrate required sample size.
- **Regression to the Mean** (`/regression-mean`): Small samples produce extreme observations that will regress toward the true mean with more data. Both models warn against drawing strong conclusions from limited observations.
- **Algorithms** (`/algorithms`): Algorithms are built from samples of historical data. A biased training sample produces a biased algorithm. Sample quality is one of the most important inputs to algorithmic decision-making.
- **Margin of Safety** (`/margin-of-safety`): When sample quality is poor and conclusions are uncertain, a larger margin of safety compensates for the unreliability of the evidence. The two models work together under conditions of limited data.

## Go Deeper

- Darrell Huff, *How to Lie with Statistics* (sampling errors in practice)
- Nate Silver, *The Signal and the Noise* (separating real signal from noise in small samples)
- Richard Feynman (on cargo cult science: the importance of sampling all relevant data, not just confirming data)
