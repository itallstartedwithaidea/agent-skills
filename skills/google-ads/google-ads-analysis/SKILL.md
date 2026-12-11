---
name: google-ads-analysis
description: >-
  Use when the user asks how Google Ads is performing: campaign, keyword, search term, device,
  location or impression share numbers, week-over-week or month-over-month comparisons, or any
  question that needs a GAQL query. Gives checked GAQL for API v26 and how to read the results.
  For a sudden drop or spike use performance-diagnosis. For a full account review use google-ads-
  audit.
---

# Google Ads Analysis

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill answers reporting questions about a Google Ads account. It supplies GAQL queries checked against Google Ads API v26, the rules that make a query fail, and a fixed way to present the answer. It reads only and never changes the account.

## Use When

- User asks "how are my campaigns doing" or "how much did we spend last month"
- User asks for CPA, ROAS, CTR, conversions or cost by campaign, ad group, keyword, device, location, day or hour
- User wants a GAQL query written, fixed or explained
- User asks to compare two periods
- User asks about impression share lost to budget or rank

## Implementation

### Before you query

1. Get the customer ID, the date range and the account currency. Don't assume US dollars.
2. Find out which conversions count. Look at `conversion_action.primary_for_goal` before you quote a CPA.
3. Leave out the last few days if conversions arrive late. See the lag query below.

### Queries

Campaign performance:

```sql
SELECT
  campaign.id, campaign.name, campaign.status, campaign.primary_status,
  campaign.advertising_channel_type, campaign.bidding_strategy_type,
  campaign_budget.amount_micros, customer.currency_code,
  metrics.cost_micros, metrics.impressions, metrics.clicks,
  metrics.conversions, metrics.conversions_value
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
  AND campaign.status != 'REMOVED'
ORDER BY metrics.cost_micros DESC
```

Keywords with Quality Score:

```sql
SELECT
  campaign.name, ad_group.name,
  ad_group_criterion.keyword.text, ad_group_criterion.keyword.match_type,
  ad_group_criterion.quality_info.quality_score,
  ad_group_criterion.quality_info.search_predicted_ctr,
  ad_group_criterion.quality_info.creative_quality_score,
  ad_group_criterion.quality_info.post_click_quality_score,
  metrics.cost_micros, metrics.clicks, metrics.conversions
FROM keyword_view
WHERE segments.date DURING LAST_30_DAYS
  AND ad_group_criterion.status = 'ENABLED'
ORDER BY metrics.cost_micros DESC
LIMIT 200
```

Impression share:

```sql
SELECT
  campaign.name, metrics.search_impression_share,
  metrics.search_budget_lost_impression_share,
  metrics.search_rank_lost_impression_share
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
  AND campaign.advertising_channel_type = 'SEARCH'
  AND campaign.status = 'ENABLED'
```

How late conversions arrive:

```sql
SELECT
  segments.conversion_lag_bucket, metrics.conversions
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
```

### Rules that stop a query failing

| Rule | Detail |
|---|---|
| Money is in micros | Divide `cost_micros` and every `_micros` field by 1,000,000 |
| Date presets | `LAST_7_DAYS`, `LAST_14_DAYS`, `LAST_30_DAYS`, `THIS_MONTH`, `LAST_MONTH` and a few more. There is no `LAST_90_DAYS`. Use `BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'` |
| No arithmetic | GAQL has no `SUM`, `GROUP BY` or division. Calculate after you fetch |
| Fields that don't exist | `metrics.conversion_rate`, `metrics.conversion_value`, `metrics.return_on_ad_spend`. Use `metrics.conversions_from_interactions_rate`, `metrics.conversions_value`, and value divided by cost |
| Renamed since v23 | `campaign.start_date` is now `campaign.start_date_time`, and `end_date` is `end_date_time` |
| Segments split rows | Adding `segments.device` returns one row per device. Add the rows up before quoting a total |
| Averages don't add | Never average CTR, CPC, CPA or impression share across rows. Recalculate from the totals |

### Work out totals from the rows

```python
def totals(rows):
    """rows: dicts with cost_micros, impressions, clicks, conversions, value"""
    t = {k: sum(r.get(k, 0) for r in rows)
         for k in ("cost_micros", "impressions", "clicks", "conversions", "value")}
    cost = t["cost_micros"] / 1_000_000
    ratio = lambda a, b: a / b if b else None
    return {
        "cost": cost,
        "ctr": ratio(t["clicks"], t["impressions"]),
        "cpc": ratio(cost, t["clicks"]),
        "conversion_rate": ratio(t["conversions"], t["clicks"]),
        "cpa": ratio(cost, t["conversions"]),
        "roas": ratio(t["value"], cost),
    }
```

### How to present it

1. One sentence that answers the question.
2. Totals: cost, conversions, CPA, and ROAS if the account tracks value.
3. A table of what drives the result, highest cost first.
4. What to do next, with the campaign or keyword named.
5. The date range, the conversion actions counted, and anything left out.

## Best Practices

- Compare equal lengths of time with the same weekdays.
- Judge CPA and ROAS against the user's own target. If they haven't given one, ask.
- Don't call a difference real on a handful of conversions. Five against eight can be chance.
- Say "no data" when a query returns nothing. Never fill the gap with a typical figure.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Performance Diagnosis](../performance-diagnosis/) - Find out why a number moved
- [Google Ads Math](../google-ads-math/) - Forecasts and break-even targets
- [Google Ads Audit](../google-ads-audit/) - Review the whole account
- [Google Ads MCP Connection](../google-ads-mcp/) - Connect an agent to live data

## Keywords

gaql, google ads query language, campaign performance, google ads reporting, impression share, cost micros, period comparison

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
