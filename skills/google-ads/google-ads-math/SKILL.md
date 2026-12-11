---
name: google-ads-math
description: >-
  Use when the user wants PPC numbers worked out from figures they give: break-even CPA or ROAS,
  target setting, budget and conversion forecasts, pacing, impression share opportunity, lead
  value, or whether a test result could be chance. Needs no account access.
---

# Google Ads Math

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill does the arithmetic behind Google Ads decisions. It works from numbers the user gives and shows the inputs, the formula and the result. Forecasts are labelled as estimates, with the assumption that matters most stated.

## Use When

- User asks "what's my break-even ROAS" or "what CPA can I afford"
- User asks how many clicks, leads or sales a budget would bring
- User asks whether spend is on track for the month
- User asks what more budget could bring in
- User asks whether one ad or page really beat another

## Implementation

| Question | Formula |
|---|---|
| CPA | cost / conversions |
| ROAS | conversion value / cost |
| Break-even ROAS | 1 / profit margin |
| Break-even CPA, sales | order value x profit margin |
| Break-even CPA, leads | customer value x profit margin x share of leads that become customers |
| Clicks from a budget | budget / CPC |
| Monthly budget | daily budget x 30.4 |
| Impressions you could have had | impressions / impression share |

```python
from math import erf, sqrt

def break_even(order_value, margin, close_rate=1.0):
    """margin and close_rate are between 0 and 1. Use close_rate for lead generation."""
    return {"cpa": order_value * margin * close_rate, "roas": 1 / margin}

def forecast(daily_budget, cpc, conversion_rate, days=30.4):
    spend = daily_budget * days
    clicks = spend / cpc
    conversions = clicks * conversion_rate
    return {"spend": spend, "clicks": clicks, "conversions": conversions,
            "cpa": spend / conversions if conversions else None}

def pacing(spent, day, days_in_month, monthly_budget):
    """day = full days finished so far"""
    return {"projected": spent / day * days_in_month,
            "daily_needed": (monthly_budget - spent) / (days_in_month - day)}

def could_be_chance(clicks_a, conv_a, clicks_b, conv_b):
    """Two-sided p-value for two conversion rates. Under 0.05 is the usual bar."""
    pooled = (conv_a + conv_b) / (clicks_a + clicks_b)
    se = sqrt(pooled * (1 - pooled) * (1 / clicks_a + 1 / clicks_b))
    z = abs(conv_a / clicks_a - conv_b / clicks_b) / se
    return 2 * (1 - 0.5 * (1 + erf(z / sqrt(2))))

print(break_even(120, 0.40))                # cpa 48.0, roas 2.5
print(break_even(3000, 0.30, 0.20))         # a lead is worth up to 180.0
print(forecast(75, 1.80, 0.035))            # 1,267 clicks, 44.3 conversions, cpa 51.43
print(pacing(1800, 12, 30, 5000))           # projected 4500, needs 177.78 a day
print(could_be_chance(1000, 30, 1000, 42))  # 0.15, so it could be chance
```

## Best Practices

- Use profit margin after product cost, shipping and fees. Ask which margin the user has given you.
- Set the target CPA below break-even. At break-even the ads make nothing.
- Extra budget usually costs more per conversion than the spend before it. Show a second case with CPA 20% to 30% higher, and say that range is an assumption.
- Impression share estimates assume the missed searches would perform like the ones you got. They often don't.
- The chance test needs whole conversions and at least a handful on each side. Don't check daily and stop on the first good result.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Budget Optimization](../budget-optimization/) - Decide where the money goes
- [Bidding Strategy](../bidding-strategy/) - Turn break-even into a bid target
- [Campaign Experiments](../campaign-experiments/) - Set up a fair test

## Keywords

break-even roas, target cpa, ppc calculator, budget forecast, budget pacing, statistical significance, lead value, profit margin

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
