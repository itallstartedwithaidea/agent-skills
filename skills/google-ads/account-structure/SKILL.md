---
name: account-structure
description: >-
  Use when the user is planning a new Google Ads account, deciding how to split or merge campaigns
  and ad groups, separating brand from non-brand, setting location, language and network options,
  or naming campaigns. For finding problems in an existing account use google-ads-audit.
---

# Account Structure

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill designs the campaign and ad group layout of a Google Ads account. It splits only where the split changes a budget, target, location or message, and keeps enough conversions together for Smart Bidding to learn.

## Use When

- User is starting a new account or rebuilding one
- User asks how many campaigns or ad groups they need
- User asks whether to combine small campaigns
- User wants brand and non-brand separated
- User wants a naming system

## Implementation

### When to split a campaign

| Reason | Split? |
|---|---|
| Needs its own budget | Yes |
| Needs a different CPA or ROAS target | Yes |
| Different country, language or currency of offer | Yes |
| Brand and non-brand | Yes. Brand results hide how the rest is doing |
| Different channel (Search, Shopping, Performance Max, Demand Gen) | Yes, it has to be |
| Match types | Rarely. It splits the data for little gain |
| Device | Rarely. Smart Bidding already adjusts for it |
| One keyword per ad group | No. It's a habit from before close variants |

Every split also divides the conversions. If a new campaign would get only a few a month, keep it together, or share a portfolio bid strategy.

### Ad groups

Group keywords that can share the same ad and the same landing page. If one headline wouldn't make sense for every keyword in the group, split it. One strong responsive search ad in each is enough to begin with.

### A starting layout for a local service business

```text
Search | Brand         | US-AZ | tCPA     own name and misspellings
Search | Core services | US-AZ | MaxConv  one ad group per service, each with its own page
Search | Emergency     | US-AZ | MaxConv  only if it needs its own budget or hours
PMax   | All services  | US-AZ | MaxConv  later, when tracking has proved reliable
```

Name parts in a fixed order with one separator, so reports can be filtered: channel, theme, place, bidding.

### Settings to check on every new campaign

| Setting | Why |
|---|---|
| Location: people in the place, not people interested in it | The default includes interested people anywhere. Local businesses usually don't want that |
| Display Network off for Search | It mixes very different traffic into one budget |
| Search partners | Decide on purpose, then check the results |
| Final URL expansion, text customization, AI Max | Google may write text or change the page. Make sure the client agrees |
| Conversion goals | Account default or this campaign's own |

```sql
SELECT
  campaign.name, campaign.advertising_channel_type,
  campaign.geo_target_type_setting.positive_geo_target_type,
  campaign.network_settings.target_content_network,
  campaign.network_settings.target_partner_search_network,
  campaign.ai_max_setting.enable_ai_max,
  campaign.asset_automation_settings,
  campaign_budget.explicitly_shared
FROM campaign
WHERE campaign.status = 'ENABLED'
```

### Find campaigns that are too thin

```python
def thin(campaigns, minimum=15):
    """campaigns: (name, conversions_30d, goal). Suggests groups to combine."""
    groups = {}
    for name, conv, goal in campaigns:
        if conv < minimum:
            groups.setdefault(goal, []).append(name)
    return {g: n for g, n in groups.items() if len(n) > 1}

print(thin([("Roof repair", 6, "lead"), ("Roof replace", 9, "lead"), ("Brand", 60, "lead")]))
# {'lead': ['Roof repair', 'Roof replace']}
```

The minimum of 15 is a starting point. Change it to suit the account.

## Best Practices

- Don't rebuild a working account for tidiness. History and learning have value.
- When restructuring, move one part at a time and pause the old part instead of removing it.
- Build everything paused and have the user review it before launch.
- Put exclusions between campaigns so they don't compete for the same searches.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Keyword Research](../keyword-research/) - Fill the ad groups
- [Search Terms and Negative Keywords](../search-terms-negatives/) - Keep campaigns apart
- [Bidding Strategy](../bidding-strategy/) - Targets for each campaign
- [Google Ads Audit](../google-ads-audit/) - Check an existing account

## Keywords

campaign structure, account structure, ad groups, brand campaign, campaign naming, location targeting, consolidation, skag

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
