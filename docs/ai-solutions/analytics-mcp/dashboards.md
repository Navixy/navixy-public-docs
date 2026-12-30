---
description: >-
  Ask your AI client which assets are offline, which vehicles drove the most,
  or what changed since the period before, and get the figures of your
  dashboards.
tags:
  - reference
  - beta
---

# Dashboards in Analytics MCP

Ask your AI client about the figures on your dashboards and get them with their units, without opening Dashboards. For example, ask which assets are offline now, which vehicles drove the most in the last 7 days, or what changed from the 24 hours before. Through Analytics MCP, the client reads the Live status, Trips, and Fleet health dashboards of [Dashboards](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards). It gets the figures that their panels show.

This page lists questions that work, what the client reads from each dashboard, and the data that it doesn't read. To connect your AI client first, see [Connect Analytics MCP](connect-analytics-mcp.md).

{% hint style="info" %}
**Access**

The API key's role must include Dashboards, with the **Standard dashboards** feature and the dashboards that the client may read. It also needs the **View** action for assets and devices in Business Data Repository. See [Choose a role for the key](connect-analytics-mcp.md#choose-a-role-for-the-key).
{% endhint %}

## Questions that work

Name the dashboard and the period in your question. Without them, the AI client chooses a dashboard and a period itself, and it may choose a different dashboard or period. Also tell the client your time zone once, as [Connect Analytics MCP](connect-analytics-mcp.md) describes.

For example, you can ask:

* "How many assets are offline right now, according to the Live status dashboard?"
* "Which 10 assets haven't reported for the longest time?"
* "Which vehicles drove the most on the Trips dashboard over the last 7 days?"
* "Compare the Trips dashboard for the last 24 hours with the 24 hours before."
* "Which assets need attention for their board voltage on the Fleet health dashboard over the last 14 days?"

The AI client answers with the figures and their units. It can also add up, sort, or compare the figures that it read. For example, it can tell you which share of the fleet drove in a period.

## What the client reads

The AI client reads all the panels of one dashboard for one period at a time, as the dashboard page shows them. It reads the dashboards that the key's role allows, and only the assets and GPS devices that the role allows in Business Data Repository.

| Dashboard | What the client can answer | Periods |
| --------- | -------------------------- | ------- |
| [Live status](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/live-status) | Connection and asset status of each asset, the assets that haven't reported the longest, speeds of the last 24 hours, and the last coordinates of the 50 assets that updated most recently | None: the current moment |
| [Trips](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/trips) | Trips, distance, and driving time, and the top 10 assets by distance, trips, speed, idling time, and engine hours | 1, 6, 12, or 24 hours, or 7, 14, or 31 days |
| [Fleet health](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/conditions) | GPS accuracy, battery and board voltage, mileage, RPM, speed, and the latest diagnostics of each asset | 1, 6, 12, or 24 hours, or 7, 14, or 31 days |

In a fleet of more than 50 assets, the client can name only the 50 assets that updated most recently, with their status and coordinates. Assets that stopped reporting are often not among them. For those, the client reads the 10 assets that haven't reported the longest.

A period ends at the current time and counts back from it. For example, the last 7 days are the 168 hours before now, not the calendar days from Monday to Sunday. For a period of calendar days, or a period that ends in the past, use [Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports).

The client gets the figures as follows:

* Each figure has its unit: km, h, km/h, V, or %. An altitude is in m, and a latitude, longitude, or heading is in °. A count or a plain number, such as engine RPM, has no unit.
* A duration is in hours, as a decimal number, such as 134.37 h. On the dashboard, the same duration shows as 134 h 22 min.
* A time is in the time zone that the client sends.
* From a table with one row for each asset, such as **Fleet details**, the client reads the first 50 rows. It also gets the number of the remaining rows.
* From a chart that shows values over time, such as **Battery voltage trend: top 10, low voltage**, the client reads a summary of each line. The summary has the first, last, lowest, highest, and average value. It also reads up to 48 points of each line. For every period except 1 hour, each point is the average of a part of the period, such as 30 minutes over 24 hours. The time of a point is the start of its part. For example, over 14 days, a point at 10:00 is the average from 10:00 to 17:00.
* A panel that Dashboards has no data for, such as **Fault code events** on Fleet health, returns a reason in place of a figure. So the client can tell you that the panel has no data, rather than 0. See [Panels without data](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/conditions#panels-without-data).

The client reads the same data as the dashboard page, so the data is as current as on the page. For example, a trip appears only after it ends, and Navixy builds trips every 4 hours. See [How current the data is](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards#how-current-the-data-is).

## Comparison with the previous period

The AI client can compare a period with the period of the same length just before it. For example, it compares the last 7 days with the 7 days before them. For a comparison, the client reads the dashboard twice: once for the period, and once for the period before it.

Every period ends now, so the last 24 hours are part of the last 7 days. For this reason, compare a period with the period before it, and not with a longer period that contains it. Live status has no periods, so the client can't compare it with an earlier time.

The dashboards don't say when your data starts. If your GPS devices started to send data during the earlier period, that period counts only the data after the start. Its figures are then lower, or 0, and the comparison shows a rise that didn't happen. Choose a period that your data covers completely.

The client can tell you what changed, where, and by how much. The dashboards record no causes, so the client can't tell you why a value changed.

## What the client doesn't read

The AI client reads the **Latitude** and **Longitude** columns of **Fleet details**. So it can give the last coordinates of the 50 assets that updated most recently. It leaves out this data:

* The **Asset positions** map of Live status. Its positions are the coordinates in **Fleet details**.
* The **Geo objects** panel of Live status
* The **Address** and **Current geo object** columns of **Fleet details**
* The **SOS events** and **Seatbelt violations** panels of Fleet health. The dashboard shows their counts, but the tools don't read them.
* **Asset trip details** on the Trips dashboard, the list of single trips with their start and end positions

To see an asset on the map, use [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking). To look up single trips, use [Asset trip details](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/trips#asset-trip-details), or ask the client about trips. See [Reports in Analytics MCP](reports.md) to learn which trip questions the client answers.

## Limits

The AI client can read dashboards 250 times in 24 hours with one key in one workspace. Each read is one dashboard for one period, so a comparison takes 2 reads. One question can take several reads, for example, when the client reads 2 dashboards. Listing the dashboards and their periods doesn't count. When the key reaches the limit, the client reports the error `tool_rate_limited`. Try again when the earliest of those reads is more than 24 hours old.

One read takes about 1 second, and up to 50 seconds for a long period and a large fleet. When Dashboards is busy or a read takes too long, the client reports the error `tool_unavailable`. Ask again later, or with a shorter period. A read that took too long still counts toward the limit.

These limits are separate from the limits of [AI Assistant in Dashboards](../navixy-ai-assistant/dashboards.md). [Analytics MCP tools](tools.md#limits) lists all the limits.

## See also

* [Analytics MCP tools](tools.md#dashboards-tools): Look up the parameters of the Dashboards tool and its errors.
* [AI Assistant in Dashboards](../navixy-ai-assistant/dashboards.md): Ask about the dashboards in a chat next to the dashboard page.
* [Dashboards](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards): Learn what each dashboard shows and how current its data is.
