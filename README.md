# Token Budget Advisor for Product Managers

**Control response depth before Claude answers. Perfect for busy PMs who need to manage time, attention, and token budgets.**

---

## The Problem

You ask Claude for a roadmap. You get 2,000 tokens of response.

You asked for a "quick outline" but wanted "full detail with KPIs."

You need an "executive summary" but got "comprehensive analysis."

**You didn't know your options upfront.**

---

## What TBA-PM Does

Before answering any PM question, TBA-PM offers you **four depth levels** with estimated token counts.

**Pick your depth. Get exactly what you need.**

---

## The Four Levels

| Level | Depth | Use For | Token Range |
|-------|-------|---------|-------------|
| **1** | Executive (25%) | Quick decisions | Short |
| **2** | Balanced (50%) | Standard work | Medium |
| **3** | Detailed (75%) | Planning & analysis | Long |
| **4** | Exhaustive (100%) | Strategic work | Everything |

---

## Real Examples

### Example 1: Quick Market Decision

```
You: "Should we enter the GCC market? Quick answer only."

TBA-PM: "I'll respond at Level 1 (Executive)..."

Response: 2-3 sentences with the key decision, top reason, next step.
```

### Example 2: 6-Month Roadmap

```
You: "Create a detailed 6-month roadmap with KPIs and dependencies."

TBA-PM: "Roadmaps typically need structure. Here are your options:

[1] Outline only (20% depth)
[2] Quarterly breakdown (50% depth) 
[3] Monthly detail + KPIs + risks (75% depth)
[4] Everything including weekly tasks (100% depth)

Which level?"

You: "Level 3"

Response: Full quarterly roadmap with KPIs, risks, dependencies, timelines.
```

### Example 3: Competitive Analysis

```
You: "Analyze our top 5 competitors in the GCC market."

TBA-PM: "Competitive analysis options:

[1] Key findings only (25% depth)
[2] Findings + context (50% depth)
[3] Full analysis with positioning & gaps (75% depth)
[4] Exhaustive with market sizing & recommendations (100% depth)

Which level?"

You: "Level 3"

Response: Detailed competitor breakdown, positioning, strengths/weaknesses, market gaps.
```

---

## Why This Matters

### For Busy PMs

✅ **Control upfront** — Know depth before Claude responds  
✅ **Save time** — Get 25% response instead of 100% when you need it  
✅ **Budget attention** — 2-minute read vs. 20-minute deep dive  
✅ **Strategic choice** — Decide complexity based on your need  

### For Teams

✅ **Consistency** — Team sets depth once per session  
✅ **Efficiency** — No time wasted on over/under-depth  
✅ **Quality** — Depth matches decision requirement  
✅ **Transparency** — Everyone knows token/attention cost upfront  

---

## Depth Levels Explained

### Level 1: Executive (25%)
**For:** Quick decisions, leadership briefs, time-constrained work  
**Length:** 2-4 sentences  
**Includes:** Key takeaway + top reasons + decision required  
**Omits:** Details, alternatives, analysis  

**Example (Roadmap):**
```
RECOMMENDATION: Launch Feature A in Q1, Feature B in Q2.

Key drivers: Feature A addresses 40% of support tickets. 
Feature B unlocks enterprise tier ($500K+). No blockers.

Decision: Proceed?
```

### Level 2: Balanced (50%)
**For:** Most PM work, standard roadmaps, team coordination  
**Length:** 2-4 paragraphs  
**Includes:** Full recommendation + context + 1-2 examples + top risks  
**Omits:** Deep analysis, exhaustive alternatives, minute planning  

**Example (Roadmap):**
```
Q1: Feature A (Core)
  → Addresses 40% of support tickets
  → 6 weeks build + 2 weeks test
  → Success metric: 30% support reduction
  → Risk: Dependent on API integration

Q2: Feature B + Scaling
  → Unlocks enterprise tier ($500K ARR)
  → 8 weeks + 2 weeks optimization
  → Risk: New infrastructure needed

Q3: Regional Expansion (GCC)
  → $2.5B market opportunity
  → 8 weeks localization + partnerships
```

