---
name: Interdependence
slug: interdependence
category: economics
source: "Classical Economics; Adam Smith, The Wealth of Nations (1776)"
difficulty: intermediate
decision_types: [strategy, risk, operations, hiring, product]
chains_well_with: [specialization, systems-thinking, second-order-thinking, bottleneck, network-effects]
opposite_of: self-sufficiency
---

# Interdependence

> Modern systems generate their power through interdependence, but every dependency is also a point of failure and leverage you do not fully control.

## What It Is

Interdependence is the condition in which the performance and survival of one actor depends on the actions of others. It is the direct consequence of specialization: when individuals, firms and nations specialize, they become more productive but also more reliant on others for what they no longer produce themselves. The global supply chain, the modern city and the typical software company are all systems of extreme interdependence, and they are all extraordinarily fragile in specific ways they often do not recognize until something breaks.

The economic logic is straightforward: interdependence creates value by enabling specialization and trade that would be impossible in isolation. A single person or firm attempting to be entirely self-sufficient would be impoverished compared to one that trades in a network of specialists. But interdependence also transfers risk. When a key supplier fails, a critical partner pivots or a platform changes its API, every downstream actor absorbs the shock whether they anticipated it or not.

What distinguishes sophisticated decision-makers is that they map their dependencies before crisis forces them to. They know which relationships are truly critical (failure would halt their operations) versus merely convenient (failure would require substitution). They also understand that interdependence creates mutual leverage: you are not just dependent on your suppliers, you may also be one of their critical dependencies. That symmetry is a negotiating asset and a responsibility.

## When to Use It

Use this model when you're:
- Evaluating a partnership, vendor relationship or key hire where you would become reliant on someone outside your control
- Running a risk assessment on your business operations
- Designing a product that sits in an ecosystem of other products
- Making a strategic move that changes who you depend on

**Don't use it when:** You are analyzing a genuinely isolated decision with no meaningful downstream dependencies. Some decisions are more local than they appear. Use this model to check for hidden dependencies, not to manufacture complexity where none exists.

## The Walkthrough

### Step 1: Draw the dependency map
For the system or decision in question, list every external actor whose performance affects your outcome. Be specific: not just "our cloud provider" but "AWS us-east-1 for our production database." Not just "our sales team" but "the two enterprise AEs who own 70% of our pipeline." Then for each dependency, ask: if this actor underperforms or disappears, what happens to us?

### Step 2: Rate each dependency on criticality and replaceability
Criticality: how badly does our performance suffer if this dependency fails? Rate 1-5. Replaceability: how quickly and cheaply can we substitute this dependency if needed? Rate 1-5 (5 = very hard to replace). High criticality plus low replaceability is a dangerous dependency. This is the quadrant that requires action.

### Step 3: Map the reverse dependencies
Where are you someone else's critical dependency? This matters for two reasons. First, if you are a critical link in someone else's system, disruption to you creates harm beyond your own organization, which may create contractual or reputational obligations. Second, if you are critical and hard to replace, you have negotiating leverage you may not be using.

### Step 4: Decide: accept, hedge or eliminate
For each high-criticality, low-replaceability dependency: do you accept the risk (and price it in), hedge it (build redundancy, dual-source, maintain optionality) or eliminate it (insource, restructure, find an alternative before you need it)? There is no universally right answer: redundancy costs money and the risk may be low-probability. But the decision should be made explicitly, not by default.

## Example

**Decision:** A SaaS platform is reviewing its infrastructure ahead of a Series A, and investors want to see the operational risk profile.

**Applying Interdependence:**
- Step 1: Dependencies mapped include: AWS for hosting, Stripe for payments, two contracted engineers in Eastern Europe for core backend work, one enterprise client that represents 38% of ARR and a Salesforce integration that 60% of users rely on.
- Step 2: Critical and hard-to-replace dependencies: the two contracted engineers (criticality 5, replaceability 3: 90-day replacement cycle for engineers with their codebase knowledge) and the 38% ARR client (criticality 4, replaceability 1: losing them drops the company below breakeven). AWS is critical but replaceable with significant engineering work over 3-6 months.
- Step 3: Reverse dependencies: the 38% ARR client has built their own workflows deeply into the platform. They are dependent on the startup for a core piece of their sales process. This is leverage.
- Step 4: Actions taken before Series A close: document all codebase systems with knowledge transfer protocol for each contractor; negotiate a 12-month contract extension with the 38% client tied to a 15% price increase (the reverse dependency makes this defensible); start a second source process for backend engineering capacity.

## Chains Well With

- **Specialization** (`/specialization`): Specialization is the cause. Interdependence is the consequence. You cannot think about one without the other.
- **Systems Thinking** (`/systems-thinking`): Interdependence is what makes a collection of parts into a system. Use systems thinking to trace the feedback loops that interdependence creates.
- **Second-Order Thinking** (`/second-order-thinking`): Dependencies create second-order consequences. A decision that weakens a key dependency may seem fine in isolation but ripple badly through the system.

## Go Deeper

- *The Box* by Marc Levinson: how containerization created radical interdependence in global trade
- *Antifragile* by Nassim Taleb: how to build systems that benefit from volatility rather than being destroyed by it, including managing dependency risk
- *Team of Teams* by Stanley McChrystal: interdependence in complex organizations and how to navigate it without losing agility
