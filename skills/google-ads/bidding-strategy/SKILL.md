---
name: bidding-strategy
description: >-
  Use when the user asks which Google Ads bid strategy to use, how to set or change a target CPA
  or target ROAS, why Smart Bidding is underspending, overspending or stuck in learning, or
  whether to use portfolio strategies, seasonality adjustments or data exclusions.
---

# Bidding Strategy

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill chooses and tunes Google Ads bid strategies. It matches the strategy to the goal and the amount of conversion data, sets a first target from real results, and reads Google's own status when bidding isn't working.

## Use When

- User asks "should I use Target CPA or Maximize Conversions"
- User asks what target CPA or target ROAS to set
- A campaign stopped spending after a target was changed
- A campaign shows "learning" or "limited"
- User is planning a sale or had a tracking outage

## Implementation

### 1. Check the data feeding it

Smart Bidding aims at whatever is marked primary. Look at that first. A newsletter sign-up counted the same as a sale will pull the bidding toward sign-ups.

```sql
SELECT
  conversion_action.name, conversion_action.category, conversion_action.type,
  conversion_action.primary_for_goal, conversion_action.counting_type,
  conversion_action.value_settings.default_value
FROM conversion_action
WHERE conversion_action.status = 'ENABLED'
```

### 2. Choose

| Situation | Start with |
|---|---|
| Reliable values, sales or scored leads | Maximize conversion value, then add a target ROAS |
| All conversions worth about the same | Maximize conversions, then add a target CPA |
| Few or no conversions yet | Maximize conversions without a target, or Maximize clicks with a CPC cap for a short time |
| Brand terms where being seen is the goal | Target impression share with a CPC cap |
| Tracking is broken | Fix tracking first. No strategy can work around it |

In Search campaigns the targets are now optional settings inside Maximize conversions and Maximize conversion value. In the API they can appear in either place, so read both.

### 3. Set the first target from what's happening now

Use the last 30 days after removing days that are still waiting for conversions. Start at or slightly looser than the actual CPA or ROAS. Then move about 10% to 20% at a time, and wait at least two weeks or one conversion cycle between moves. Those are working habits, not Google limits.

```python
def next_target_cpa(actual_cpa, goal_cpa, step=0.15):
    """Move toward the goal by at most one step."""
    if goal_cpa >= actual_cpa:
        return goal_cpa
    return max(goal_cpa, actual_cpa * (1 - step))

print(next_target_cpa(80, 50))  # 68.0, not 50
```

### 4. Read the status before guessing

```sql
SELECT
  campaign.name, campaign.bidding_strategy_type,
  campaign.bidding_strategy_system_status,
  campaign.primary_status, campaign.primary_status_reasons,
  campaign.maximize_conversions.target_cpa_micros,
  campaign.maximize_conversion_value.target_roas,
  campaign.target_cpa.target_cpa_micros, campaign.target_roas.target_roas,
  campaign_budget.amount_micros,
  metrics.cost_micros, metrics.conversions, metrics.conversions_value
FROM campaign
WHERE campaign.status = 'ENABLED'
  AND segments.date DURING LAST_30_DAYS
```

| Status | What to do |
|---|---|
| `LEARNING_*` | Wait. The ending says what restarted it: setting, budget, conversion type |
| `LIMITED_BY_BUDGET` | If CPA is good, raise the budget. If not, tighten the target |
| `LIMITED_BY_DATA` | Combine campaigns, use a portfolio strategy, or pick a conversion that happens more often |
| `LIMITED_BY_CPC_BID_CEILING` | Raise or remove the cap |
| `LIMITED_BY_INVENTORY` | Not enough searches. Add keywords or widen the match |
| `MISCONFIGURED_*` | Fix the setting named in the status |

### 5. Special cases

| Case | Use |
|---|---|
| Short sale of 1 to 7 days with a very different conversion rate | Seasonality adjustment |
| Tracking was down | Data exclusion for those click dates |
| Several small campaigns with the same goal | Portfolio strategy |
| Not sure which strategy wins | A campaign experiment |

## Best Practices

- Leave it alone while it learns. Each big change starts the wait again.
- Don't judge the last few days. Late conversions make recent CPA look worse than it is.
- Manual bid adjustments for location, time and most audiences are ignored by Smart Bidding. A device adjustment of -100% still works.
- If spend falls after tightening a target, the target is too tight for the auction. Loosen it before you rebuild anything.
- Enhanced CPC has been retired for Search and Display. Ignore advice that recommends it.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Budget Optimization](../budget-optimization/) - Budgets and targets work together
- [Google Ads Math](../google-ads-math/) - Find the break-even target
- [Offline and Enhanced Conversions](../offline-enhanced-conversions/) - Feed bidding better data
- [Campaign Experiments](../campaign-experiments/) - Test before switching

## Keywords

smart bidding, target cpa, target roas, maximize conversions, maximize conversion value, learning period, portfolio bidding, seasonality adjustment, data exclusion

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