### Level 3: Detailed (75%)
**For:** Strategic planning, market analysis, stakeholder roadmaps  
**Length:** Multiple sections, structured breakdown  
**Includes:** Complete strategy + pros/cons + KPIs + timeline + dependencies + resources + contingencies  
**Omits:** Exhaustive edge cases, every alternative  

**Example (Roadmap):**
```
STRATEGY: Core stability → customer traction → market expansion
North Star: $2M ARR by end of Q2

Q1: STABILITY & RETENTION
  Feature A: Customer automation
    → 40% of support tickets
    → 6 weeks dev + 2 weeks test
    → Owner: Backend team (4 people)
    → Success: Support tickets down 30%
    → Risk: 3rd party API dependency
    → Contingency: In-house solution (6 extra weeks)

Q2: MONETIZATION
  Feature B: Enterprise tier
    → $500K+ ARR opportunity
    → 8 weeks + 2 weeks optimization
    → Success: 5 enterprise customers, $50K MRR
    → Risk: Custom integrations
    → Contingency: Phased rollout

Q3: EXPANSION (GCC)
  → TAM: $2.5B
  → 4 weeks localization + 4 weeks partnerships
  → Success: 10 customers, $100K ARR in GCC
  → Risk: Payment integrations, compliance
  → Contingency: UAE-first, then KSA

KPIs: Q1: Support -30%, NPS +5 | Q2: $50K MRR, 99.95% uptime | Q3: GCC $100K ARR
```

### Level 4: Exhaustive (100%)
**For:** Board updates, major strategic bets, comprehensive market research  
**Length:** No limits  
**Includes:** Everything — all alternatives, detailed research, all contingencies, resource allocation, change management, stakeholder communication  
**Omits:** Nothing  

---

## How It Works

### 1. You Signal Depth
```
"Give me the short version"        → Level 1 (Executive)
"Detailed roadmap"                 → Level 3 (Detailed)
"Executive summary"                → Level 1 (Executive)
"Full market analysis"             → Level 4 (Exhaustive)
```

### 2. TBA-PM Estimates
- Input tokens (your question)
- Complexity (type of PM task)
- Response window (token budget range)
- Depth options with estimates

### 3. You Choose
Pick 1, 2, 3, or 4 (or let TBA default for your task type)

### 4. Get Exactly That Depth
Response matches your chosen level exactly.

---

## Default Depths by PM Task Type

**Quick Decisions:** Level 2 (Balanced)  
**Roadmap Planning:** Level 3 (Detailed)  
**Market/Competitive Analysis:** Level 3-4 (Detailed to Exhaustive)  
**PRD/Specification:** Level 3 (Detailed)  
**Team Communication:** Level 1-2 (Executive to Balanced)  
**Strategic Planning:** Level 4 (Exhaustive)  

---

## Real PM Workflows

### Scenario 1: Daily Standup (5 minutes)

```
You: "Quick check — should we delay the Q2 launch?"

TBA-PM: Level 1 (Executive) — 2-3 sentences max

Response: Single recommendation with top reason and next step.
```

### Scenario 2: Roadmap Planning (1 hour)

```
You: "Create a detailed 6-month roadmap with KPIs and dependencies."

TBA-PM: Level 3 (Detailed) — structured breakdown

Response: Quarterly breakdown with KPIs, timelines, dependencies, resource needs.
```

### Scenario 3: Board Presentation (deep dive)

```
You: "Build comprehensive 18-month vision with all details."

TBA-PM: Level 4 (Exhaustive) — everything included

Response: Complete strategic vision with market research, competitive landscape, 
contingencies, resource planning, and change management.
```

### Scenario 4: Team Brief

