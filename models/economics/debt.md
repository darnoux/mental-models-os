---
name: Debt
slug: debt
category: economics
source: "Classical Economics; Richard Thaler, behavioral economics (1980)"
difficulty: intermediate
decision_types: [investment, strategy, risk, product, operations]
chains_well_with: [compound-interest, trade-offs, second-order-thinking, incentives, creative-destruction]
opposite_of: equity-thinking
---

# Debt

> Borrowing from the future accelerates what you can do today, but it commits you to a future you may not be able to pay for.

## What It Is

Debt is the mechanism of pulling future resources into the present. Financial debt is the most familiar form: you borrow capital today and commit to returning it with interest from future earnings. But debt as a mental model extends well beyond balance sheets. Technical debt accumulates when you build software quickly at the cost of maintainability. Relationship debt builds when you consistently take from a network without giving back. Reputational debt forms when you overpromise and underdeliver. Organizational debt grows when you promote people before they are ready or make hiring decisions you know are suboptimal.

What all forms of debt share: they let you do something now that would otherwise require more time or resources, but they create a future obligation that is often larger than the original amount borrowed. Interest is universal. Technical shortcuts compound into rewrites. Relationship withdrawals compound into cooled networks. And because the payment comes later, the connection between the original borrowing decision and the repayment cost is psychologically distant. This is why debt is consistently mismanaged: the benefit is immediate and vivid, the cost is deferred and abstract.

The sophisticated use of debt is leverage: borrowing to accelerate investment in something with returns that exceed the interest cost. This is the entire logic of business investment, venture capital and mortgage financing. The trap is borrowing to cover consumption rather than to fund investment. Debt on appreciating assets with productive use is a wealth-building tool. Debt on depreciating assets or ongoing operating costs is a wealth-destruction tool wearing the costume of a solution.

## When to Use It

Use this model when you're:
- Evaluating a financial borrowing decision (line of credit, venture debt, mortgage)
- Auditing your technical architecture or codebase for accumulated technical shortcuts
- Assessing your own energy and commitments: are you drawing down reserves faster than you're replenishing them?
- Deciding whether to launch something quickly versus doing it properly

**Don't use it when:** You are in a context where the "debt" metaphor misleads. Some obligations do not compound and do not need repayment: one-time decisions with discrete costs that do not accrue interest should be analyzed differently. The debt model is most powerful for recurring or compounding obligations.

## The Walkthrough

### Step 1: Identify what is being borrowed and from where
Any time you are doing something faster, cheaper or easier today by accepting a worse future state, you are taking on debt. Name what is being borrowed: capital, time, quality, goodwill, maintainability. Name the source: future cash flows, future engineering capacity, future relationship capital. Making the borrowing explicit is the most important step, because most debt is taken on implicitly.

### Step 2: Calculate the interest rate
What is the cost of carrying this debt over time? For financial debt: the stated interest rate plus fees. For technical debt: estimate the drag on engineering velocity per quarter as the codebase degrades. For relationship debt: how much reciprocity do you owe before you can ask again? For reputation debt: what is the cost of one major expectation failure on future credibility? High-interest debt demands urgency. Low-interest, well-collateralized debt can be carried patiently.

### Step 3: Assess the investment case
Is the debt funding something that will generate returns greater than the carrying cost? A startup taking on $2M in venture debt to fund a product sprint that will double ARR has a compelling investment case. A founder maxing personal credit cards to fund marketing spend without product-market fit does not. The key question: will the thing this debt enables produce enough return to repay the principal and the interest, and when?

### Step 4: Build a repayment plan before borrowing
The time to plan repayment is before you take on debt. For financial debt: model the cash flows. For technical debt: schedule dedicated refactoring sprints. For relationship debt: identify what you will do to give back. Debt taken without a repayment plan is almost always regretted: the obligation grows while the urgency to address it decays, until a crisis forces a painful reconciliation.

## Example

**Decision:** A product team wants to ship a new integration feature in 3 weeks to land a key enterprise deal. The clean implementation would take 8 weeks. The fast version involves hardcoding several values and skipping test coverage.

**Applying Debt:**
- Step 1: What is being borrowed: 5 weeks of engineering time that would have gone into proper architecture and test coverage. Borrowed from: future engineering capacity and system maintainability.
- Step 2: Interest rate: the fast implementation creates code that will require refactoring before any future integrations can be built cleanly. Estimated drag: 3-4 engineering days per future integration (of which there are 10+ on the roadmap). Total interest: 30-40 engineering days, spread over the next 12 months. That is roughly 1.5 months of engineering capacity.
- Step 3: Investment case: the enterprise deal is $180K ARR. The 5 weeks saved allows the company to close it in Q1 instead of Q2. At current burn, that is 2.5 months of runway difference. The investment case is strong: the return substantially exceeds the carrying cost.
- Step 4: Repayment plan: schedule a 2-week refactoring sprint after the deal closes and the integration is live. Explicitly track the technical debt item on the roadmap so it does not disappear. Assign an owner.

## Chains Well With

- **Compound Interest** (`/compound-interest`): Debt and compound interest are mirror images. Compound interest is how wealth grows; compounding debt is how it is destroyed. Use together when analyzing any long-duration financial decision.
- **Second-Order Thinking** (`/second-order-thinking`): The most dangerous debts are those where the second and third-order consequences are invisible at the time of borrowing. Always run the second-order check.
- **Incentives** (`/incentives`): The people who take on debt are often not the ones who pay it back. This misalignment (managers who borrow, shareholders who repay; engineers who take shortcuts, future engineers who maintain) explains why debt consistently exceeds optimal levels.

## Go Deeper

- *The Intelligent Investor* by Benjamin Graham: debt in the context of financial analysis and investment risk
- *Working in Public* by Nadia Eghbal: technical debt and maintenance burden in open source software
- *Debt: The First 5,000 Years* by David Graeber: anthropological and historical treatment of debt as a social institution
