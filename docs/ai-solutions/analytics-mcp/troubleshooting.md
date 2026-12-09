---
description: >-
  Fix an AI client that can't connect to Analytics MCP, opens a sign-in page,
  can't read a workspace or a product, or gets reports with no assets or no
  visits.
tags:
  - troubleshooting
  - beta
---

# Troubleshooting Analytics MCP

Find out why your AI client can't connect to Analytics MCP or gets no data, then fix the problem. Your AI client can often find the cause itself: ask it what Analytics MCP returned, and it tells you the error.

## The AI client shows no Analytics MCP tools or can't connect

The AI client doesn't list Analytics MCP among its tools, or it says that it can't connect to the server.

Check the following in order:

1. Restart the AI client. Most AI clients read their MCP settings only when they start. Quit the client completely, not only its window.
2. Check the server address. It's `https://analytics-mcp.eu.navixy.com/` or `https://analytics-mcp.us.navixy.com/`, with nothing after the last `/`. The region matches the Console where you created the key.
3. Check the key in the AI client's settings. It starts with `nvx_`, and the header value is the word `Bearer`, a space, and the key.
4. Check in Console that the key exists and hasn't expired. Console deletes a key when the roles of the person who created it change.

A deleted or expired key can't work again. Create a new key and put it into the AI client's settings. The connection works when the client answers `Which Navixy workspaces can you read through navixy-analytics?` with your workspaces.

In Claude Code, run `claude mcp list`. If the address of `navixy-analytics` is empty or cut off, the add command was probably split across lines. Remove the server with `claude mcp remove navixy-analytics` and add it again with the command on one line. Then start a new Claude Code session: a session that you opened before you added the server doesn't load it.

## A sign-in page opens in the browser

Analytics MCP has no sign-in page. Some AI clients open a sign-in page when the server refuses the API key or when the client sends no key. Close the page, then check the address and the key as described in [The AI client shows no Analytics MCP tools or can't connect](#the-ai-client-shows-no-analytics-mcp-tools-or-cant-connect).

If your AI client has no setting for request headers, it can't connect. See [Supported AI clients](README.md#supported-ai-clients).

## Claude Desktop says that the server disconnected

Claude Desktop shows an error with the server's name when it loses the connection to the server.

To fix it, follow these steps:

1. Quit Claude Desktop completely from its menu and open it again. Closing or reloading the window isn't enough.
2. Check that the `claude_desktop_config.json` file still has your key and the server address. See [Connect Analytics MCP](connect-analytics-mcp.md).
3. If the error remains, check that Node.js is installed. Claude Desktop connects through `mcp-remote`, which needs Node.js.

## The AI client can't read a workspace

The AI client says that IAM, the Navixy service that checks the key, refused the workspace. Or the client doesn't list a workspace that you expect.

The AI client reads only the workspaces that the key's role covers. Ask the client which workspaces it can read. If the workspace isn't in the list, use a key whose role covers it. One key reads every workspace of its role, so you don't need a separate connection for each workspace.

## Reports or Dashboards returns a not-enabled or rights error

The AI client says that the product isn't enabled, or that the key has no rights. The error code is `product_not_enabled` or `insufficient_rights`.

Check the following in order:

1. Check that the workspace includes Reports or Dashboards.
2. Check that the key's role includes the product, with the **Standard reporting** or **Standard dashboards** feature.
3. Check that the role allows the report template with **View** and **execute**, or allows the dashboard. Fuel data needs the **Fuel** template, and visits to geo objects need the **Locations and visits** template. See [What the client reads](reports.md#what-the-client-reads) to learn which template each topic needs.

You can't change a key's role. To give the AI client other access, create a new key with another role. See [Choose a role for the key](connect-analytics-mcp.md#choose-a-role-for-the-key).

## Answers have no assets

Reports and Dashboards return data with no assets, or every value is empty.

The AI client reads only the assets, devices, and geo objects that the key's role allows in Business Data Repository. Check that the role has the **View** action for assets and devices. If the role has no access to Business Data Repository, every answer is empty.

Other data needs more access:

* Visits to geo objects need the **View** action for geo objects. Without it, Reports returns no visits.
* Fuel figures need the **View** action for all devices. When the role allows only some devices, every fuel figure is empty, and the response says why.

## Days or times are shifted

The AI client reports a day that starts or ends at the wrong hour, or "yesterday" covers the wrong dates.

Reports counts days in the time zone that the AI client sends, and Dashboards writes times in it. Tell the client your time zone, such as `Europe/Madrid`, in your question or in the client's instructions.

## A report link opens another period or other figures

The report that a link from the AI client opens shows another period, or figures that differ from the client's answer.

The report link has no time zone. The report page counts the days of the period in your browser's time zone. Check that the AI client used the same time zone as your browser. When the period ends after today in the browser's time zone, the report opens with its default period instead. See [Report links](reports.md#report-links).

## The AI client says that there were too many requests

The AI client reports a 429 error. The error has one of two causes:

* Too many key checks. Analytics MCP accepts 100 failed key checks per minute from one network address, and 100 key checks per minute for one key. Wait 60 seconds and ask again. Valid keys of different AI clients on one office network don't count against each other.
* The limit of calls in a product. If the error code is `tool_rate_limited`, the key made 250 calls that read data in this workspace in the last 24 hours. Try again later.

## A tool call takes a long time or fails with no answer

A tool call can take up to 60 seconds. Reading a dashboard takes the longest. If the tool returns `tool_unavailable` or `no answer: timeout`, try again later or ask for a shorter period.

## The AI client still reads data after you deleted the key

Analytics MCP keeps the result of a key check for up to 5 minutes. After you delete the key, the AI client can read data for up to 5 minutes more. Then every request fails with the 401 status.

## The AI client shows an HTTP status from Analytics MCP

If the AI client shows an HTTP status from Analytics MCP, this table gives the cause:

| Status | Cause | What to do |
| ------ | ----- | ---------- |
| 400 | The AI client sent a request that Analytics MCP can't read, or a client name that it doesn't accept. | Update the AI client, or report the message to its vendor. |
| 401 | The request has no key, or the key is wrong, deleted, or expired. The message is "A Console API key is required" or starts with "IAM refused the key". | Check the key. Create a new key if the old key is deleted or expired. |
| 403 | The request came from a web page. Analytics MCP refuses such requests. | Use an AI client that runs as a program on your computer or server. See [Supported AI clients](README.md#supported-ai-clients). |
| 429 | Too many key checks from your network address or for your key. | Wait 60 seconds and try again. |

[Errors](tools.md#errors) describes the errors that a tool returns after the connection works.

## See also

* [Connect Analytics MCP](connect-analytics-mcp.md): Check your AI client's settings against the steps.
* [Analytics MCP tools](tools.md): Look up the limits and the errors of every tool.
* [API keys](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/api-keys) in the Console documentation: Learn when a key stops working.
