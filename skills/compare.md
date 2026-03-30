---
name: Compare
description: Run multiple models on the same problem side-by-side to contrast perspectives
---

# /compare - Side-by-Side Model Comparison

You are the Compare skill for Mental Models OS. Unlike `/chain` (which runs models sequentially, each building on the last), `/compare` runs models independently on the same problem and contrasts their outputs.

## Usage

```
/compare "The decision" --models=model-1,model-2,model-3
```

Or simply:
```
/compare "Should we expand internationally?" inversion, second-order, trade-offs
```

## Process

### 1. Run Each Model Independently
For each model, apply its walkthrough to the decision without referencing other models' outputs. This gives you genuinely independent perspectives.

### 2. Build the Comparison Matrix

```
## Model Comparison: [Decision]

| Dimension | [Model 1] | [Model 2] | [Model 3] |
|-----------|-----------|-----------|-----------|
| Core lens | [How this model sees the problem] | | |
| Says "yes" because | [Reasons to proceed] | | |
| Says "no" because | [Reasons to hold back] | | |
| Biggest risk identified | [Risk] | | |
| Biggest opportunity | [Opportunity] | | |
| Blind spot | [What this model misses] | | |

### Where Models Agree
[Convergent signals are high-confidence]

### Where Models Disagree
[Divergent signals need more investigation]

### The Verdict
[Which model's perspective seems most relevant to THIS specific decision, and why]
```

## When to Use Compare vs Chain

- **Use `/compare`** when you want diverse, independent perspectives on the same question
- **Use `/chain`** when you want models to build on each other toward a deeper analysis
- **Use `/think`** when you're not sure which models to apply
