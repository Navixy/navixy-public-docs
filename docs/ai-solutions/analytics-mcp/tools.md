---
description: >-
  Look up the parameters, limits, and errors of the Analytics MCP tools, to
  find out why a tool call failed or to build your own AI agent.
tags:
  - reference
  - beta
---

# Analytics MCP tools

Analytics MCP gives your AI client tools: operations that read data from Reports and Dashboards. The client chooses the tools itself, so you don't need this page to ask questions. The page is for developers who build an AI agent that uses Analytics MCP. It's also for anyone who wants to know why a tool call failed.

This page describes the `context` tool and the rules that apply to every tool: the parameters, the limits, and the errors. To connect your AI client, see [Connect Analytics MCP](connect-analytics-mcp.md).

## Parameters that every tool has

Every Analytics MCP tool has these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | Yes, except in `context` | The ID of the workspace to read, as `context` lists it. The key's role must cover the workspace. |
| `timeZone` | Yes | The user's time zone in the IANA format, such as `Europe/Madrid`. Reports counts days and periods in this time zone, and Dashboards writes times in it. |

No AI client sends the user's time zone on its own. When the client doesn't know your time zone, the client asks you for it. Reports counts a week from Monday.

## The context tool

The AI client calls `context` first. The tool returns the workspaces that the key can read and what each product offers in one of them.

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | No | The workspace to describe. Without it, the tool lists the workspaces. |
| `timeZone` | Yes | The user's time zone in the IANA format. |

### Call without a workspace ID

The tool returns the organization ID and up to 50 workspaces that the key's role covers:

* When the role covers several workspaces, each workspace has its ID and name. The AI client asks you which workspace to read.
* When the role covers one workspace, the tool returns only its ID. The client works in that workspace and tells you so.

### Call with a workspace ID

The tool returns the organization ID, the workspace ID, and a part for each product:

* `reports`: Today's date and the preset periods, such as yesterday and last week, in your time zone. The part also lists the report types that the key can use and the number of assets that the client can read. When the workspace has at most 200 assets, it lists their names too.
* `dashboards`: The current time in your time zone, and the dashboards that the client can read, with each dashboard's periods. A dashboard period counts back from the current time, such as the last 7 days. A report period is a set of calendar days, so "last week" in Reports is Monday to Sunday.

The tool requests data from both products at once. When one product returns an error, its part contains the error, and the other product's part still contains the data. For example, a role without Dashboards gets the Reports part and an error in the Dashboards part. See [Errors](#errors).

## Product tools

The other tools read one product's data. Each tool calls the product with the key's role, and the product decides what the client can read. The AI client gets the list of tools and their parameters from the server when it connects.

## Limits

Navixy sets these limits on its servers and can change them.

| Limit | Value |
| ----- | ----- |
| Workspaces that `context` lists | Up to 50 |
| Calls that read data | 250 in 24 hours for one key in one workspace, separately in Reports and in Dashboards. Calls of `context` and of the tool that prepares a report link don't count. |
| Key checks | Analytics MCP checks the key with Navixy and keeps the result for up to 5 minutes. It accepts 100 failed key checks per minute from one network address, and 100 key checks per minute for one key. An AI client that uses its own key stays far below these limits. |
| Time for one tool call | Up to 60 seconds: up to 5 seconds to check the key, and up to 55 seconds for the product's response. Reading a dashboard takes the longest. |
| Deleted key | Keeps working for up to 5 minutes after it's deleted. An expired key stops at its expiration time. |

## Errors

A tool that fails returns an error to the AI client, and the client tells you what went wrong. Ask the client what the tool returned when the answer isn't clear.

### Errors from the products

When a product refuses a call, the tool returns the product's HTTP status, code, and message. For a wrong parameter, the error also has details that name the parameter. For example:

```json
{
  "error": {
    "status": 403,
    "code": "product_not_enabled",
    "message": "The Reports product is not enabled."
  }
}
```

| Status | Code | Cause | What to do |
| ------ | ---- | ----- | ---------- |
| 400 | `invalid_tool_call` | A parameter is wrong, such as a period that is too long or an unknown asset. The details name the parameter. | The AI client corrects the call and tries again. |
| 403 | `product_not_enabled` | The key's role doesn't include the product in this workspace, or the workspace doesn't include the product. | Use a key whose role includes the product. |
| 403 | `insufficient_rights` | The role includes the product but not this data: the **Standard reporting** or **Standard dashboards** feature is missing, or the role doesn't allow the report type with **execute**, or the dashboard. | Use a key whose role allows the data. |
| 429 | `tool_rate_limited` | The key made 250 calls that read data in this workspace in the last 24 hours. | Try again later: the limit counts the calls of the last 24 hours. |
| 503 | `tool_unavailable` | The product is busy, or a dashboard didn't load in time. | Try again later or ask for a shorter period. |

When the product doesn't respond at all, the error has a reason instead, such as `no answer: timeout`. Try again later.

### Errors from the key check

Analytics MCP checks the key for the workspace of each call. IAM is the Navixy service that does the check. When the check fails, the tool returns one of these messages:

| Message | Cause | What to do |
| ------- | ----- | ---------- |
| "IAM refused the workspace (...). Call context with no workspace_id to list yours." | The key's role doesn't cover the workspace, or the workspace ID is wrong. The text in parentheses says which. It can also say that the key needs a second sign-in step, which a key can't give. | The AI client calls `context` and picks a workspace from the list. For a second sign-in step, contact Navixy. |
| "Your key's role reaches no workspace (...)." | The role covers no workspace. | Use a key whose role covers a workspace. |
| "IAM could not sign your key in: it is unavailable. Try again." | Navixy couldn't check the key for a moment. | Try again in a few seconds. |
| "IAM could not sign your key in." | IAM returned an unexpected response when it checked the key. | Try again later. Contact Navixy if the error repeats. |
| "Send this call with its workspace_id in a request of its own, not in a batch." | The AI client sent several calls in one request. | The AI client sends each call in a request of its own. |

When IAM rejects the key itself, for example because the key is deleted, Analytics MCP rejects the connection and runs no tool. See [The AI client shows an HTTP status from Analytics MCP](troubleshooting.md#the-ai-client-shows-an-http-status-from-analytics-mcp).

## See also

* [Analytics MCP](README.md): Learn what Analytics MCP is and which data the key gives access to.
* [Connect Analytics MCP](connect-analytics-mcp.md): Create an API key and add the server to your AI client.
* [Troubleshooting Analytics MCP](troubleshooting.md): Fix an AI client that can't connect or gets no data.
