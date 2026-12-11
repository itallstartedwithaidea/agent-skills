---
name: pmax-optimization
description: >-
  Use when the user wants to build, review or fix a Performance Max campaign: asset groups,
  audience signals, search themes, brand exclusions, negative keywords, final URL expansion,
  channel results, or Performance Max taking brand searches from Search campaigns.
---

# Performance Max Optimization

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

The Performance Max Optimization skill provides expert-level management of Google's most automated campaign type. Performance Max (PMax) campaigns serve across all Google inventory — Search, Display, YouTube, Discover, Gmail, and Maps — using AI-driven targeting. While Google automates much of the delivery, the advertiser's strategic inputs dramatically influence performance: asset quality, audience signals, URL strategies, search themes, and campaign structure determine whether PMax delivers efficient growth or wasteful spend.

This skill addresses the core challenge of PMax: optimizing a black-box system. It establishes structural best practices (asset group architecture mapped to product lines or audience segments), configures audience signals that accelerate machine learning without constraining reach, manages URL expansion settings to balance automation with brand safety, and leverages the search themes feature to influence where PMax appears on Search.

Critical to PMax success is asset performance management. The skill compares the results of each asset, identifies underperforming creative elements, and generates replacement assets. It also manages the often-overlooked negative controls: brand exclusions to prevent cannibalization of branded search campaigns, campaign negative keywords and lists, and placement exclusions to maintain brand safety on Display and YouTube inventory.

## Use When

- User asks about "Performance Max" or "PMax" campaigns
- User wants to "optimize PMax" or "improve PMax performance"
- User mentions "asset groups" or "asset performance"
- User asks about "audience signals" for PMax
- User mentions "URL expansion" or "final URL" settings
- User wants to "add search themes" to PMax
- User asks about "PMax cannibalization" of Search campaigns
- User mentions "PMax negative keywords" or "brand exclusions"
- User wants to "structure PMax campaigns" or "create asset groups"

## Architecture

```mermaid
flowchart TD
    A[PMax Campaign Analysis] --> B[Structural Assessment]
    A --> C[Asset Performance Review]
    A --> D[Signal Quality Evaluation]

    B --> B1[Asset Group Architecture]
    B --> B2[Campaign Segmentation]
    B --> B3[URL Expansion Settings]
    B --> B4[Bidding Configuration]

    C --> C1[Headlines]
    C --> C2[Descriptions]
    C --> C3[Images]
    C --> C4[Videos]
    C --> C5[Ad Strength Rating]

    D --> D1[Custom Segments]
    D --> D2[Your Data Lists]
    D --> D3[Google Audiences]
    D --> D4[Demographics]

    B1 --> E[Optimization Engine]
    B2 --> E
    B3 --> E
    B4 --> E
    C1 --> E
    C2 --> E
    C3 --> E
    C4 --> E
    D1 --> E
    D2 --> E
    D3 --> E
    D4 --> E

    E --> F[Structural Recommendations]
    E --> G[Asset Replacement Queue]
    E --> H[Signal Refinements]
    E --> I[Negative Controls]

    I --> I1[Brand Exclusions]
    I --> I2[Negative Keywords]
    I --> I3[Placement Exclusions]
    I --> I4[Search Theme Adjustments]
```

## Implementation

### 1. Campaign settings

```sql
SELECT
  campaign.id, campaign.name, campaign.primary_status, campaign.primary_status_reasons,
  campaign.bidding_strategy_type, campaign.bidding_strategy_system_status,
  campaign.brand_guidelines_enabled, campaign.asset_automation_settings,
  campaign_budget.amount_micros,
  metrics.cost_micros, metrics.conversions, metrics.conversions_value
FROM campaign
WHERE campaign.advertising_channel_type = 'PERFORMANCE_MAX'
  AND campaign.status = 'ENABLED'
  AND segments.date DURING LAST_30_DAYS
```

Final URL expansion is inside `asset_automation_settings` as `FINAL_URL_EXPANSION_TEXT_ASSET_AUTOMATION`. The old `campaign.url_expansion_opt_out` field is gone.

### 2. Results by channel

```sql
SELECT
  campaign.name, segments.ad_network_type,
  metrics.cost_micros, metrics.clicks, metrics.conversions, metrics.conversions_value
FROM campaign
WHERE campaign.advertising_channel_type = 'PERFORMANCE_MAX'
  AND segments.date DURING LAST_30_DAYS
```

### 3. Asset groups and assets

```sql
SELECT
  campaign.name, asset_group.name, asset_group.ad_strength,
  asset_group.primary_status, asset_group.final_urls,
  metrics.cost_micros, metrics.conversions, metrics.conversions_value
FROM asset_group
WHERE asset_group.status = 'ENABLED'
  AND segments.date DURING LAST_30_DAYS
```

```sql
SELECT
  asset_group.name, asset_group_asset.field_type, asset_group_asset.primary_status,
  asset.name, asset.text_asset.text,
  metrics.impressions, metrics.clicks, metrics.cost_micros, metrics.conversions
FROM asset_group_asset
WHERE asset_group_asset.status = 'ENABLED'
  AND segments.date DURING LAST_30_DAYS
```

