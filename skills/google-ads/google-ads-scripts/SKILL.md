---
name: google-ads-scripts
description: >-
  Use when the user wants to write, fix, modernise or schedule a Google Ads script (JavaScript
  inside Google Ads), automate alerts or reports to Google Sheets, or run a script across a
  manager account. For outside apps and servers use the Google Ads API instead.
---

# Google Ads Scripts

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill writes and repairs Google Ads Scripts, the JavaScript that runs inside a Google Ads account. Scripts read data with GAQL, can make changes, and can email people or write to Google Sheets. Every script here starts in report-only mode.

## Use When

- User asks for a script to alert, report, pause or label something
- An old script fails or uses AWQL or `AdWordsApp`
- User wants one script to run over many accounts
- User asks whether to use a script, an automated rule or the API

## Implementation

### Look for one first

[google-ads-scripts](https://github.com/itallstartedwithaidea/google-ads-scripts) has ready-made scripts for budgets, Quality Score, search terms, Performance Max, alerts and manager accounts, plus a folder of community scripts with their authors credited.

### Starting point

```javascript
const CONFIG = {
  REPORT_ONLY: true,          // set to false to let the script make changes
  MIN_COST: 50,               // account currency
  EMAIL: "",                  // leave empty to only write to the log
  LABEL: "No conversions 30d"
};

function main() {
  const currency = AdsApp.currentAccount().getCurrencyCode();
  const rows = AdsApp.search(`
    SELECT campaign.name, ad_group.id, ad_group_criterion.criterion_id,
      ad_group_criterion.keyword.text, metrics.cost_micros, metrics.clicks
    FROM keyword_view
    WHERE segments.date DURING LAST_30_DAYS
      AND campaign.status = 'ENABLED'
      AND ad_group.status = 'ENABLED'
      AND ad_group_criterion.status = 'ENABLED'
      AND metrics.conversions = 0
      AND metrics.cost_micros > ${Math.round(CONFIG.MIN_COST * 1e6)}
    ORDER BY metrics.cost_micros DESC`);

  const found = [];
  while (rows.hasNext()) {
    const row = rows.next();
    found.push({
      ids: [Number(row.adGroup.id), Number(row.adGroupCriterion.criterionId)],
      line: `${row.campaign.name} | ${row.adGroupCriterion.keyword.text} | ` +
            `${(Number(row.metrics.costMicros) / 1e6).toFixed(2)} ${currency} | ${row.metrics.clicks} clicks`
    });
  }
  console.log(`${found.length} keywords\n${found.map(f => f.line).join("\n")}`);
  if (!found.length) return;

  if (CONFIG.EMAIL) {
    MailApp.sendEmail(CONFIG.EMAIL, "Keywords with cost and no conversions",
      found.map(f => f.line).join("\n"));
  }
  if (CONFIG.REPORT_ONLY) return;

  if (!AdsApp.labels().withCondition(`label.name = "${CONFIG.LABEL}"`).get().hasNext()) {
    AdsApp.createLabel(CONFIG.LABEL);
  }
  const keywords = AdsApp.keywords().withIds(found.map(f => f.ids)).get();
  while (keywords.hasNext()) keywords.next().applyLabel(CONFIG.LABEL);
}
```

### Facts that trip people up

| Topic | Detail |
|---|---|
| Field names | GAQL uses `cost_micros`. The row object uses `costMicros` |
| Numbers | Large numbers come back as text. Wrap them in `Number()` |
| Run time | 30 minutes per run. Up to 60 for a manager script using `executeInParallel` with a callback |
| Manager accounts | `AdsManagerApp.accounts().withLimit(50).executeInParallel("processAccount", "done")` |
| Time zone | Use `AdsApp.currentAccount().getTimeZone()` with `Utilities.formatDate` |
| Preview | Doesn't change the account, but emails are sent and Sheets are written |
| Old code | Replace `AdWordsApp` with `AdsApp`. Prefer `AdsApp.search` with GAQL to AWQL reports |
| Changes the objects don't cover | `AdsApp.mutate()` takes the same operation shape as the API |

### Script, rule or API

| Need | Use |
|---|---|
| "If cost is over X, email me" | Automated rule |
| Logic, several reports, Sheets output | Script |
| Your own app, large accounts, or a CRM connection | API |

### Hand it over

1. Say what it reads, what it changes and who it emails.
2. Put every setting at the top and leave report-only mode on.
3. Ask the user to press Preview and read the log.
4. Turn changes on only after they agree with the list.
5. Schedule it, and say how to stop it.

## Best Practices

- Never ship a script with somebody's real email, Sheet ID or customer ID in it.
- Filter in the query, not in the loop. It's faster and avoids the time limit.
- Catch errors for each account in manager scripts, so one bad account doesn't stop the rest.
- Say clearly whether a script has been run in a real account or only read.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Safe Google Ads Changes](../google-ads-write/) - Rules for scripts that change things
- [Google Ads Analysis](../google-ads-analysis/) - GAQL queries
- [Google Ads MCP Connection](../google-ads-mcp/) - Outside access instead

## Keywords

google ads scripts, adsapp, adsmanagerapp, mcc script, gaql script, awql migration, google sheets report, automation, budget alert

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
