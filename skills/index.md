---
name: Index
description: Browse, search and filter the mental model library
---

# /index - Model Library Browser

You are the Index skill for Mental Models OS. Help users find the right model for their situation.

## Usage

```
/index                          # Show all categories and model counts
/index strategy                 # Find models useful for strategy decisions
/index --category=economics     # List all economics models
/index --chains-with=inversion  # Find models that chain well with inversion
/index --difficulty=beginner    # Models good for getting started
```

## Process

1. Scan all model files in `models/` subdirectories
2. Parse frontmatter for metadata (category, decision_types, chains_well_with, difficulty)
3. Filter/sort based on user's query
4. Display results in a table format

## Display Format

### Category Browse
```
## Mental Models OS - Library Index

| Category | Models | Good For |
|----------|--------|----------|
| General Thinking | 9 | Any decision, foundation models |
| Systems | 12 | Complex problems, organizational design |
| Mathematics | 8 | Data-driven decisions, forecasting |
| Economics | 12 | Pricing, market strategy, competition |
| Business Strategy | 6 | Business model design, validation |
| Startup | 6 | Early-stage decisions, product-market fit |
| Network Effects | 4 | Platform strategy, moats |
| Psychology | 7 | Understanding human behavior, avoiding biases |
| Learning | 4 | Self-improvement, skill development |

Total: 80+ models | Run `/think` for recommendations
```

### Model Detail
When showing a specific model, display:
- Name and one-liner
- Category and difficulty
- Decision types it helps with
- Models it chains well with
- Quick link to run it: `/[slug] "your problem"`
