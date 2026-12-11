---
name: offline-enhanced-conversions
description: >-
  Use when the user wants to send CRM leads, phone sales or store sales back to Google Ads, set up
  enhanced conversions, score lead quality for bidding, or fix failed uploads, low match rates or
  GCLID problems. Covers the move to the Data Manager API. For the basic website tag use
  conversion-tracking.
---

# Offline and Enhanced Conversions

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill connects real outcomes to Google Ads: which leads became customers, and what they were worth. It covers enhanced conversions, CRM imports, the checks that find failed uploads, and the 2026 change that moved new imports to the Data Manager API.

## Use When

- User gets lots of leads but poor ones, and wants Google to find better ones
- User wants to import sales from HubSpot, Salesforce or a spreadsheet
- User asks about enhanced conversions or enhanced conversions for leads
- Uploads fail, or conversions are lower than the CRM shows
- User's developer token gets an error when sending offline conversions

## Implementation

### What changed in 2026

Since June 15, 2026 the Google Ads API doesn't accept offline conversions, including enhanced conversions for leads, from developer tokens that weren't already sending them. New setups use the [Data Manager API](https://developers.google.com/data-manager/api/devguides/events/google-ads/offline). Existing senders can carry on for now but should plan the move. See [Google's notice](https://developers.google.com/ads/blog/posts/2026/05/changes-to-offline-click-conversion).

### Pick the setup

| Situation | Use |
|---|---|
| Sale happens on the website | Enhanced conversions for web |
| Lead form on the site, sale happens later | Enhanced conversions for leads, plus the click ID when you have it |
| CRM with a Google Ads connection | The connection in Google Ads Data Manager. No code |
| Own database | Data Manager API |

### Capture

1. Turn on auto-tagging so clicks carry a `gclid`. On some iPhone traffic it's `gbraid` or `wbraid`.
2. Save the click ID, email, phone, time and consent choice with the lead.
3. Send a conversion when the lead reaches a stage that matters, with the time it reached that stage and its time zone.

### Prepare customer details

Email and phone are cleaned, then hashed with SHA-256. Cleaning them differently from Google is a common reason for low match rates:

```python
import hashlib, re

def clean_email(email):
    email = email.strip().lower()
    name, _, domain = email.partition("@")
    if domain in ("gmail.com", "googlemail.com"):
        name = name.replace(".", "")
    return f"{name}@{domain}"

def clean_phone(phone, country="1"):
    """Returns +<country><number>. Pass numbers from other countries with their + code."""
    digits = re.sub(r"\D", "", phone)
    if phone.strip().startswith("+"):
        return "+" + digits
    if country == "1" and len(digits) == 11 and digits.startswith("1"):
        return "+" + digits
    return f"+{country}{digits}"

def sha256(value):
    return hashlib.sha256(value.encode("utf-8")).hexdigest()

assert clean_email(" Jane.Doe@Gmail.com ") == "janedoe@gmail.com"
assert clean_phone("(555) 010-0199") == "+15550100199"
```

Never log or commit raw customer details. Send them only where the user has the right to, and pass the consent choice along.

### Give bidding a better signal

| Stage | Count as | Value |
|---|---|---|
| Form sent | Secondary once later stages have enough volume | Small |
| Qualified lead | Primary while sales are few | Customer value x share of qualified leads that buy |
| Sale | Primary when there are enough of them | Actual amount |

Don't make two stages of the same lead primary with full value each. That counts one customer twice.

### Check it's working

```sql
SELECT
  customer.auto_tagging_enabled,
  customer.conversion_tracking_setting.accepted_customer_data_terms,
  customer.conversion_tracking_setting.enablement_setting,
  customer.conversion_tracking_setting.effective_enablement_setting
FROM customer
```

```sql
SELECT
  offline_conversion_upload_conversion_action_summary.conversion_action_name,
  offline_conversion_upload_conversion_action_summary.status,
  offline_conversion_upload_conversion_action_summary.successful_event_count,
  offline_conversion_upload_conversion_action_summary.total_event_count,
  offline_conversion_upload_conversion_action_summary.last_upload_date_time,
  offline_conversion_upload_conversion_action_summary.alerts
FROM offline_conversion_upload_conversion_action_summary
```

On v25 and older, the enhanced conversions field is `customer.conversion_tracking_setting.enhanced_conversions_for_leads_enabled`. It was replaced in v26.

| Problem | Usual cause |
|---|---|
| Click not found | Wrong account, a shortened or altered `gclid`, or the click is too old |
| Conversion before click | Wrong time zone |
| Duplicate | The same order sent twice. Use a stable order ID and skip ones already sent |
| Few matches | Details not cleaned as above, or customer data terms not accepted |
| Accepted but not in reports | Processing takes time, and results are shown on the click date |

## Best Practices

- Upload daily. Bidding learns faster from fresh results.
- Compare the CRM count with the Google Ads count every month.
- Tell Google about refunds and lost deals with conversion adjustments.
- Healthcare, finance and other regulated businesses need a legal check before any customer data is sent.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Conversion Tracking](../conversion-tracking/) - Website tags first
- [Bidding Strategy](../bidding-strategy/) - Use the better signal
- [Performance Diagnosis](../performance-diagnosis/) - When conversions drop

## Keywords

offline conversions, enhanced conversions, enhanced conversions for leads, gclid, gbraid, wbraid, data manager api, crm import, lead quality, hashed email

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
