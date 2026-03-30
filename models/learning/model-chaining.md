---
name: Model Chaining
slug: model-chaining
category: learning
source: "Charlie Munger, Poor Charlie's Almanack; Peter Senge, The Fifth Discipline (1990)"
difficulty: advanced
decision_types: [strategy, product, risk, investment, learning]
chains_well_with: [learning-transfer, t-shaped, five-hour-rule, first-principles, second-order-thinking]
opposite_of: single-model-thinking
---

# Model Chaining

> The practice of applying multiple mental models sequentially or simultaneously to a single problem, using the output of one model as the input to the next, to produce insights that no single model could generate alone.

## What It Is

Model chaining is the highest-level application of a mental model library. Where most people apply one framework to a problem and stop, model chaining sequences multiple frameworks: the output of the first model defines what the second model should examine, and the output of the second model defines what the third should examine. The result is a multi-dimensional analysis that reveals systemic causes and systemic solutions.

Charlie Munger describes this as his primary intellectual tool: "I've long focused on the need for a latticework of mental models in thinking...The models have to come from multiple disciplines because all the wisdom of the world is not to be found in one little academic department." His point is that most hard problems have causes distributed across multiple domains: psychological, economic, structural and systemic. A single-domain analysis finds the part of the cause that lives in its domain. Model chaining maps all the parts.

The skill is not knowing many models. It is knowing how to connect them. Which models are complementary (operating at different levels of abstraction or from different perspectives on the same phenomenon)? Which models are in tension (where they give conflicting recommendations, the conflict reveals an important trade-off)? Which models operate sequentially (the output of one is the input of another)?

## When to Use It

Use this model when you're:
- Facing a genuinely complex problem where single-framework analysis gives incomplete or contradictory guidance
- Running a strategy session and wanting to stress-test a decision from multiple angles
- Writing a comprehensive analysis and wanting to ensure you've examined the problem from all relevant dimensions
- Trying to understand why a solution that "should have worked" didn't
- Teaching someone how to think about a class of problems, not just one instance

**Don't use it when:** The problem is simple and a single model gives clear, actionable guidance. Over-engineering simple decisions with multi-model analysis is a waste of time and can introduce confusion.

## The Walkthrough

### Step 1: Define the problem clearly before selecting models

Model chaining fails when the problem statement is vague, because different models will interpret a vague problem differently and the chain will fracture. Write a specific problem statement: "We have high acquisition cost (€280 CAC) and low retention (32% month-3) in our B2B SaaS product. We need to decide whether to invest in acquisition improvement or retention improvement first."

### Step 2: Select 3-5 models that address different aspects of the problem

Choose models that operate at different levels or from different perspectives. For the above problem:
- Build-Measure-Learn: which of the two investments generates faster validated learning?
- Incentives: what organizational incentives are currently shaping the behavior that produces this outcome?
- Network effects: does improving retention generate compounding returns that acquisition alone can't?
- Constraint theory (TOC): which of the two is the binding constraint on growth right now?
- Loss aversion: are we avoiding the harder (retention) fix because it feels like "admitting" the product isn't good enough?

### Step 3: Apply the first model and generate its output

Apply model 1 fully. Write the output as a specific insight or recommendation. Do not water down. "Build-Measure-Learn says: we should test retention improvement first because the cycle time for a retention experiment (3-4 weeks) is shorter than the cycle time for an acquisition experiment (2-3 months), meaning we can generate validated learning faster."

### Step 4: Feed the first model's output into the second model

Take the conclusion from model 1 and use it as context for model 2. "Given that retention improvement is the faster-cycle experiment (from BML), what does Incentives tell us? Current incentives: growth team is measured on new signups, not on month-3 retention. So the team that should be running retention experiments has no incentive to prioritize them. This is a structural problem that BML alone doesn't reveal."

### Step 5: Continue the chain until you reach a synthesis

