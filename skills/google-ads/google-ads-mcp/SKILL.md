---
name: google-ads-mcp
description: >-
  Use when the user wants to connect Claude, Cursor or another AI agent to a live Google Ads
  account, set up a Google Ads MCP server, or fix credential, permission or API version errors.
  Covers developer tokens, OAuth, manager accounts and which API versions still work.
---

# Google Ads MCP Connection

Part of [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) by [googleadsagent.ai™](https://googleadsagent.ai)

## Description

This skill connects an agent to live Google Ads data through an MCP server. It covers the credentials Google needs, the config for common apps, and what the usual errors mean. The example uses [google-ads-mcp](https://github.com/itallstartedwithaidea/google-ads-mcp), which previews every change before making it.

## Use When

- User asks to "connect Claude to Google Ads" or "set up the Google Ads MCP"
- User asks for a developer token, refresh token or login customer ID
- A Google Ads tool returns an authentication, permission or version error
- User wants to choose between Google Ads MCP servers

## Implementation

### What you need

| Value | Where it comes from |
|---|---|
| Developer token | Google Ads manager account, under Admin, API Center |
| OAuth client ID and secret | Google Cloud console, with the Google Ads API turned on |
| Refresh token | Made once by signing in with a Google account that can see the Ads account |
| Login customer ID | The manager account number, digits only, when access goes through a manager account |

### Install

```bash
pip install git+https://github.com/itallstartedwithaidea/google-ads-mcp.git
```

Keep the credentials in `google-ads.yaml` outside the project folder, and point to it:

```json
{
  "mcpServers": {
    "google-ads": {
      "command": "python",
      "args": ["-m", "ads_mcp.server"],
      "env": {
        "GOOGLE_ADS_CREDENTIALS": "/absolute/path/to/google-ads.yaml",
        "GOOGLE_ADS_LOGIN_CUSTOMER_ID": "1234567890"
      }
    }
  }
}
```

In Claude Code this goes in `.mcp.json` in the project. In Claude Desktop it goes in `claude_desktop_config.json`.

### Test it without changing anything

1. Call `list_accessible_customers`. A list of accounts means sign-in works.
2. Run this with `execute_gaql`. A row back means the developer token works on that account.

```sql
SELECT customer.id, customer.descriptive_name, customer.currency_code,
  customer.time_zone, customer.manager, customer.test_account
FROM customer
```

### Common errors

| Error | Meaning | Fix |
|---|---|---|
| `DEVELOPER_TOKEN_NOT_APPROVED` | The token only works on test accounts | Apply for a higher access level in API Center |
| `USER_PERMISSION_DENIED` | The Google account can't reach that customer, or the manager ID is missing | Set the login customer ID to the manager account |
| `invalid_grant` | The refresh token expired or was revoked | Sign in again. Tokens from an OAuth app still in "Testing" expire after 7 days |
| `UNSUPPORTED_VERSION` | The server calls a retired API version | Update the server, or pick one that's maintained |
| `REQUESTED_METRICS_FOR_MANAGER` | Metrics were requested from a manager account | Query the client account instead |
| `RESOURCE_EXHAUSTED` | Too many requests | Wait, then ask for fewer rows |

### API versions

Google retires each version about a year after release. As of December 2026:

| Version | Ends |
|---|---|
| v23 | February 2027 |
| v24 | May 2027 |
| v25 | August 2027 |
| v26 | November 2027 |

Check the [sunset page](https://developers.google.com/google-ads/api/docs/sunset-dates) before choosing. Many public Google Ads tools are still written for v19 or older and no longer work.

## Best Practices

- Before installing a server, read what its write tools do. Prefer one that previews changes.
- Never commit `google-ads.yaml` or `.env`. If a token has been pasted into a chat or a repository, replace it.
- Give the agent read access only until the user asks for changes.

## Platform Compatibility

| Platform | Supported |
|----------|-----------|
| Claude Code | ✅ |
| Cursor | ✅ |
| Codex | ✅ |
| Gemini | ✅ |

## Related Skills

- [Google Ads Analysis](../google-ads-analysis/) - Use the connection to answer questions
- [Safe Google Ads Changes](../google-ads-write/) - Rules for tools that write
- [MCP Server Creation](../../ai-agent-engineering/mcp-server-creation/) - Build your own server

## Keywords

google ads mcp, model context protocol, developer token, google-ads.yaml, login customer id, api version, unsupported_version, claude google ads

---

© 2026 [googleadsagent.ai™](https://googleadsagent.ai) | [Agent Skills™](https://github.com/itallstartedwithaidea/agent-skills) | MIT License