```
You: "Explain the GCC market entry strategy to the team."

TBA-PM: Level 2 (Balanced) — context but concise

Response: Clear explanation with context, key points, one example, top risks.
```

---

## Who This Helps

✅ **Busy PMs** — Control depth, save time  
✅ **Founders** — Get answers at the speed you need  
✅ **Product Leads** — Manage team expectations  
✅ **Strategic Thinkers** — Deep dives when needed  
✅ **Teams** — Consistency in response depth  

---

## The Benefits

| Benefit | How |
|---------|-----|
| **Save Time** | Get 25% response instead of 100% |
| **Clear Choices** | Know options upfront |
| **Right Depth** | Response matches your need |
| **Budget Conscious** | Manage attention/token costs |
| **Flexible** | Easily switch depth if needed |
| **Transparent** | Token estimates shown upfront |

---

## Precision Note

TBA-PM uses **heuristic estimation**, not real tokenization:
- Accuracy: ~85-90%
- Variance: ±15%
- Fast and useful for decision-making

This is good enough for PM work (no need for perfect accuracy).

---

## Example: The Difference Depth Makes

### Same Question, Different Depths

**Question:** "Competitive analysis for the GCC B2B SaaS market"

**Level 1 (25%):**
```
Top competitors: ABC, XYZ, DEF
Key gap: No cross-GCC solution
Your advantage: Arabic-first approach
Recommend: Proceed with GCC launch
```
*Time to read: 30 seconds*

**Level 2 (50%):**
```
Top 5 competitors with positioning:
  ABC (market leader, English-only, $2B ARR)
  XYZ (strong in UAE, limited KSA, $500M ARR)
  DEF (fintech specialist, compliance leader, $200M ARR)

Market gaps:
  • No cross-GCC player (all Saudi or UAE only)
  • No Arabic-native product (English dominates)
  • No government-focused solution

Your positioning:
  Arabic-first + cross-GCC + government partnerships

Recommend: Launch in UAE first, then KSA
```
*Time to read: 3-4 minutes*

**Level 3 (75%):**
```
DETAILED COMPETITIVE ANALYSIS

Competitor 1: ABC Solutions
  Market position: #1 in GCC SaaS
  Funding: $500M Series D
  TAM capture: ~8% of $2.5B market
  Strengths: Brand, distribution, feature set
  Weaknesses: English-only, no government relationships, high pricing ($300/mo)
  Strategy: Horizontal SaaS play, all verticals
  Threat level: High

[Repeat for 4 more competitors]

MARKET GAPS ANALYSIS
  [Detailed positioning gaps, unmet needs]

OPPORTUNITY ASSESSMENT
  [TAM/SAM/SOM with your positioning]

RECOMMENDED ENTRY STRATEGY
  [Detailed GTM with timeline]
```
*Time to read: 15-20 minutes*

**Level 4 (100%):**
```
[Everything above plus:]
  - Detailed pricing analysis
  - Customer interview summaries
  - Technology stack comparison
  - Regulatory landscape by country
  - Partnership ecosystem mapping
  - Detailed GTM with quarterly milestones
  - Risk register with contingencies
  - Resource allocation
  - Stakeholder communication plan
```
*Time to read: 30-45 minutes*

**Same analysis. Different depths. Your choice upfront.**

---

## Getting Started

1. **Ask a PM question** — roadmap, strategy, analysis, etc.
2. **Signal depth if you want** — "executive summary", "detailed", "quick answer"
3. **Or let TBA-PM offer options** — you choose which depth
4. **Get exactly that depth** — no more, no less

---

## License

MIT — Use, modify, share freely with attribution.

---

## Version History

**v1.0** (Current) — Token Budget Advisor specialized for Product Managers
- 4 depth levels optimized for PM workflows
- PM task type classification (roadmaps, analysis, PRDs, etc.)
- Default depths for common PM tasks
- Real examples for each depth level
- 579 lines of comprehensive guidance

---

**Control your response depth. Save time. Get exactly what you need.**

