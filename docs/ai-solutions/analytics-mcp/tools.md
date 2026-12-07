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

This page describes the `context` tool, the Reports tools `run_report_totals` and `propose_report`, and the Dashboards tool `read_dashboard`. It also describes the rules that apply to every tool: the parameters, the limits, and the errors. To connect your AI client, see [Connect Analytics MCP](connect-analytics-mcp.md).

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

The other tools read one product's data. Each tool calls the product with the key's role, and the product decides what the client can read. The AI client gets the list of tools and their parameters from the server when it connects. The sections that follow describe the tools of each product and its part of the `context` response.

## Reports tools

Reports has 2 tools, `run_report_totals` and `propose_report`, and its part of the `context` response. To learn which questions the tools answer, see [Reports in Analytics MCP](reports.md).

### What context returns for Reports

With a workspace ID, the `reports` part of the `context` response has these fields:

| Field | Description |
| ----- | ----------- |
| `today` | Today's date in the time zone of the call, such as `2026-12-07`. A report period can't end after it. |
| `timeZone` | The time zone of the call. |
| `periods` | The preset periods of the report page: `today`, `yesterday`, `this_week`, `last_week`, `this_month`, and `last_month`. Each has `from` and `to`, its first and last day. A week starts on Monday. This week and this month end today. |
| `templates` | The report types that the key's role lets the client run. Each has its `code`, its `name`, and a `description`. The description names the figures that `run_report_totals` returns for the report type, and its view options. |
| `assets` | The assets that the client can read, each with its `id` and `title`. It's in the response only when there are at most 200 assets. |
| `assetCount` | The number of assets that the client can read. It's 0 when `templates` is empty. |

The report types:

| Code | Report type | Totals in run\_report\_totals | View options in propose\_report |
| ---- | ----------- | ----------------------------- | -------------------------------- |
| `trips_and_stops` | Trips and stops | Yes | `tab`, `kind` |
| `sensor_readings` | Sensor readings | Yes | `step` |
| `driver_performance` | Driver behavior. `context` returns the name `Driver performance`. | No | None |

When the role includes the **Standard reporting** feature but no report type, `templates` is an empty list. The `context` call runs no report, so it doesn't count toward the limit of calls that read data.

### Parameters of the Reports tools

`run_report_totals` and `propose_report` have these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | Yes | The workspace, as `context` lists it. |
| `timeZone` | Yes | The user's time zone in the IANA format, such as `Europe/Madrid`. Reports starts each day of the period at midnight in this time zone. Reports refuses a fixed offset, such as `+01:00`, except UTC. |
| `report` | Yes | The report type's code, as `context` lists it in `templates`, such as `trips_and_stops`. |
| `from` | Yes | The period's first day, such as `2026-11-30`. |
| `to` | Yes | The period's last day, included. The period has at most 31 days and ends today at the latest. |
| `assets` | Yes | `"all"`, or a list of asset IDs, as `context` lists them: up to 500 IDs in `run_report_totals`, and up to 200 in `propose_report`. |

Analytics MCP drops a parameter that the tool doesn't have, and Reports doesn't receive it. Reports refuses a view option that the report type doesn't have, such as `step` for Trips and stops.

### The run\_report\_totals tool

`run_report_totals` runs a report and returns its totals, as the report page shows them. It doesn't return the lines of the report log. The tool works for Trips and stops and Sensor readings. For Driver behavior, it returns the error `invalid_tool_call`, whose details give `report`: `no totals for this report yet`.

Every response has `dataFrom`, the time when the data of the assets starts, and `dataUntil`, the time up to which the data is loaded. Both are in the call's time zone, with the offset. A `null` value gives no information about that end. For a period with no loaded data and nothing found in it, the response has these 2 fields and no figures.

For Trips and stops, the response has these fields:

* `totals`: The figures for all the assets together.
* `assets`: A line for each asset with a trip or a stop, with `assetId`, `title`, and `figures`. The asset that drove the farthest comes first. The response has up to 50 lines, and `assetsOmitted` counts the remaining lines.
* `assetsInScope`: The number of assets that the report covers, including the assets with no trip or stop.

The figures are `trips` and `stops`, the number of trips and stops, and `distanceM`, the distance in meters. They also include `drivingS`, the driving time in seconds, and `maxSpeedKmh`, the maximum speed in km/h. `stopS` is the total length of the recorded stops in seconds. A `null` figure means no data, not 0.

For Sensor readings, the response has these fields:

* `assets`, `devices`, `sensors`, and `samples`: The number of assets, GPS devices, sensors, and readings in the report, including the lines that `seriesOmitted` counts.
* `series`: A line for each sensor that sent a reading in the period. A sensor with no reading in the period has no line. The response has up to 50 lines, and `seriesOmitted` counts the remaining lines.
* `stepSeconds`: The length of the intervals for the coverage and the pauses, in seconds. It's the report page's default interval for the period, and `null` when the response has `coverageNote`.
* `terms`: The report page's definitions of the coverage and of a pause.
* `coverageNote`: Why the coverage and the pauses are `null`. Reports adds it when the period has more data at these intervals than one run can read. It also adds it when the data at these intervals couldn't be read.

Each line in `series` has `assetId`, `title`, `deviceId`, and the sensor's `key`, `unit`, and `type`. Its figures are `average`, `min`, `max`, `first`, `last`, `change`, and `samples`, the number of readings. It also has `coverage`, the percentage of intervals with a reading, where `0.9` means 0.9 %. `pauses` and `pausedS` are the number of pauses and their total length in seconds. `longestPauses` lists the 3 longest pauses, each with `from`, `to`, and `seconds`.