After 3-5 models, you have a multi-dimensional picture. The synthesis is where model chaining generates unique value: "The binding constraint on growth is retention (TOC). Retention experiments are fastest to run (BML). But organizational incentives prevent the relevant team from prioritizing them (Incentives). And our resistance to addressing this is partly driven by loss aversion: improving retention requires admitting the product has adoption problems (Loss Aversion). Solution: change team incentives to include retention, run a 30-day retention experiment as the first initiative, reframe it as product improvement rather than admitting failure."

This conclusion is only reachable by chaining the models. No single model produces it.

### Step 6: Check for model conflicts and resolve them

Sometimes two models in the chain give conflicting recommendations. This is valuable: it reveals a real trade-off, not an analysis error. Identify the specific assumption that differs between the two models' recommendations. Decide which assumption is better supported by your evidence. The resolution is where the deepest insight lives.

### Step 7: Build reusable chain patterns for recurring problem types

Some problem types recur frequently enough to warrant a standard model chain. "We have a pricing decision" might always chain: Anchoring (what's the reference frame?) + Incentives (whose incentives does pricing need to satisfy?) + Network Effects (does pricing affect virality?) + Loss Aversion (how will the price change feel to existing customers?). Documenting standard chains for your most common decision types builds an institutional playbook.

## Example

**Decision:** A marketplace startup has seen strong growth for 18 months but is now seeing slowing growth and increasing supplier churn. What's actually happening and what should they do?

**Model Chain Applied:**

Model 1 - Marketplace Dynamics: high supplier churn in a marketplace signals a liquidity problem. Either demand-side density has dropped (suppliers aren't getting enough transactions to make the platform worth their time) or a competitor has recruited suppliers with better terms.

Output 1: "We have a supplier liquidity problem. The question is whether it's demand-driven or competitive."

Model 2 - Network Effects: supplier churn reduces supply density, which reduces demand-side liquidity, which reduces demand-side retention, which further reduces supply-side transactions. This is a negative network effect spiral. The spiral accelerates once it starts.

Output 2: "If this is a negative network spiral, we need to act fast. Delay makes it worse non-linearly."

Model 3 - Incentives: the account management team is paid on total GMV, not on supplier churn. They are incentivized to acquire new suppliers but not to retain struggling ones. They've been over-reporting supplier health to avoid difficult conversations.

Output 3: "The organizational incentives are masking the problem and delaying the intervention."

Model 4 - Confirmation Bias: leadership has been interpreting early indicators as "normal supplier turnover" because they want to believe growth metrics are solid. Disconfirming data (supplier survey responses, support ticket patterns) has been deprioritized.

Output 4: "We've been interpreting weak signals in the most favorable way possible. The actual situation is likely worse than our data suggests."

Synthesis: the marketplace is in the early stages of a negative network spiral that is being masked by incentive misalignment and organizational confirmation bias. Immediate actions: (1) change account management metrics to include supplier retention; (2) run an honest supplier health audit with no normalization; (3) design a demand-side intervention (targeted buyer promotions) to restore liquidity in the highest-churn supplier categories; (4) use innovation accounting to track the spiral metrics weekly.

## Chains Well With

- **Learning Transfer** (`/learning-transfer`): Learning transfer builds the cross-domain knowledge library that model chaining draws from. The wider your cross-domain knowledge, the richer the chains you can construct.
- **First Principles** (`/first-principles`): First principles grounds each model in its underlying logic, preventing the chain from propagating errors from shallow model application.
- **Second Order Thinking**: Model chaining is one mechanism for forcing second and third order effects into your analysis. What does each model predict as the downstream consequence of the first-order action?

## Go Deeper

- Munger, C. (2005). *Poor Charlie's Almanack*. Donning. (The "Psychology of Human Misjudgment" and the USC Law School speech)
- Senge, P. (1990). *The Fifth Discipline*. Doubleday. (systems thinking as a model chaining methodology)
