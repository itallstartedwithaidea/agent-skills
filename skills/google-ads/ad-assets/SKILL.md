---
name: ad-assets
description: >-
  Use when the user wants to add, write, review or fix Google Ads assets (formerly extensions):
  sitelinks, callouts, structured snippets, images, calls, prices, promotions, lead forms,
  locations, business name and logo. For headlines and descriptions use ad-copy-generation.
---

# Ad Assets

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill plans and checks the assets that appear with Google ads, such as sitelinks, callouts and calls. It finds missing types, writes copy that fits the limits, and uses only facts the business can back up.

## Use When

- User asks about extensions, sitelinks, callouts or snippets
- User wants ads to take up more space on the page
- An asset is disapproved or not showing
- A new campaign needs its assets

## Implementation

### What to add

| Asset | Limit per item | Plan for |
|---|---|---|
| Sitelink | 25 characters, two description lines of 35 | 4 or more, each to a different page |
| Callout | 25 characters | 4 or more short facts |
| Structured snippet | 25 characters per value, with one of Google's headers | 4 or more values |
| Image | Square, and wide 1.91:1 | Several of each |
| Call | One number, with hours | Only when someone answers |
| Price | 25 character header | 3 or more items, matching the site |
| Promotion | Occasion and dates | Only a real, current offer |
| Location | From Google Business Profile | Every business with a public address |
| Business name and logo | Verified advertiser | One of each |

### See what's there

```sql
SELECT
  campaign.name, campaign_asset.field_type, campaign_asset.status,
  campaign_asset.primary_status, asset.type, asset.name,
  asset.sitelink_asset.link_text, asset.callout_asset.callout_text,
  asset.policy_summary.approval_status,
  metrics.impressions, metrics.clicks
FROM campaign_asset
WHERE campaign_asset.status = 'ENABLED'
  AND segments.date DURING LAST_30_DAYS
```

Run the same on `customer_asset` and `ad_group_asset`. Check all three levels before telling the user something is missing.

Clicks in this report are clicks on the whole ad while the asset was showing. Use `segments.interaction_on_this_extension` to separate clicks on the asset itself.

### Check the copy

```python
LIMITS = {"sitelink": 25, "sitelink_description": 35, "callout": 25, "snippet_value": 25}

def check(items):
    """items: (kind, text). Returns the problems found."""
    out, seen = [], set()
    for kind, text in items:
        if len(text) > LIMITS[kind]:
            out.append(f"{text!r} is {len(text)} characters, limit {LIMITS[kind]}")
        if (kind, text.lower()) in seen:
            out.append(f"{text!r} is repeated")
        if "!" in text:
            out.append(f"{text!r} has an exclamation mark, which can be disapproved")
        seen.add((kind, text.lower()))
    return out

print(check([("callout", "Same-day service"), ("sitelink", "See our full list of services")]))
# ["'See our full list of services' is 29 characters, limit 25"]
```

### Where facts come from

Take prices, offers, years in business, ratings and guarantees from the client's website or the client. If a good callout needs a fact you don't have, ask. Don't write "Free estimates" because other companies do.

## Best Practices

- Start with the account level for things that are always true, and go lower only for a better match.
- Give each sitelink its own page. Four links to the home page add nothing.
- Schedule call assets for the hours the phone is answered.
- Set an end date on every promotion.
- Google decides when assets show. Low ad rank is a common reason they don't.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Ad Copy Generation](../ad-copy-generation/) - Headlines and descriptions
- [Landing Page Audit](../landing-page-audit/) - Check the pages sitelinks point to
- [Safe Google Ads Changes](../google-ads-write/) - Publish safely

## Keywords

ad extensions, sitelinks, callouts, structured snippets, image assets, call assets, price assets, promotion assets, lead form, business name

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