Each `run_report_totals` call counts toward the limit of calls that read data. A call that Reports refuses before it runs the report, such as a call with a wrong period, doesn't count.

### The propose\_report tool

`propose_report` checks a report as the report page would open it, and returns a link that opens it. The tool works for every report type in `templates`. It has the [parameters of the Reports tools](#parameters-of-the-reports-tools) and an optional `view` object with the view options of the report type:

| Field of view | Report type | Description |
| --------------- | ----------- | ----------- |
| `tab` | Trips and stops | `"days"` opens the **Days** tab, and an asset ID opens the asset's tab. By default, the report opens on the **Summary** tab. |
| `kind` | Trips and stops | `"trip"` or `"stop"` keeps only trips or only stops in the log. By default, the log has both. |
| `step` | Sensor readings | The interval in seconds: `300`, `600`, `1800`, `3600`, `14400`, or `86400`. By default, the report uses its default interval for the period. |

The response has the checked report in `report`, `from`, `to`, `assets`, and `view`, and the link in `link`. When the `step` is too short for the period, Reports uses the shortest interval that the period allows. Then `adjusted` names the changed field and the reason. Reports refuses every other mistake with the error `invalid_tool_call`.

The link opens the report in Reports, in the call's workspace. The link has no time zone: the report page uses the browser's time zone. When the period ends after today in the browser's time zone, the report opens with its default period.

`propose_report` runs no report, so it doesn't count toward the limit of calls that read data.

### Reports errors

Besides the [errors from the products](#errors-from-the-products), the Reports tools return these errors:

| Status | Code | Cause | What to do |
| ------ | ---- | ----- | ---------- |
| 400 | `invalid_tool_call` | The details name `size`: the report has more data than one run can read. | Ask for a shorter period or fewer assets. |
| 503 | `report_source_unavailable` | Reports can't read the report data at the moment. | Try again later. |

## Dashboards tools

Dashboards has one tool, `read_dashboard`, and its part of the `context` response. To learn which questions the tool answers, see [Dashboards in Analytics MCP](dashboards.md).

### What context returns for Dashboards

With a workspace ID, the `dashboards` part of the `context` response has these fields:

| Field | Description |
| ----- | ----------- |
| `now` | The current time in the time zone of the call, with its offset, such as `2026-12-07T16:07:52+01:00`. |
| `timeZone` | The time zone of the call. |
| `dashboards` | The dashboards that the key's role allows, in the order of the tabs in Dashboards. Each has its `code`, such as `trips`, its `name`, such as `Trips`, and `ranges`, the IDs of its periods. |

The dashboards and their periods:

| Code | Name | Periods |
| ---- | ---- | ------------------ |
| `live_status` | Live status | None (`ranges` is `[]`) |
| `trips` | Trips | `1h`, `6h`, `12h`, `24h`, `7d`, `14d`, `31d` |
| `conditions` | Conditions | `1h`, `6h`, `12h`, `24h`, `7d`, `14d`, `31d` |

When the role includes the **Standard dashboards** feature but no dashboard, `dashboards` is an empty list. The `context` call reads no panel, so it doesn't count toward the limit of dashboard reads.

### The read\_dashboard tool

`read_dashboard` reads all the panels of one dashboard for one period, as the dashboard page shows them.

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | Yes | The workspace, as `context` lists it. |
| `timeZone` | Yes | The time zone of the times in the response, in the IANA format, such as `Europe/Madrid`. Dashboards refuses a fixed offset, such as `+01:00`, except UTC. |
| `dashboard` | Yes | The dashboard's code, as `context` lists it, such as `trips`. |
| `range` | For Trips and Conditions | The period's ID, as `context` lists it, such as `7d`. The period ends at the current time. Live status has no periods and accepts no `range`. |
| `previous` | No | `true` reads the period of the same length just before the period in `range`, to compare the 2 periods. `false`, the default, reads the period that ends now. Live status accepts neither `range` nor `previous`. |

The response has the dashboard's code in `dashboard`, its `name`, `range`, and `previous`. The period's start and end are in `from` and `to`, in the call's time zone. For Live status, `range`, `from`, and `to` are `null`. Then `panels` lists every panel of the dashboard, each with its `id`, `type`, and `title`. A panel with data also has these fields:

* `description`: The help text of the panel on the dashboard page.
* `fields`: Each value's `key`, its `label`, and its `unit`, such as `km`. A count and a plain number have no unit.
* `rows`: The rows of a tile, a pie or bar chart, or a table. A panel returns up to 50 rows, and `rowsLeftOut` counts the remaining rows.
* `series`: The lines of a chart over time, in place of `rows`. Each line has `points`, its number of points, and `times`, the times of up to 48 points. For each value, it has `first`, `last`, `min`, `max`, and `mean`, and the values of the points in `values`. For every period except 1 hour, each point is the average of a part of the period, at the start of the part.

A panel without data has `unavailable` in place of these fields, with the reason. For example, the tool doesn't read the panel, or Dashboards has no data source for it yet. A panel whose data is too large for one read also has no data. The other panels of the response still have their data.

The **Asset locations**, **Geofences**, and **Asset trip details** panels always have `unavailable`. The **Address** and **Current geofence** columns of **Fleet details** aren't in the response. A distance is in km, a duration in decimal hours, a speed in km/h, and a voltage in V. Coordinates are in degrees, to 5 decimal places.

Each `read_dashboard` call counts toward the limit of dashboard reads, also when a panel in it fails or the read takes too long. A call that Dashboards refuses before it reads, such as a call with a wrong `range`, doesn't count.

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
