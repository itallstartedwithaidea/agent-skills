---
name: placement-review
description: >-
  Use when the user wants to see which websites, apps, YouTube channels or videos showed their
  Google ads, exclude bad placements, cut app or kids' content traffic, or check brand safety for
  Display, Video, Demand Gen or Performance Max.
---

# Placement Review

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill reviews where Display, YouTube and Performance Max ads appeared, and builds an exclusion list the user can check before it goes live. It looks at relevance and real results, not just click rate.

## Use When

- User asks "where are my ads showing"
- User sees lots of clicks and no conversions from Display or YouTube
- User wants to block apps, games, kids' channels or specific sites
- User asks about brand safety
- User asks which placements Performance Max uses

## Implementation

### Display and YouTube

```sql
SELECT
  group_placement_view.placement, group_placement_view.display_name,
  group_placement_view.placement_type, group_placement_view.target_url,
  campaign.name, metrics.impressions, metrics.clicks,
  metrics.cost_micros, metrics.conversions
FROM group_placement_view
WHERE segments.date DURING LAST_30_DAYS
ORDER BY metrics.cost_micros DESC
LIMIT 1000
```

Use `detail_placement_view` for single videos and pages. Types are `WEBSITE`, `MOBILE_APPLICATION`, `MOBILE_APP_CATEGORY`, `YOUTUBE_CHANNEL`, `YOUTUBE_VIDEO` and `GOOGLE_PRODUCTS`.

### Performance Max

This report has impressions only. It can't show cost or conversions by placement, so don't estimate them:

```sql
SELECT
  performance_max_placement_view.placement,
  performance_max_placement_view.display_name,
  performance_max_placement_view.placement_type,
  performance_max_placement_view.target_url,
  campaign.name, metrics.impressions
FROM performance_max_placement_view
WHERE segments.date DURING LAST_30_DAYS
ORDER BY metrics.impressions DESC
LIMIT 1000
```

### Sort them

```python
def review(p, target_cpa):
    """p: placement_type, clicks, impressions, cost, conversions"""
    if p["conversions"] > 0:
        return "keep"
    if p["cost"] >= 2 * target_cpa:
        return "propose excluding: cost is twice the target CPA with no conversions"
    if p["placement_type"] == "MOBILE_APPLICATION" and p["impressions"] >= 500 \
            and p["clicks"] / p["impressions"] > 0.05:
        return "look at it: very high click rate in an app, often accidental taps"
    return "keep watching"

print(review({"placement_type": "WEBSITE", "clicks": 90, "impressions": 9000,
              "cost": 120, "conversions": 0}, 50))
```

Then read the names. Exclude on relevance whatever the numbers say: kids' channels for a business that sells to adults, content in a language the site doesn't support, and anything the client wouldn't want to appear beside.

### Where to exclude

| Level | Use for |
|---|---|
| Account | Never acceptable anywhere. Also covers Performance Max |
| Shared placement list | Reuse over several Display and Video campaigns |
| Campaign or ad group | Fine in general, wrong for this one |
| Content suitability settings | Whole topics, sensitive content and inventory type |

Show the list with the reason for each line, and make changes through [Safe Google Ads Changes](../google-ads-write/).

## Best Practices

- Most placements get a handful of impressions. Work on the costly ones and on patterns.
- Excluding apps one at a time never ends. Use app category exclusions when apps as a whole don't work.
- Check `view_through_conversions` before excluding a video placement, and say which measure you used.
- Review after one week in a new campaign, then monthly.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Demand Gen Campaigns](../demand-gen/) - Channel choice
- [Performance Max Optimization](../pmax-optimization/) - Other PMax controls
- [Safe Google Ads Changes](../google-ads-write/) - Add exclusions safely

## Keywords

placements, youtube placements, display network, placement exclusions, brand safety, mobile app exclusions, pmax placements, content suitability

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
