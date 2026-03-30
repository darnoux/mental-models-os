---
name: Occam's Razor
slug: occams-razor
category: general-thinking
source: "William of Ockham, c. 1320"
difficulty: beginner
decision_types: [strategy, product, operations, research, risk]
chains_well_with: [hanlons-razor, circle-of-competence, map-territory]
opposite_of: conspiracy-thinking
---

# Occam's Razor

> When two explanations fit the evidence equally well, prefer the simpler one. Complexity is a cost that requires justification.

## What It Is

William of Ockham, a 14th-century English friar and logician, formulated the principle that "entities should not be multiplied beyond necessity." In modern use, Occam's Razor means: don't construct a more complex explanation than the evidence requires. If a simple explanation and a complex explanation both account for the observed facts, the simple one is more likely to be correct because it makes fewer assumptions, each of which could be wrong.

The razor is a heuristic, not a law. It doesn't guarantee that the simpler explanation is true. Nature is sometimes genuinely complex. But it does establish a useful prior: complexity has a cost (each additional assumption is another thing that has to be true for the explanation to hold), so complexity requires a justification. If you can't explain why the simpler explanation fails, you shouldn't reach for the complex one.

In business and decision-making, the razor shows up in a specific failure mode: motivated complexity. When we want a particular outcome to be true, we add epicycles to our theory to accommodate contradicting evidence. The company isn't failing because the product is wrong; it's failing because of a complex combination of market timing, messaging, channel mix and team dynamics. Maybe. Or maybe the product is just wrong. The simpler explanation is probably closer to the truth.

## When to Use It

Use this model when you're:
- Diagnosing a problem where multiple explanations have been proposed and you need to prioritize which to investigate first
- Evaluating a plan or model that requires many things to be simultaneously true
- Noticing that an explanation keeps getting more elaborate to accommodate new contradicting evidence
- Cutting scope in a project or product and need a principle to guide what gets removed

**Don't use it when:** Simplicity is being used as an excuse to ignore evidence. Occam's Razor says prefer the simplest explanation that fits the facts. If a simple explanation doesn't fit some facts, you can't use the razor to dismiss those facts. Premature simplification is as dangerous as unnecessary complexity.

## The Walkthrough

### Step 1: State the phenomenon you're trying to explain
What is the observation, result or problem you need to account for? Be specific. "Our conversion rate dropped 30% last month" is a phenomenon. Write it down cleanly. Resist the urge to include your theory in the description of the phenomenon.

### Step 2: List all candidate explanations
Generate every explanation that could account for the observation. Don't filter yet. Write simple ones and complex ones. Common cause and exotic cause. Internal and external. Aim for at least five distinct explanations.

### Step 3: Count the assumptions each explanation requires
For each candidate, write down every assumption that has to be true for it to be the correct explanation. A simple explanation requires few assumptions. A complex one requires many. Be honest: "our competitors launched an aggressive campaign that shifted buyer attention, which coincided with a seasonal drop, which was amplified by a pricing change we made" requires at least three independent things to be true simultaneously.

### Step 4: Eliminate by assumptions, not plausibility
Rank the explanations by number of required assumptions. Start your investigation with the ones that require the fewest assumptions. Not because you assume they're right, but because they're cheaper to test and disprove. If the simple explanation is wrong, the evidence will tell you quickly and you can move to more complex ones with a reason.

### Step 5: Verify, don't just accept
The razor tells you where to start, not where to stop. Once you identify the simplest candidate, test it against the evidence. Ask: is there any evidence inconsistent with this explanation? If yes, what is the minimum additional assumption needed to account for it? Add complexity only when the evidence compels you to, not before.

## Example

**Decision:** A SaaS product's trial-to-paid conversion rate dropped from 18% to 11% over six weeks. The team has generated seven possible explanations.

**Applying Occam's Razor:**

Phenomenon: trial-to-paid conversion dropped 7 percentage points over 6 weeks.

Candidate explanations:
1. The in-app onboarding email sequence was accidentally disabled three weeks ago (1 assumption required)
2. A competitor launched a free tier that is capturing users who would have converted (2 assumptions)
3. The pricing page was updated and the new layout is less clear (1 assumption)
4. The product's core use case has shifted seasonally and trial users have less urgency this time of year (2 assumptions)
5. A new traffic source brought lower-intent visitors who inflate trial numbers without converting (2 assumptions)
6. All of the above contributing in combination (5+ assumptions)

Apply razor: explanations 1 and 3 require only one assumption each. Check both first. It takes 10 minutes to verify whether the email sequence is active and 5 minutes to check when the pricing page was last modified.

Result: the email sequence was disabled 22 days ago (matches the timeline exactly). Re-enabling it is the fix. No need to investigate the complex explanations until this single-assumption explanation is disproven.

## Chains Well With

- **Hanlon's Razor** (`/hanlons-razor`): Occam's Razor says prefer simpler explanations. Hanlon's Razor specifies a particular version of this: when the simplest explanation involves human intent, prefer incompetence over malice. They work as a pair.
- **Circle of Competence** (`/circle-of-competence`): Inside your circle, you can distinguish genuinely simple from genuinely complex. Outside it, simple and complex explanations may feel equally plausible, which makes the razor harder to apply reliably.
- **Map and Territory** (`/map-territory`): The razor is a guide for choosing between maps. But you still need to verify the winning map against the territory before acting on it.

## Go Deeper

- William of Ockham, *Summa Logicae* (original source, 14th century)
- Bertrand Russell on Occam's Razor in *The Problems of Philosophy*
- Richard Feynman on cargo cult science: complexity added to protect a wrong theory
- David Hume, *An Enquiry Concerning Human Understanding* (simplicity as epistemic virtue)
