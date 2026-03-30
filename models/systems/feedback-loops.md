---
name: Feedback Loops
slug: feedback-loops
category: systems
source: "Norbert Wiener, Cybernetics (1948); Jay Forrester, Industrial Dynamics (1961)"
difficulty: intermediate
decision_types: [strategy, product, organizational, risk]
chains_well_with: [compounding, equilibrium, bottlenecks, emergence, churn]
opposite_of: linear-thinking
---

# Feedback Loops

> A system's output becomes an input that either amplifies or dampens the next cycle, making most real-world dynamics non-linear over time.

## What It Is

Feedback loops are the mechanism by which systems self-regulate or self-amplify. In a reinforcing (positive) loop, more output produces even more output: revenue funds marketing that drives more revenue, confidence breeds competence that builds more confidence. In a balancing (negative) loop, the system corrects toward a target: a thermostat senses the gap between current temperature and the set point and activates heating to close it.

The critical insight is that the same structure produces radically different outcomes depending on whether the loop is reinforcing or balancing. Most real systems contain both types running simultaneously. A startup's viral growth loop is reinforcing, but customer service capacity creates a balancing pressure as scale strains support. Understanding which loop is dominant at a given moment tells you whether to push or brake.

Loops also have delays: the time between an action entering the system and its effect appearing as feedback. Delays are where most decision-making errors live. You overshoot, undershoot or give up prematurely because you don't see the consequences of your last action before you take the next one.

## When to Use It

Use this model when you're:
- Designing a growth or retention system and need to know if it will compound or cap out
- Diagnosing why an intervention produced the opposite of its intended effect
- Evaluating whether a business model has structural flywheel potential
- Trying to understand why a metric keeps oscillating rather than stabilizing

**Don't use it when:** the system genuinely has no feedback structure, such as a one-time transaction with no repeat interaction. Forcing loop thinking onto genuinely linear processes creates false complexity.

## The Walkthrough

### Step 1: Map the variables and their connections
List the key variables in the situation (revenue, users, reputation, morale, etc.). For each pair, ask: does an increase in A cause an increase or decrease in B? Draw the direction of influence. A chain where all connections are same-direction is reinforcing. An odd number of opposite-direction connections is balancing.

### Step 2: Identify the dominant loop right now
Multiple loops coexist, but one is usually driving behavior at the current moment. Ask: what is actually growing or shrinking fastest? That variable is likely inside the dominant loop. Ask whether the driving force is amplifying (you're in a reinforcing phase) or correcting toward a ceiling (a balancing loop is taking over).

### Step 3: Find the delays
Where in the loop does time pass between cause and effect? A delay in a balancing loop causes oscillation: you act, see no result, act harder, overshoot, then correct the other way. Delays in reinforcing loops cause underestimation of both upside and downside momentum. Name each delay explicitly: "3-month lag between sales hire and quota attainment" or "6-week delay between churn spike and revenue impact."

### Step 4: Decide whether to accelerate, brake or restructure
If you're in a virtuous reinforcing loop: find the constraint limiting cycle speed and remove it. If you're in a vicious reinforcing loop: interrupt it at the point where the connection is weakest or most reversible. If a balancing loop is capping growth: question whether the target itself is the problem, or whether the sensing mechanism is broken.

### Step 5: Synthesize
Write a one-sentence description of the loop structure: "As X increases, Y increases, which drives Z, which further increases X, with a [N-week] delay between Z and X." If you cannot write this cleanly, you don't yet understand the system well enough to intervene.

## Example

**Decision:** A SaaS company is growing fast but NPS keeps dropping. Leadership wants to invest more in sales to sustain growth.

**Applying Feedback Loops:**

Map the variables: new users, onboarding quality, product satisfaction, word-of-mouth referrals, churn, support ticket volume, support team capacity.

The reinforcing loop: new users drive referrals that drive more new users. The balancing loop running in parallel: more users increase support volume, which overwhelms a fixed-capacity support team, which degrades onboarding quality, which lowers satisfaction, which increases churn and kills referrals.

The delay: new users are acquired now, but churn and NPS degradation show up 60-90 days later. Leadership sees growth but not yet the consequences of it.

The dominant loop has shifted from reinforcing (growth) to balancing (support capacity). Adding more sales accelerates the vicious cycle, not the virtuous one. The correct intervention is to increase support capacity or reduce onboarding complexity before the next growth push. Specifically: automate onboarding steps that generate the most tickets, then re-open the sales throttle.

## Chains Well With

- **Compounding** (`/compounding`): Reinforcing feedback loops are the structural cause of compounding. Understanding the loop tells you where to invest to make compounding faster.
- **Bottlenecks** (`/bottlenecks`): The speed of a feedback loop is always governed by its slowest link. Identify the bottleneck in the loop to find the highest-leverage intervention.
- **Equilibrium** (`/equilibrium`): Balancing loops push systems toward equilibrium. Knowing where equilibrium lies tells you when a balancing loop will overpower a reinforcing one.
- **Churn** (`/churn`): Customer churn is almost always a feedback signal. Mapping churn into the loop structure reveals whether it's a balancing correction or a warning of a vicious cycle beginning.

## Go Deeper

- Donella Meadows, *Thinking in Systems* (especially chapters 1-3)
- Jay Forrester, *Industrial Dynamics*
- Peter Senge, *The Fifth Discipline* (archetypes section)