The Best, Good and Low ratings (`asset_group_asset.performance_label`) have been removed from the API. Judge assets on their own numbers. Several assets show together, so their conversions overlap and don't add up to the campaign total.

Find gaps in an asset group:

```python
MINIMUM = {"HEADLINE": 3, "LONG_HEADLINE": 1, "DESCRIPTION": 2,
           "MARKETING_IMAGE": 1, "SQUARE_MARKETING_IMAGE": 1}
AIM_FOR = {"HEADLINE": 11, "LONG_HEADLINE": 2, "DESCRIPTION": 4, "MARKETING_IMAGE": 4,
           "SQUARE_MARKETING_IMAGE": 4, "PORTRAIT_MARKETING_IMAGE": 2, "YOUTUBE_VIDEO": 1}

def gaps(counts):
    """counts: {field_type: number of enabled assets}"""
    return {k: {"have": counts.get(k, 0), "aim_for": n,
                "below_minimum": counts.get(k, 0) < MINIMUM.get(k, 0)}
            for k, n in AIM_FOR.items() if counts.get(k, 0) < n}

print(gaps({"HEADLINE": 5, "LONG_HEADLINE": 2, "DESCRIPTION": 4, "MARKETING_IMAGE": 4,
            "SQUARE_MARKETING_IMAGE": 4, "PORTRAIT_MARKETING_IMAGE": 2}))
```

If there's no video, Google may make one from the other assets. Supply one, or turn that setting off.

### 4. Search terms and brand overlap

```sql
SELECT
  campaign_search_term_view.search_term, campaign.name,
  metrics.cost_micros, metrics.clicks, metrics.conversions
FROM campaign_search_term_view
WHERE campaign.advertising_channel_type = 'PERFORMANCE_MAX'
  AND segments.date DURING LAST_30_DAYS
ORDER BY metrics.clicks DESC
LIMIT 1000
```

Add up the terms that contain the brand name. If much of the result is brand, judge the campaign again without it.

### 5. Controls

| Control | Use for |
|---|---|
| Campaign negative keywords and negative keyword lists | Irrelevant searches. No Google rep needed |
| Brand exclusions | Keeping brand searches in the brand Search campaign. Also covers misspellings |
| Search themes, up to 50 in each asset group | Searches you want that your pages don't make obvious |
| URL exclusions, or final URL expansion off | Keeping ads off blog, jobs and support pages |
| Account placement exclusions | Sites, apps and channels. See [Placement Review](../placement-review/) |
| Customer acquisition goal | Bidding more for new customers |

Show changes to the user first, through [Safe Google Ads Changes](../google-ads-write/).

## Integration with Buddy™ Agent

Performance Max Optimization is a high-priority skill within Buddy™ Agent because PMax campaigns increasingly dominate Google Ads account spend. Buddy™ checks PMax asset results and flags weak assets, generating replacement suggestions using the Ad Copy Generation skill.

Buddy™ addresses the PMax transparency challenge by correlating search term insights with conversion data, building a clearer picture of where PMax is finding conversions. It detects Search campaign cannibalization by monitoring branded query attribution and recommends brand exclusions when PMax is consuming branded traffic at higher CPCs than dedicated Search campaigns.

The platform manages audience signal lifecycle, refreshing Customer Match lists on schedule and recommending signal updates as conversion patterns shift. For e-commerce accounts, Buddy™ coordinates PMax with the Shopping Ads skill to optimize product feed data that directly impacts PMax Shopping placements.

## Best Practices

1. Create separate asset groups for distinct product categories or audience segments
2. Provide at least 15 headlines, 4 descriptions, 15 images, and 1+ custom videos per asset group
3. Upload custom videos to prevent Google from auto-generating low-quality video assets
4. Add search themes to guide PMax's Search inventory placement toward high-intent queries
5. Enable brand exclusions if running separate branded Search campaigns to prevent cannibalization
6. Review assets monthly and replace ones with plenty of impressions and weak results
7. Start with strong audience signals (Customer Match, remarketing lists) to accelerate learning
8. Disable URL expansion if you need strict control over which landing pages receive traffic
9. Allow 4-6 weeks for PMax to exit the learning phase before making structural changes
10. Monitor search term insights weekly and add campaign negative keywords for irrelevant queries

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Audience Targeting](../audience-targeting/) - Audience signals are critical inputs that accelerate PMax machine learning
- [Search Terms and Negative Keywords](../search-terms-negatives/) - Review what PMax matched to
- [Shopping Ads](../shopping-ads/) - Product feed quality directly impacts PMax Shopping placements
- [Ad Copy Generation](../ad-copy-generation/) - Asset generation and replacement for PMax headlines, descriptions, and creative
- [Continuous Learning](../../ai-agent-engineering/continuous-learning/) - Auto-discovers optimization patterns from PMax campaign performance data

## Keywords

performance max, pmax optimization, asset groups, audience signals, search themes, pmax assets, url expansion, pmax negative keywords, brand exclusions, asset performance, pmax campaign structure, pmax best practices, google pmax, performance max campaigns, pmax cannibalization

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
