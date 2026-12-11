---
name: demand-gen
description: >-
  Use when the user wants to plan, build, review or fix a Google Ads Demand Gen campaign, choose
  YouTube, Shorts, Discover, Gmail or Display channels, set up lookalike segments, or compare
  Demand Gen with Performance Max or paid social.
---

# Demand Gen Campaigns

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill plans and reviews Demand Gen campaigns, which run image, carousel and video ads on YouTube, Shorts, Discover, Gmail and the Google Display Network. It covers audiences, channel choice, creative, bidding and fair measurement.

## Use When

- User asks to set up or improve a Demand Gen campaign
- User wants to bring Meta or TikTok creative to Google
- User asks about lookalike segments on Google
- User wants only Shorts, or wants to leave out Display
- User asks whether Demand Gen is working

## Implementation

### When it fits

| Goal | Campaign |
|---|---|
| Catch people already searching | Search |
| Reach new people with images and video, and choose the audience | Demand Gen |
| Let Google spread one budget over every channel | Performance Max |

Confirm three things first: conversion tracking works, there is real creative to use, and the user accepts that it creates demand more than it captures it.

### Set it up

1. **Ad groups by audience.** One audience idea in each, so results can be compared. Audiences and channels are set on the ad group.
2. **Audiences to test first:** customer list and site visitors, a lookalike built from them, and a custom segment made from your best search terms.
3. **Lookalikes.** Built from up to 10 of your lists. Sizes are narrow (2.5% of people in the location), balanced (5%) and broad (10%). Google suggests making them two to three days before launch. They're moving to a suggestion instead of a hard limit, so [check the current setting](https://support.google.com/google-ads/answer/16902001).
4. **Optimized targeting.** When it's on, Google can go outside your audience. Decide on purpose, and turn it off for a clean audience test.
5. **Channels.** Google recommends all of them. Limit them only for a reason, such as creative made just for Shorts.
6. **Creative.** Supply wide, square and vertical images, and video in wide, square and vertical. Put the product and the point in the first few seconds.
7. **Exclusions.** Leave out existing customers when the goal is new ones.

### Review it

```sql
SELECT
  campaign.name, ad_group.name, ad_group.optimized_targeting_enabled,
  segments.ad_network_type,
  metrics.cost_micros, metrics.impressions, metrics.clicks,
  metrics.conversions, metrics.view_through_conversions
FROM ad_group
WHERE campaign.advertising_channel_type = 'DEMAND_GEN'
  AND segments.date DURING LAST_30_DAYS
ORDER BY metrics.cost_micros DESC
```

```sql
SELECT
  campaign.name, ad_group.name, ad_group_ad.ad.name, ad_group_ad.ad.type,
  ad_group_ad.ad_strength, ad_group_ad.policy_summary.approval_status,
  metrics.cost_micros, metrics.clicks, metrics.conversions
FROM ad_group_ad
WHERE campaign.advertising_channel_type = 'DEMAND_GEN'
  AND segments.date DURING LAST_30_DAYS
  AND ad_group_ad.status = 'ENABLED'
```

| Finding | Action |
|---|---|
| One channel takes most of the spend without conversions | Check the creative fits that channel, then test leaving it out |
| Good click rate, few conversions | The page doesn't match the ad, or the audience is too wide |
| Barely spending | Target too tight, audience too small, or ads disapproved |
| Nearly all conversions come from site visitors | It's remarketing. Judge new-customer ad groups on their own |

### Measure it fairly

View-through conversions are people who saw an ad and converted later without clicking. Report them separately. To find out what the campaign added, run a conversion lift study if the account has access, or hold back some regions and compare.

## Best Practices

- Don't compare its CPA directly with brand Search. They do different jobs.
- Give it time and enough budget for conversions to build up before changing targets.
- Replace creative when the click rate slides while reach keeps growing.
- Use only images, reviews and claims the client can back up.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Audience Targeting](../audience-targeting/) - Build the lists
- [Placement Review](../placement-review/) - See where video and display ads ran
- [Performance Max Optimization](../pmax-optimization/) - The automated alternative
- [Campaign Experiments](../campaign-experiments/) - Test audiences and creative

## Keywords

demand gen, discovery ads, youtube shorts ads, gmail ads, lookalike segments, channel controls, view-through conversions, paid social

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
