---
name: search-terms-negatives
description: >-
  Use when the user wants to review search terms, cut wasted spend on irrelevant searches, add or
  organise negative keywords, find negatives that block good keywords, or see what Performance Max
  and AI Max matched to. For new keyword ideas use keyword-research.
---

# Search Terms and Negative Keywords

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill turns the search terms report into decisions: keep, add as a keyword, or exclude. It covers negative match types, where each negative belongs, and a conflict check that stops a negative blocking something that sells. It covers Search, AI Max and Performance Max.

## Use When

- User asks to "check my search terms" or "find wasted spend"
- User wants a negative keyword list
- User asks why an ad shows for irrelevant searches
- User asks why a good keyword stopped showing (a negative may be blocking it)
- User asks what Performance Max is matching to

## Implementation

### 1. Pull the terms

```sql
SELECT
  search_term_view.search_term, search_term_view.status,
  segments.search_term_match_type, segments.keyword.info.text,
  campaign.name, ad_group.name,
  metrics.cost_micros, metrics.clicks, metrics.impressions,
  metrics.conversions, metrics.conversions_value
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
  AND metrics.clicks > 0
ORDER BY metrics.cost_micros DESC
LIMIT 1000
```

For Performance Max, use the campaign-level view:

```sql
SELECT
  campaign_search_term_view.search_term, campaign.name,
  metrics.cost_micros, metrics.clicks, metrics.conversions
FROM campaign_search_term_view
WHERE segments.date DURING LAST_30_DAYS
  AND campaign.advertising_channel_type = 'PERFORMANCE_MAX'
ORDER BY metrics.clicks DESC
LIMIT 1000
```

Google hides searches made by too few people. Compare the report's cost with the campaign's cost and tell the user how much isn't shown.

### 2. Sort by meaning first, numbers second

| Term | Decision |
|---|---|
| Wrong product, wrong intent, or a place you don't serve | Exclude now, even with few clicks |
| Right intent, has converted, not yet a keyword | Add as a keyword |
| Right intent, no conversions, cost under about twice the target CPA | Leave it. There isn't enough data |
| Right intent, no conversions, cost well past that | Check the ad and landing page first, then consider excluding |
| Competitor or brand name | Ask the user. It's a business decision |

Look at repeated words too. One word such as "free", "jobs" or "used" can sit behind hundreds of small terms:

```python
from collections import defaultdict

def word_costs(rows):
    """rows: (search_term, cost, conversions). Returns costly words that never converted."""
    out = defaultdict(lambda: [0.0, 0.0, 0])
    for term, cost, conv in rows:
        for w in set(term.lower().split()):
            out[w][0] += cost; out[w][1] += conv; out[w][2] += 1
    return sorted(((w, round(c, 2), n) for w, (c, v, n) in out.items() if v == 0 and n > 1),
                  key=lambda x: -x[1])

print(word_costs([("plumber jobs", 4, 0), ("plumbing jobs phoenix", 6, 0), ("plumber near me", 30, 2)]))
# [('jobs', 10.0, 2)]
```

### 3. Pick the match type

Negatives don't behave like normal keywords. They don't match synonyms, plurals or other close variants, though Google does cover misspellings.

| Type | Blocks |
|---|---|
| Broad `running shoes` | Searches with both words, in any order |
| Phrase `"running shoes"` | Searches with those words together in that order |
| Exact `[running shoes]` | Only that search |

Use phrase for most exclusions. Add singular and plural forms separately. Keep single-word broad negatives for words that are never right for the business.

### 4. Pick the level

| Level | Use for |
|---|---|
| Account | Words that are never right anywhere. Up to 1,000, and they also apply to Performance Max |
| Shared list | A theme used by several campaigns |
| Campaign | Keeping brand and non-brand apart, or one campaign's exclusions |
| Ad group | Sending a search to the right ad group |

Account-level negatives sit in a shared set, so this is how to read them:

```sql
SELECT
  shared_set.name, shared_set.type,
  shared_criterion.keyword.text, shared_criterion.keyword.match_type
FROM shared_criterion
WHERE shared_set.type = 'ACCOUNT_LEVEL_NEGATIVE_KEYWORDS'
```

### 5. Check for conflicts

Before adding a negative, test it against every active keyword and every term that has converted:

```python
def blocks(negative, match_type, text):
    n, t = negative.lower().split(), text.lower().split()
    if match_type == "EXACT":
        return n == t
    if match_type == "PHRASE":
        return any(t[i:i + len(n)] == n for i in range(len(t) - len(n) + 1))
    return set(n) <= set(t)

assert blocks("running shoes", "BROAD", "shoes for running")
assert not blocks("running shoes", "PHRASE", "shoes for running")
assert not blocks("shoe", "BROAD", "running shoes")
```

Show the user any conflict and let them choose. Make changes through [Safe Google Ads Changes](../google-ads-write/).

## Best Practices

- Review weekly in a new campaign and every two to four weeks in a settled one.
- Read the terms yourself before excluding them. A rule based on cost alone removes good searches that were unlucky.
- Don't exclude a search just to push it to exact match unless you can show the exact version does better.
- Keep a note of why each negative was added.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Keyword Research](../keyword-research/) - Find new keywords
- [Performance Max Optimization](../pmax-optimization/) - Controls for PMax
- [Safe Google Ads Changes](../google-ads-write/) - Add negatives safely
- [Account Structure](../account-structure/) - Brand and non-brand separation

## Keywords

search terms, negative keywords, wasted spend, negative keyword conflicts, match types, ai max search terms, pmax search terms, n-gram

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
