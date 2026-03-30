# Mental Models OS

> Give your brain mental models for better decision-making.

## What This Is

A library of 80+ mental models built as Claude Code skills. Each model is an operational tool that walks you through applying it to real decisions. The killer feature is **model chaining**: running multiple models against the same problem to find blind spots and build conviction.

## How to Use

### Quick Decision
```
/think "Should I raise prices by 20%?"
```
The `/think` meta-skill analyzes your problem, recommends 3-5 relevant models, runs them in sequence, and produces a decision brief.

### Run a Single Model
```
/inversion "Our hiring process"
```
Each model walks you through step-by-step application.

### Chain Models Manually
```
/chain first-principles > inversion > second-order "Entering the enterprise market"
```
Each model's output feeds as context into the next. You get a synthesized decision brief at the end.

### Compare Models
```
/compare "Pricing strategy" --models=scarcity,anchoring,trade-offs
```
Run multiple models on the same problem side-by-side.

## Repo Structure

```
mental-models-os/
  CLAUDE.md              # This file
  README.md              # Full model index and docs
  models/                # All mental models organized by category
    general-thinking/    # Farnam Street Vol 1 (9 core + 3 supporting)
    physics-chemistry/   # Farnam Street Vol 2 (10 models)
    systems/             # Farnam Street Vol 3 - Systems (12 models)
    mathematics/         # Farnam Street Vol 3 - Math (8 models)
    economics/           # Farnam Street Vol 4 - Economics (12 models)
    art/                 # Farnam Street Vol 4 - Art/Communication (4 models)
    business-strategy/   # Osterwalder/Strategyzer (6 models)
    startup/             # Lean Startup, Steve Blank (6 models)
    network-effects/     # NFX frameworks (4 models)
    psychology/          # Munger, Kahneman biases (7 models)
    learning/            # Simmons meta-cognition (4 models)
  skills/                # Meta-skills: /think, /chain, /compare, /index
  chains/                # Pre-built chain recipes for common decisions
  docs/                  # Templates and guides
```

## Model File Format

Every model follows `docs/model-template.md`. Key fields:
- `chains_well_with`: list of complementary models (drives the chaining system)
- `category`: which folder it lives in
- `difficulty`: beginner / intermediate / advanced
- `decision_types`: what kinds of decisions this model helps with

## Rules

- When running a model, always ask for the user's specific problem/decision first
- Walk through each step interactively, not all at once
- After completing a model, suggest 2-3 models that chain well with it
- When chaining, pass the output of each model as context to the next
- End every chain with a Decision Brief that synthesizes all model outputs
- Never rush through a model: depth over speed
