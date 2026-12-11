---
name: campaign-experiments
description: >-
  Use when the user wants to test a Google Ads change before committing: a new bid strategy, AI
  Max, broad match, a landing page, ad copy, or Performance Max against Shopping. Covers choosing
  the test, working out how long it needs, and reading the result honestly.
---

# Campaign Experiments

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill plans Google Ads experiments and reads their results. It turns an idea into one testable change, works out whether the campaign has enough traffic to show a difference, and stops people from calling a winner too early.

## Use When

- User asks "should I switch to X" and it can be tested
- User wants an A/B test of bidding, match types, pages or ads
- User asks if an experiment has finished or who won
- User is thinking about AI Max or leaving Dynamic Search Ads

## Implementation

### 1. Write the test down first

```text
Change:    Target CPA to Target ROAS on "Search - Non-brand". Nothing else changes.
Expect:    More revenue at the same ROAS
Decide on: Conversion value / cost
Watch:     Cost, conversions
Split:     50/50
Length:    6 weeks, with the first 2 left out as learning time
We switch if: ROAS is no worse than before and value is up, at 95% confidence
```

### 2. Check it can work

```python
from math import ceil

def clicks_needed(base_rate, lift):
    """Clicks in EACH arm to detect a relative lift, 95% confidence and 80% power."""
    p1, p2 = base_rate, base_rate * (1 + lift)
    return ceil((1.96 + 0.84) ** 2 * (p1 * (1 - p1) + p2 * (1 - p2)) / (p2 - p1) ** 2)

print(clicks_needed(0.04, 0.20))  # 10302 clicks in each arm
print(clicks_needed(0.04, 0.50))  # 1859
```

If the campaign would need more than about two or three months, test something bigger, combine campaigns, or tell the user the test can't answer the question.

### 3. Pick the type

| Test | Use |
|---|---|
| Bidding, match types, structure, landing page | Custom Search experiment |
| AI Max on an existing Search campaign | AI Max experiment |
| Headlines or descriptions over many campaigns | Ad variation |
| Performance Max against Standard Shopping | Performance Max experiment |
| Audiences or creative in Demand Gen | Demand Gen experiment |

Dynamic Search Ads are due to move to AI Max automatically. Google [delayed that](https://developers.google.com/ads/blog/posts/2026/06/dynamic-search-ads-dsa-automigration) from September 2026 to February 2027. Testing before then lets the user choose instead of having it done for them.

### 4. Run it

- Don't edit either side during the test. If something urgent has to change, change both.
- Avoid sales, holidays and site launches.
- Leave out the learning weeks and the days still waiting for conversions.

### 5. Read it

```sql
SELECT
  experiment.name, experiment.type, experiment.status,
  experiment.start_date, experiment.end_date,
  experiment_arm.name, experiment_arm.control,
  experiment_arm.traffic_split, experiment_arm.campaigns
FROM experiment_arm
```

Then pull cost, conversions and value for the campaigns in each arm over the same dates.

| Result | Say |
|---|---|
| Clear win on the measure chosen at the start | Apply it, and watch for two weeks |
| Clear loss | End it and record what was learned |
| No clear difference | "The test didn't find a difference." That isn't proof they're equal |
| Wins on a different measure only | Treat it as an idea for the next test |

## Best Practices

- One change per test.
- Pick the deciding measure before launch and don't swap it later.
- Checking daily and stopping on a good day produces false winners.
- A before-and-after comparison is not an experiment. Season, stock and competitors change too.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Bidding Strategy](../bidding-strategy/) - What to test
- [Google Ads Math](../google-ads-math/) - Check for chance
- [Ad Copy Generation](../ad-copy-generation/) - Write the variations

## Keywords

google ads experiments, ab test, campaign experiment, ad variations, sample size, statistical significance, ai max test, dsa migration

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
