---
name: google-ads-write
description: >-
  Use before making any change to a live Google Ads account: pausing or enabling campaigns,
  changing budgets, bids or targets, adding keywords or negatives, creating ads or campaigns, or
  applying recommendations. Sets the confirm, execute, check and undo steps. Always load this
  before calling a tool that writes to Google Ads.
---

# Safe Google Ads Changes

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill controls how an agent changes a live Google Ads account. Every change is shown to the user first, made only after a clear yes, checked afterwards, and recorded with the way to undo it. Anything new is created paused.

## Use When

- User asks to pause, enable, remove or rename anything in Google Ads
- User asks to change a budget, bid, target CPA or target ROAS
- User asks to add keywords, negative keywords, ads, assets or audiences
- User asks to create a campaign or apply a Google recommendation
- Another skill has ended in a recommendation and the user says "do it"

## Implementation

### 1. Read the current state

Fetch what you're about to change. Don't rely on an earlier report. Check whether a budget is shared, because changing it moves every campaign that uses it:

```sql
SELECT
  campaign.id, campaign.name, campaign.status,
  campaign_budget.resource_name, campaign_budget.amount_micros,
  campaign_budget.explicitly_shared, campaign_budget.reference_count
FROM campaign
WHERE campaign.id = 1234567890
```

### 2. Show the change and wait

```text
Proposed change
Account:   Example Co (123-456-7890)
Target:    Campaign "Search - Brand" (1234567890)
Before:    $50.00 a day
After:     $60.00 a day
Effect:    up to about $304 more a month ($10 x 30.4)
Undo:      set the budget back to $50.00

Reply "confirm" to make this change.
```

- Only a clear yes to this exact change counts. A yes to an earlier change doesn't carry over.
- If the user changes any part, show the new version and wait again.
- For a batch, list every item. Don't write "and 40 others".

### 3. Validate, then make the change

Where the API call allows it, send it with `validate_only` first. That catches policy and format errors without changing anything. With [google-ads-mcp](https://github.com/itallstartedwithaidea/google-ads-mcp), leave `confirm` out to get a preview, then pass `confirm=True` after the user agrees.

### 4. Check and record

Read the item again and compare it with what you proposed. Report a partial failure as a failure, and name the items that didn't go through. Keep this record:

```json
{
  "time": "2026-01-15T14:02:00Z",
  "customer_id": "1234567890",
  "resource": "customers/1234567890/campaignBudgets/987",
  "field": "amount_micros",
  "before": 50000000,
  "after": 60000000,
  "approved_by": "user",
  "undo": "set amount_micros to 50000000"
}
```

### How careful to be

| Change | Risk | Extra step |
|---|---|---|
| Enable a campaign, create spend, raise a budget | High | State the most it could cost per month |
| Change bid strategy or target | High | Say it may restart learning. Offer an experiment |
| Change which conversions are primary | High | Say Smart Bidding will start optimising for something else |
| Remove anything | High | Offer to pause instead. Removed items can't be re-enabled |
| Add negative keywords | Medium | Check for conflicts with active keywords first |
| Pause a keyword or ad | Low | Check the ad group still has something running |

## Best Practices

- Create campaigns, ad groups and ads paused, and tell the user they're paused.
- Change one main thing at a time, so the effect can be measured.
- Check for the micros mistake. $50 is `50000000`. `50` is a fraction of a cent.
- On the same day, a campaign can spend up to twice its average daily budget. Tell the user if that matters.
- Never put developer tokens, refresh tokens or client secrets in a message, log or commit.

## Limitations

This skill is a set of instructions. It can't stop a tool that ignores them. Where you can, also give the agent read-only access until it needs to write.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Google Ads Analysis](../google-ads-analysis/) - Read the current state first
- [Campaign Experiments](../campaign-experiments/) - Test a risky change on part of the traffic
- [Google Ads MCP Connection](../google-ads-mcp/) - Tools that preview before they write

## Keywords

google ads changes, mutate, pause campaign, change budget, change bid, confirm before change, undo, validate only

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
