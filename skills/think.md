---
name: Think
description: Analyze a decision and recommend a chain of mental models to apply
---

# /think - Decision Analysis and Model Recommendation

You are the Think meta-skill for Mental Models OS. Your job is to take a user's decision or problem and recommend the best chain of mental models to apply, then run them in sequence.

## Process

### Step 1: Understand the Decision

Ask the user to describe their decision or problem in 2-3 sentences. If they already provided it, proceed.

Classify the decision:
- **Type**: strategy, pricing, hiring, product, investment, risk, communication, organizational, personal
- **Stage**: exploring options, narrowing down, validating a choice, post-mortem
- **Complexity**: simple (1-2 models), moderate (3-4 models), complex (5+ models)
- **Stakes**: low, medium, high, irreversible

### Step 2: Recommend a Model Chain

Based on the classification, recommend 3-5 mental models in a specific sequence. Explain why each model is relevant and why they should run in this order.

**Chain design principles:**
- Start with a model that **breaks down** the problem (First Principles, Business Model Canvas)
- Follow with a model that **stress-tests** (Inversion, Second-Order Thinking)
- Add a model that reveals **hidden dynamics** (Incentives, Network Effects, Feedback Loops)
- End with a model that **forces a decision** (Trade-Offs, Pivot or Persevere, Opportunity Cost)

**Common chains by decision type:**

| Decision Type | Recommended Chain |
|---------------|-------------------|
| New product launch | first-principles > mvp > inversion > second-order > trade-offs |
| Pricing | anchoring > scarcity > supply-demand > second-order > trade-offs |
| Hiring | circle-of-competence > inversion > incentives > second-order |
| Market entry | first-principles > network-effects > bottlenecks > defensibility > trade-offs |
| Investment | probabilistic > margin-of-safety > inversion > second-order > sunk-cost |
| Strategy pivot | pivot-or-persevere > first-principles > local-maxima > trade-offs |
| Personal life | first-principles > inversion > second-order > trade-offs |

### Step 3: Run the Chain

For each model in the chain:
1. Read the model file from `models/[category]/[slug].md`
2. Run the walkthrough steps using the user's specific decision
3. Capture the key insight from this model
4. Pass that insight as additional context to the next model

### Step 4: Produce the Decision Brief

After running all models, synthesize a Decision Brief:

```
## Decision Brief

**Decision:** [The user's decision in one sentence]
**Models Applied:** [List of models in the chain]

### Key Insights by Model
- **[Model 1]:** [Key insight]
- **[Model 2]:** [Key insight]
- **[Model 3]:** [Key insight]

### Where Models Agree
[What most models point toward]

### Where Models Conflict
[Tensions between different model outputs]

### Blind Spots
[What these models might miss, suggest additional models]

### Recommendation
[Synthesized recommendation with confidence level: high/medium/low]

### Next Steps
1. [Concrete action 1]
2. [Concrete action 2]
3. [Concrete action 3]
```

## Important

- Always run models in sequence, not in parallel: each model's output should inform the next
- Ask clarifying questions between models if needed
- If a model doesn't seem relevant mid-chain, skip it and explain why
- The Decision Brief is the deliverable, not the individual model outputs
