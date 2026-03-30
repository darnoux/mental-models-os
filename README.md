# Mental Models OS

> Give your brain mental models for better decision-making.

A library of mental models built as Claude Code skills. Not content you read, but infrastructure you run. Each model is an operational tool that walks you through applying it to real decisions.

## What makes this different

- **Operational, not encyclopedic.** Each model is a skill you run: `/inversion`, `/first-principles`, `/second-order-thinking`
- **Model chaining.** Run multiple models against the same problem, compare outputs, find blind spots. The `/think` meta-skill recommends which models to chain together
- **Lives in your second brain.** Models learn your context over time
- **Cross-referenced.** Every model links to complementary models with `chains_well_with`

## Quick start

1. Clone this repo into your Claude Code environment
2. Run `/think "Should I launch this product now or wait?"` to get model recommendations
3. Run individual models: `/inversion "Our go-to-market strategy"`
4. Chain models manually: `/chain first-principles > inversion > second-order "Pricing decision"`

## The model library

### General Thinking
Core reasoning tools that apply to any domain.

| Model | Skill | One-liner |
|-------|-------|-----------|
| The Map is Not the Territory | `/map-territory` | The model of reality is not reality itself |
| Circle of Competence | `/circle-of-competence` | Know what you know and what you don't |
| First Principles Thinking | `/first-principles` | Break problems down to fundamental truths |
| Thought Experiment | `/thought-experiment` | Test ideas without real-world consequences |
| Second-Order Thinking | `/second-order` | Think beyond the immediate consequences |
| Probabilistic Thinking | `/probabilistic` | Estimate likelihood using math, not gut feel |
| Inversion | `/inversion` | Solve problems backwards |
| Occam's Razor | `/occams-razor` | The simplest explanation is usually correct |
| Hanlon's Razor | `/hanlons-razor` | Never attribute to malice what stupidity explains |

### Physics, Chemistry and Biology
How the physical world works, applied to decisions.

| Model | Skill | One-liner |
|-------|-------|-----------|
| Relativity | `/relativity` | Position and context change what you observe |
| Reciprocity | `/reciprocity` | Equal and opposite reactions in systems |
| Thermodynamics | `/thermodynamics` | Energy, entropy and the arrow of disorder |
| Inertia | `/inertia` | Objects in motion stay in motion |
| Friction and Viscosity | `/friction` | Resistance that slows or stops movement |
| Velocity | `/velocity` | Speed with direction matters more than speed alone |
| Leverage | `/leverage` | Small inputs, massive outputs |
| Activation Energy | `/activation-energy` | The push needed to start a reaction |
| Catalysts | `/catalysts` | Agents that accelerate change without being consumed |
| Alloying | `/alloying` | Combining elements creates something stronger than either |

### Systems and Mathematics
How systems behave and how numbers reveal truth.

| Model | Skill | One-liner |
|-------|-------|-----------|
| Feedback Loops | `/feedback-loops` | Outputs become inputs, amplifying or dampening |
| Equilibrium | `/equilibrium` | Systems settle into stable states |
| Bottlenecks | `/bottlenecks` | The narrowest point constrains the whole system |
| Scale | `/scale` | What works at one size breaks at another |
| Margin of Safety | `/margin-of-safety` | Build buffers for the unexpected |
| Churn | `/churn` | Constant turnover beneath apparent stability |
| Algorithms | `/algorithms` | Step-by-step procedures for solving problems |
| Critical Mass | `/critical-mass` | The tipping point where change becomes self-sustaining |
| Emergence | `/emergence` | Complex behavior from simple rules |
| Irreducibility | `/irreducibility` | Some things can't be simplified further |
| Diminishing Returns | `/diminishing-returns` | Each additional unit adds less value |
| Compounding | `/compounding` | Small consistent gains create exponential results |
| Sampling | `/sampling` | Drawing conclusions from subsets |
| Randomness | `/randomness` | Distinguishing signal from noise |
| Regression to the Mean | `/regression-mean` | Extremes tend to move back toward average |
| Multiplying by Zero | `/multiply-by-zero` | One critical failure nullifies everything else |
| Surface Area | `/surface-area` | More exposure means more opportunity and more risk |
| Global and Local Maxima | `/local-maxima` | The best nearby option may not be the best overall |

### Economics
How value, markets and incentives work.

| Model | Skill | One-liner |
|-------|-------|-----------|
| Scarcity | `/scarcity` | Limited supply drives value and behavior |
| Supply and Demand | `/supply-demand` | Price emerges from the tension between availability and desire |
| Optimization | `/optimization` | Maximizing output from given constraints |
| Trade-Offs | `/trade-offs` | Every choice has a cost |
| Specialization | `/specialization` | Focus creates disproportionate advantage |
| Interdependence | `/interdependence` | Connected systems create mutual vulnerability and strength |
| Efficiency | `/efficiency` | Doing more with less, but knowing when to stop |
| Debt | `/debt` | Borrowing from the future to pay for today |
| Monopoly and Competition | `/monopoly-competition` | Market structure determines pricing power |
| Creative Destruction | `/creative-destruction` | New innovations destroy old industries |
| Gresham's Law | `/greshams-law` | Bad money drives out good |
| Bubbles | `/bubbles` | When prices detach from fundamentals |

