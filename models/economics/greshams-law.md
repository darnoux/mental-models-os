---
name: Gresham's Law
slug: greshams-law
category: economics
source: "Sir Thomas Gresham, 1558; Henry Dunning Macleod (named the law, 1858)"
difficulty: intermediate
decision_types: [hiring, strategy, product, risk, operations]
chains_well_with: [incentives, adverse-selection, race-to-the-bottom, second-order-thinking, trust]
opposite_of: meritocracy
---

# Gresham's Law

> Bad money drives out good: when two forms of currency coexist and one is overvalued relative to its intrinsic worth, people spend the overvalued one and hoard the undervalued one, until the better currency disappears from circulation.

## What It Is

Gresham's Law originated in monetary economics: when a government declares two forms of currency legally equivalent but the market knows they have different intrinsic values, rational actors spend the inferior currency and save the superior one. If gold coins and debased silver coins are declared equally valid for paying debts, people pay in silver and keep their gold. The good currency (gold) is hoarded or exported. The bad currency (silver) circulates. Counterintuitively, the officially overvalued inferior thing dominates the system.

The principle extends far beyond currency. In any system where good and bad options are treated as equivalent, the bad drives out the good. Bad information crowds out good information when both are given equal credibility. Bad hires stay and good hires leave when compensation and advancement are not tied to quality. Misleading marketing dominates when buyers cannot easily distinguish it from honest claims before purchase. The mechanism is always the same: rational actors respond to the incentive structure, not the intended one.

What makes Gresham's Law a mental model rather than a historical curiosity is that it describes a systematic failure mode in organizations, markets and information systems. Whenever you observe a system in which quality seems to be declining despite everyone's stated intentions to maintain it, look for a Gresham dynamic: something is creating a structure where the bad is more advantageous to deploy and the good is more advantageous to hoard or exit.

## When to Use It

Use this model when you're:
- Trying to understand why a team or market seems to be populated with lower-quality actors than before
- Diagnosing why published information in a space is getting noisier and less reliable
- Building compensation or evaluation systems and trying to avoid perverse incentives
- Evaluating why good employees keep leaving while mediocre ones stay

**Don't use it when:** The decline in quality you observe has a simpler explanation (budget cuts, leadership change, market contraction). Gresham dynamics require a specific structural condition: two things being treated as equivalent when they are not. Check that this condition is present before invoking the model.

## The Walkthrough

### Step 1: Identify the two "currencies" being treated as equivalent
What two things in this system are officially or practically treated as interchangeable when they are actually not? This could be: two types of employee output (fast-and-sloppy versus slow-and-careful), two types of information (verified versus unverified), two types of candidate (culture-fit versus culture-add) or two pricing tiers in a market. Name both explicitly.

### Step 2: Trace the rational actor's incentive
Given the current system, which of the two "currencies" is more advantageous to deploy? Which is more advantageous to hold? If the bad option is rewarded equally to the good option but requires less effort or carries less risk, rational actors will deploy the bad option. If the good option is cheaper to obtain or creates more surplus value to the holder, they will hoard it. Trace the incentive: what does the system actually reward?

### Step 3: Verify the displacement pattern
Is the good option actually exiting the system? In a talent Gresham dynamic: are top performers leaving at higher rates than mediocre performers? In an information Gresham dynamic: are authoritative sources getting less attention than clickbait? In a product market: are premium products losing share to good-enough alternatives even among buyers who could afford the premium? The displacement pattern is your evidence that a Gresham dynamic is operating.

### Step 4: Redesign the equivalence
The fix is almost always to break the equivalence that is driving the displacement. If bad and good information get the same platform amplification, create differential signals for quality. If high-performing and low-performing employees get similar pay, create meaningful differentiation. If premium and commodity products are sold in the same channel with the same trust signals, create channel or signal differentiation. The goal is to make the bad option visibly worse to both buyers and sellers.

## Example

**Decision:** A community platform manager is noticing that the quality of posts has declined significantly over the past 6 months despite no change in membership criteria.

**Applying Gresham's Law:**
- Step 1: Two "currencies": high-effort, original posts (research, personal case studies, specific how-tos) versus low-effort, generic posts (motivational platitudes, reposts with minimal commentary, poll-bait questions).
- Step 2: Rational actor incentive: both types of post receive roughly equal algorithmic distribution. Low-effort posts can be produced in 5 minutes. High-effort posts take 3-4 hours. The engagement-per-hour ratio strongly favors low-effort content. Authors who want visibility have a clear incentive to produce the bad currency.
- Step 3: Displacement pattern: looking at 6-month contribution data, top-quality posters have reduced posting frequency by 40%. Low-effort post volume has increased 3x. The good is being hoarded (the best contributors save their best material for their own newsletters where they capture the direct relationship with readers).
- Step 4: Redesign the equivalence. Options: curatorial featuring that gives high-effort content 5x the algorithmic distribution, a voting system where community members can distinguish "valuable" from just "engaging" or a separate channel for flagged high-quality content. The goal is to break the functional equivalence between the two post types in terms of reach and reward.

## Chains Well With

- **Incentives** (`/incentives`): Gresham's Law is an incentive misalignment problem. Use incentives to design systems that reward the good currency specifically rather than treating all output as equal.
- **Adverse Selection** (`/adverse-selection`): Gresham's Law and adverse selection both describe how bad options crowd out good ones, but through slightly different mechanisms. Adverse selection operates through information asymmetry; Gresham's through equivalence treatment.
- **Trust** (`/trust`): Gresham dynamics in information markets ultimately destroy trust in all signals, because the bad drives out the good until nothing is credible. Use trust to understand the downstream consequence.

## Go Deeper

- *The Wisdom of Crowds* by James Surowiecki: when aggregated judgment works and when it collapses (including Gresham-like information dynamics)
- *Misbehaving* by Richard Thaler: how humans respond to incentive structures in ways that create perverse outcomes
- *The Market for Lemons* by George Akerlof (1970 paper): formal treatment of adverse selection and quality displacement in markets with information asymmetry
