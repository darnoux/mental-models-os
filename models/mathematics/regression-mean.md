---
name: Regression to the Mean
slug: regression-mean
category: mathematics
source: "Francis Galton, coined regression to mediocrity (1886)"
difficulty: intermediate
decision_types: [investment, strategy, hiring, product, risk]
chains_well_with: [equilibrium, randomness, sampling, margin-of-safety, feedback-loops]
opposite_of: compounding
---

# Regression to the Mean

> Extreme observations in any process containing randomness will tend to be followed by more moderate observations, not because of any intervention but because extreme outcomes require extreme luck that is unlikely to repeat.

## What It Is

Francis Galton first documented this phenomenon in the 1880s while studying the heights of parents and their children. Exceptionally tall parents tended to have children who were tall but less so. Exceptionally short parents had children who were short but less so. He called this "regression toward mediocrity." The modern term is regression to the mean.

The mechanism: any measurement is a combination of true underlying signal and random noise. An extreme measurement is usually extreme because the signal was high AND the noise happened to be extreme in the same direction. On the next measurement, the signal stays roughly the same but the noise reverts to its average. The result looks like a return toward the mean, even though nothing changed structurally.

The most dangerous application of this insight: when performance is extreme in either direction, any subsequent intervention will appear to have caused the reversion to mean, regardless of whether the intervention had any effect. A sports team performs catastrophically in one game, the coach gives a motivational speech, they perform better. The speech may have had zero effect: the team was due to mean-revert anyway. A manager praises top performers, they perform slightly worse next period. The praise did not cause the decline: regression did.

## When to Use It

Use this model when you're:
- Evaluating whether an intervention caused an improvement or whether mean reversion explains it
- Interpreting a run of exceptional or terrible performance from a person, team or product
- Making predictions about future performance based on past extreme observations
- Designing experiments and trying to distinguish real effects from statistical artifacts

**Don't use it when:** the signal is strong relative to noise, performance has been extreme consistently over many periods, or the extreme performance has a clear structural cause that persists. A consistently exceptional performer over 10 years is not exhibiting regression to the mean: they have a genuinely higher mean.

## The Walkthrough

### Step 1: Separate signal from noise in the observed data
Ask: how much variance in this metric is explained by genuine underlying ability or quality (signal) vs. random factors (noise)? High-noise environments: single sporting events, quarterly sales results, short-term stock prices. Lower-noise environments: multi-year investment track records, academic performance over semesters, long-run business unit results. The higher the noise fraction, the stronger the regression to mean will be.

### Step 2: Identify the true mean you're regressing toward
Every process has a central tendency. For a sales rep, it's their baseline close rate given their skill level and territory. For a product, it's the base engagement rate of its typical user. Regression is toward this long-run average, not toward the population average. A genuinely excellent salesperson will regress toward their own high mean after an exceptional quarter, not toward the average salesperson's mean.

### Step 3: Predict the magnitude of regression
The closer the observation is to the true mean and the higher the noise level, the more regression you should expect. An observation that is 3 standard deviations above the mean in a high-noise environment should regress substantially toward mean. An observation 0.5 standard deviations above mean in a low-noise environment will regress minimally.

### Step 4: Test whether an intervention had a real effect
The test: did performance after the intervention exceed what pure regression to mean would have predicted? If a terrible product quarter (noise-driven) is followed by an average quarter after a "fix," you cannot conclude the fix worked. You need to compare against a control group or against the mean-reversion baseline. Ask: what would have happened without the intervention? If the answer is "probably similar," the intervention is unproven.

### Step 5: Design decisions that account for regression
When selecting people, strategies or investments based on recent exceptional performance, discount that performance by the expected regression. If you're hiring based on a stellar quarter, ask what the candidate's long-run baseline is. If you're allocating budget to a channel that just outperformed, ask whether it has a structural reason for its high performance or whether it got lucky.

## Example

**Decision:** A VP of Sales reviews Q4 results. The top 3 reps crushed quota by 180%. The bottom 3 missed by 50%. She is considering promoting the top performers and putting the bottom performers on PIPs.

**Applying Regression to the Mean:**

Separate signal from noise: sales performance in a single quarter has high noise. Major deals can close or slip for reasons unrelated to rep quality (customer budget timing, competitor stumble, seasonal variation). Historical data shows that single-quarter rep performance correlates only moderately (r ~ 0.4) with performance in the following quarter.

True mean: look at 6-8 quarter rolling performance for each rep. The top 3 reps this quarter are consistently strong (average 120% of quota over 8 quarters). The bottom 3 are 85% average over 8 quarters. The extreme Q4 results are partially real (the good reps are genuinely better) and partially noise.

Magnitude of regression: the 180% result is ~3 standard deviations above the top reps' own mean of 120%. Expect Q1 performance to be considerably lower, probably back toward 120-130%, even with no change in rep quality or management action.

Intervention test: if the VP praises the top reps and they revert to 130% in Q1, praising them did not cause the decline. If the bottom reps are put on PIPs and improve to 95%, the PIP may not deserve credit: regression from 50% to the 85% long-run baseline was happening anyway.

Decision: promotions should be based on 8-quarter performance trajectory, not Q4 alone. PIPs should be reserved for reps whose long-run average is below threshold, not those who had a bad quarter. Celebrate the Q4 wins but make structural decisions on the long-run signal.

## Chains Well With

- **Randomness** (`/randomness`): Regression to the mean is a direct consequence of randomness. Without random variation, there would be nothing to regress from. Understanding randomness quantifies how much regression to expect.
- **Equilibrium** (`/equilibrium`): Mean reversion and regression to the mean are related dynamics. Both describe systems being pulled back toward a central tendency. Equilibrium describes the structural reason; regression to mean describes the statistical mechanism.
- **Sampling** (`/sampling`): Small samples produce extreme observations that will regress to mean with more data. Large samples produce more stable estimates that are closer to the true mean already.
- **Margin of Safety** (`/margin-of-safety`): If a recent result is likely to regress, build margin of safety into any decision based on that result. Don't project forward from an extreme observation as if it will persist.

## Go Deeper

- Daniel Kahneman, *Thinking, Fast and Slow* (chapter 17 on regression and the illusion of coaching)
- Francis Galton, original 1886 paper "Regression Towards Mediocrity in Hereditary Stature"
- Michael Lewis, *The Undoing Project* (Kahneman and Tversky's discovery of related biases)