### Art and Communication
How to frame, present and persuade.

| Model | Skill | One-liner |
|-------|-------|-----------|
| Audience | `/audience` | Know who you're talking to before you speak |
| Framing | `/framing` | How you present information changes how it's received |
| Contrast | `/contrast` | Differences reveal what matters |
| Rhythm | `/rhythm` | Pacing and timing shape impact |

### Business Strategy
Tools for building and testing business models.

| Model | Skill | One-liner |
|-------|-------|-----------|
| Business Model Canvas | `/bmc` | Map your business on one page |
| Value Proposition Canvas | `/vpc` | Match what you build to what customers need |
| Assumption Mapping | `/assumption-mapping` | Identify and rank your riskiest assumptions |
| Experiment Design | `/experiment-design` | Design tests to validate or kill ideas fast |
| Portfolio Map | `/portfolio-map` | Manage explore vs exploit across your business |
| Innovation Funnel | `/innovation-funnel` | Filter ideas from many to few with increasing rigor |

### Startup and Growth
Models for building under uncertainty.

| Model | Skill | One-liner |
|-------|-------|-----------|
| Build-Measure-Learn | `/build-measure-learn` | The fundamental startup feedback loop |
| Minimum Viable Product | `/mvp` | The smallest thing you can build to learn the most |
| Pivot or Persevere | `/pivot-or-persevere` | When to change direction vs double down |
| Customer Development | `/customer-development` | Get out of the building and talk to customers |
| Product-Market Fit | `/product-market-fit` | The moment pull replaces push |
| Innovation Accounting | `/innovation-accounting` | Measure progress when traditional metrics fail |

### Network Effects and Defensibility
How to build moats and viral growth.

| Model | Skill | One-liner |
|-------|-------|-----------|
| Network Effects | `/network-effects` | Each new user makes the product more valuable |
| Marketplace Dynamics | `/marketplace` | Two-sided platforms and liquidity |
| Viral Growth | `/viral-growth` | Products that spread through use |
| Defensibility Map | `/defensibility` | The four types of moats: network, brand, embedding, scale |

### Psychology and Cognitive Biases
How humans actually think and decide.

| Model | Skill | One-liner |
|-------|-------|-----------|
| Confirmation Bias | `/confirmation-bias` | We seek evidence that supports what we already believe |
| Sunk Cost Fallacy | `/sunk-cost` | Past investment shouldn't drive future decisions |
| Anchoring | `/anchoring` | First numbers shape all subsequent estimates |
| Loss Aversion | `/loss-aversion` | Losses hurt twice as much as equivalent gains feel good |
| Dunning-Kruger Effect | `/dunning-kruger` | The less you know, the more confident you feel |
| Incentive-Caused Bias | `/incentives` | People respond to incentives, not intentions |
| Availability Bias | `/availability-bias` | We overweight what comes easily to mind |

### Learning and Meta-Cognition
Models for learning how to learn.

| Model | Skill | One-liner |
|-------|-------|-----------|
| The 5-Hour Rule | `/five-hour-rule` | Dedicate 5 hours/week to deliberate learning |
| T-Shaped Knowledge | `/t-shaped` | Deep expertise in one area, broad knowledge across many |
| Learning Transfer | `/learning-transfer` | Apply knowledge from one domain to another |
| Mental Model Chaining | `/model-chaining` | Connect models across disciplines for deeper insight |

## Meta-Skills

| Skill | What it does |
|-------|-------------|
| `/think` | Analyzes your problem, recommends 3-5 models, runs them in sequence |
| `/chain` | Manually compose a chain of models to run against a decision |
| `/compare` | Run 2-3 models on the same problem and contrast their outputs |
| `/index` | Browse the full model library with search and filters |

## Model chaining: the killer feature

Mental models are powerful alone. They're transformational when chained.

**Example: "Should we enter the enterprise market?"**

```
/chain first-principles > inversion > second-order > trade-offs

Step 1 (First Principles): What are the fundamental truths about enterprise sales?
Step 2 (Inversion): What would make enterprise entry fail completely?
Step 3 (Second-Order): What are the downstream effects of going enterprise?
Step 4 (Trade-Offs): What do we give up by choosing enterprise over SMB?

→ Decision Brief: synthesized recommendation with confidence level
```

Each model's output feeds as context into the next. The chain produces a "decision brief" comparing what each model surfaced.

## How each model works

Every model follows the same structure:

1. **What it is**: One-paragraph explanation
2. **When to use it**: Specific decision contexts
3. **The walkthrough**: Step-by-step prompts that guide you through applying it
4. **Example**: A real-world application
5. **Chains well with**: Links to complementary models
6. **Sources**: Where to go deeper

## Sources

Built on concepts from Aristotle, Jacobi, Bayes, Munger, Kahneman, Schumpeter, Metcalfe and other original thinkers.

## Contributing

Each model is a markdown file in `models/[category]/`. Use the template in `docs/model-template.md`.

---

Built by [David Arnoux](https://www.linkedin.com/in/davidarnoux/) | Part of the [GTM x AI Second Brain](https://github.com/darnoux/gtm-brain)
