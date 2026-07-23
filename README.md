# Marketing Analytics — Budget Optimization & Decision Analysis for a start up 

**Tools:** Excel Solver, Decision Tree Analysis, Linear Programming  
**Context:** Graduate coursework — Johns Hopkins Carey Business School  
**Client:** MirWork — an early-stage AI startup specializing in automated resume tailoring and job matching

---

## Overview

Developed a quantitative decision framework to help MirWork solve a make-versus-buy marketing problem under uncertainty. The analysis combined linear programming optimization with decision tree analysis to recommend the most cost-effective and risk-aware marketing strategy within a $7,000 advertising budget.

---

## Problem Statement

MirWork needed to decide:
1. **How to allocate a $7,000 advertising budget** across platforms and campaign types to maximize conversions
2. **Whether to build in-house marketing capacity or outsource** to an external agency — a classic make-vs-buy decision under uncertainty

---

## Proposed Approach

### Part 1 — Linear Programming Optimization (Excel Solver)

Formulated a linear programming model to allocate impressions across:
- **3 platforms:** LinkedIn, Instagram, TikTok
- **3 campaign types:** Brand Awareness (BA), Product Promotion (PP), Employer Branding (EB)

**Objective:** Maximize total conversions across all platforms

**Key constraints:**
- Total spend ≤ $7,000
- Brand Awareness ≥ 300,000 impressions
- Product Promotion ≥ 120,000 impressions
- Employer Branding ≥ 60,000 impressions
- All decision variables ≥ 0

**Cost per 1,000 impressions:**

| Platform | Cost |
|---|---|
| LinkedIn | $6.60 |
| Instagram | $8.00 |
| TikTok | $6.00 |

**Expected conversions per 1,000 impressions:**

| Campaign Type | LinkedIn | Instagram | TikTok |
|---|---|---|---|
| Brand Awareness | 0.40 | 0.60 | 0.40 |
| Product Promotion | 0.50 | 0.40 | 0.55 |
| Employer Branding | 0.65 | 0.35 | 0.25 |

The Solver Answer Report confirmed an optimal solution satisfying all constraints. The Sensitivity Report identified binding constraints and quantified how changes in conversion rates or costs would affect the recommended allocation.

---

### Part 2 — Decision Tree Analysis (Make vs. Buy)

Built a decision tree to compare in-house vs. outsourced marketing under uncertainty, incorporating:
- Fixed costs: Outsourcing = $100,000 | In-house = $70,000
- Performance scenarios with assigned probabilities
- An additional uncertainty layer for in-house: hire quality (high-skill, medium-skill, poor-hire)

**Outsourcing Expected Value:**

| Scenario | Probability | Net Payoff |
|---|---|---|
| Strong Performance | 0.50 | $100,000 |
| Average Performance | 0.30 | $20,000 |
| Weak Performance | 0.20 | –$50,000 |

**EV(Outsource) = $46,000**

**In-House Expected Value (optimal platform mix):**

| Hire Quality | Probability | Net Payoff |
|---|---|---|
| High-skill | 0.30 | $110,000 |
| Medium-skill | 0.40 | $40,000 |
| Poor-hire | 0.30 | –$10,000 |

**EV(In-house) = $46,000**

---

## Key Findings

| Metric | Outsource | In-House |
|---|---|---|
| Expected Value | $46,000 | $46,000 |
| Worst-case outcome | –$50,000 | –$10,000 |
| Best-case outcome | $100,000 | $110,000 |

Since both options yield the same EV, the recommendation is driven by **risk and long-term strategy**:

- ✅ In-house is recommended — lower downside risk, slightly higher upside, and builds institutional knowledge over time
- ✅ Diversified channel mix (LinkedIn + TikTok + Instagram) consistently outperforms single-platform strategies across all hiring scenarios
- ✅ Selective outsourcing of specialized tasks (e.g., video editing, brand assets) can complement the in-house model without large retainer commitments

---

## Technical Skills Demonstrated

- Linear programming formulation (objective, decision variables, constraints)
- Excel Solver (Simplex LP) — Answer Report, Sensitivity Report, Limits Report
- Decision tree construction and expected value calculation
- Scenario analysis and downside risk evaluation
- Make-vs-buy decision framework under uncertainty
- Managerial interpretation of quantitative outputs
