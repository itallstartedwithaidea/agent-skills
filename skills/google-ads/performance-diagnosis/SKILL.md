---
name: performance-diagnosis
description: >-
  Use when a Google Ads number changed and the user wants to know why: conversions dropped, CPA or
  CPC jumped, spend or impressions fell, a campaign stopped serving, or results suddenly improved.
  Works through tracking, account changes, budget, auction and demand in order, with the query for
  each.
---

# Performance Diagnosis

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill finds the cause of a change in Google Ads performance. It checks causes in the order that rules out the most first, and ends with one stated cause, the evidence, and what would prove it wrong.

## Use When

- "Why did my conversions drop?" or "Why did my CPA jump?"
- "My ads stopped showing" or "Why isn't this campaign spending?"
- "Clicks are up but sales are down"
- A weekly report shows a change nobody planned

## Implementation

### 1. Pin down the change

Get the date it started, which campaigns, and how big it is. Pull daily numbers for 60 days so the start date shows:

```sql
SELECT
  segments.date, campaign.name, campaign.advertising_channel_type,
  metrics.impressions, metrics.clicks, metrics.cost_micros,
  metrics.conversions, metrics.conversions_by_conversion_date, metrics.conversions_value
FROM campaign
WHERE segments.date BETWEEN '2026-01-01' AND '2026-03-01'
ORDER BY segments.date
```

### 2. See which part moved

CPA is CPC divided by conversion rate, so a CPA change always comes from one or both:

```python
from math import log

def cpa_split(before, after):
    """Each is (cost, clicks, conversions). Returns the share of the CPA change from each part."""
    cpc = log((after[0] / after[1]) / (before[0] / before[1]))
    cvr = -log((after[2] / after[1]) / (before[2] / before[1]))
    total = cpc + cvr
    return {"cpc": round(cpc / total, 2), "conversion_rate": round(cvr / total, 2)}

print(cpa_split((1000, 500, 50), (1100, 500, 30)))
# {'cpc': 0.16, 'conversion_rate': 0.84}: look at the site and tracking, not bids
```

| Pattern | Look at |
|---|---|
| Conversions fell, clicks steady | Tracking, then the website, then traffic mix |
| Impressions fell | Budget, status, policy, targets, then demand |
| CPC rose, impression share fell | Auction: competitors or ad quality |
| Everything fell together on one day | An account change, a billing stop or an outage |
| Only the last few days look bad | Conversions that haven't arrived yet |

### 3. Check causes in this order

**Late conversions.** If the drop covers only recent days, compare with how the same number of days looked at the time last month. Stop here if that explains it.

**Tracking.** Did one conversion action stop while others carried on? Ask for the real order or lead count from the store or CRM. If that didn't drop, it's tracking.

```sql
SELECT
  segments.date, segments.conversion_action_name, metrics.all_conversions
FROM customer
WHERE segments.date DURING LAST_30_DAYS
ORDER BY segments.date
```

**Account changes.** The API keeps 30 days and needs a date range and a limit:

```sql
SELECT
  change_event.change_date_time, change_event.user_email, change_event.client_type,
  change_event.change_resource_type, change_event.resource_change_operation,
  change_event.changed_fields, campaign.name
FROM change_event
WHERE change_event.change_date_time DURING LAST_14_DAYS
ORDER BY change_event.change_date_time DESC
LIMIT 1000
```

Look for `GOOGLE_ADS_RECOMMENDATIONS_SUBSCRIPTION` in `client_type`. Those are recommendations Google applied by itself.

**Not serving.** Google states its reason:

```sql
SELECT
  campaign.name, campaign.status, campaign.primary_status,
  campaign.primary_status_reasons, campaign.bidding_strategy_system_status
FROM campaign
WHERE campaign.status = 'ENABLED'
  AND campaign.primary_status != 'ELIGIBLE'
```

**Budget or auction.** Compare impression share lost to budget and to rank, before and after. Lost to rank going up with no change on your side points to competitors.

**Traffic mix.** Compare device, location, network and match type. A new mix can move the total while each part stays the same.

**Website.** Price, stock, page speed, a broken form, a new cookie banner. Test the form yourself on a phone.

**Demand.** Compare with the same weeks last year, and check Google Trends. If impressions fell but impression share held, fewer people searched.

### 4. Report it

```text
Cause:      The "Purchase" tag stopped on March 3.
Evidence:   Purchase conversions went from about 12 a day to 0. Store orders didn't change.
Confidence: High
Ruled out:  Budget, bidding and auction. Impression share was flat.
Fix:        Restore the tag, then add a data exclusion for March 3 to 5.
Would change my mind: store orders also falling on those dates.
```

## Best Practices

- Don't change bids or budgets until tracking has been ruled out.
- Two things happening on the same date isn't proof. Look for the mechanism.
- If the cause isn't clear, say so and name the one check that would settle it.
- Small accounts move a lot by chance. Ten conversions one week and six the next may mean nothing.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Google Ads Analysis](../google-ads-analysis/) - More queries
- [Conversion Tracking](../conversion-tracking/) - Fix the tag
- [Bidding Strategy](../bidding-strategy/) - Read bid strategy status
- [Competitor Analysis](../competitor-analysis/) - When the auction moved

## Keywords

conversions dropped, cpa increased, ads not showing, campaign not spending, change history, performance drop, root cause, conversion lag

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
