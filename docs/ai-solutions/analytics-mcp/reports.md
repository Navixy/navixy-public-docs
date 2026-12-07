---
description: >-
  Ask your AI client how far your vehicles drove or what your sensors read,
  get the totals of your reports, and open a prepared report in Reports.
tags:
  - reference
  - beta
---

# Reports in Analytics MCP

Ask your AI client how far each vehicle drove last week or what a sensor read yesterday, and get the totals without opening Reports. Through Analytics MCP, the client reads the totals of the **Trips and stops** and **Sensor readings** reports in [Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports). It can also prepare any report type that you can run and give you a link that opens the report.

This page lists questions that work, what the client reads from each report type, and what it doesn't read. To connect your AI client first, see [Connect Analytics MCP](connect-analytics-mcp.md).

{% hint style="info" %}
**Access**

The API key's role must include Reports, with the **Standard reporting** feature. For each report type that the client may use, the role needs the **Report template** with **View** and **execute**. The role also needs the **View** action for assets and devices in Business Data Repository. See [Choose a role for the key](connect-analytics-mcp.md#choose-a-role-for-the-key).
{% endhint %}

## Questions that work

Name the report period and the assets in your question. Without them, the AI client chooses a period and assets itself, and it may choose others than you meant. Also tell the client your time zone once, as [Connect Analytics MCP](connect-analytics-mcp.md) describes.

For example, you can ask:

* "How many kilometers did each of my vehicles drive last week, and which one drove the farthest?"
* "What was the top speed of Volvo FH 4521 yesterday?"
* "What was the total stop time of my vehicles last week, in hours?"
* "What did the sensors of Volvo FH 4521 read last week? Did any sensor stop sending data?"
* "Prepare a Trips and stops report for Volvo FH 4521 for last week, day by day, and give me the link."
* "Give me a link to the Driver behavior report for all my assets for last month."

The AI client answers with the figures and their units. It can also add up, sort, or compare the figures that it read. For example, it can compare the distance of 2 vehicles, or the same vehicle in 2 weeks.

## What the client reads

The AI client reads the totals of one report type for one period at a time, as the report page shows them. It reads only the report types that the key's role lets it run. It also reads only the assets and GPS devices that the role allows in Business Data Repository.

| Report type | What the client can answer | Link to the report |
| ----------- | -------------------------- | ------------------ |
| [Trips and stops](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/trips-and-stops) | Trips, distance, driving time, stops, stop time, and maximum speed, for all assets together and for each asset | Yes, with the **Summary** tab, the **Days** tab, or the tab of one asset, and with only trips or only stops in the log |
| [Sensor readings](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/sensor-readings) | For each sensor: the average, minimum, maximum, first, and last reading, the change, the number of readings, the coverage, and the pauses | Yes, with the interval that you name |
| [Driver behavior](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/driver-behavior) | No figures. The client can describe the report and give you a link to it. The client can name this report type **Driver performance**, the name that Analytics MCP returns for it. | Yes, for all violation types |

A report period is a set of calendar days in your time zone, at most 31 days, and it ends today at the latest. "Last week" is Monday to Sunday, and "last month" is the calendar month. For a period that counts back from now, such as the last 24 hours, ask the client about your [dashboards](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards).

The client gets the figures as follows:

* A distance is in meters, a duration in seconds, and a speed in km/h. The client converts them for you, for example, to kilometers and hours.
* A sensor reading is in the unit that the GPS device sends.
* The stop time counts only the stops that the report records. A stop needs the GPS device to keep sending positions, so the time after an asset's last message isn't a stop. See [How a stop is detected](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/trips-and-stops#how-a-stop-is-detected).
* With the totals, the client gets the time when the report data starts. It also gets the time up to which the data is loaded. For a period with no loaded data, such as a period before the data starts, it gets these 2 times and no figures. So it tells you that the period has no data, rather than giving 0.
* An answer has up to 50 lines: assets in **Trips and stops**, or sensors in **Sensor readings**. The client also gets the number of the remaining lines. In **Trips and stops**, the assets that drove the farthest come first.
* A sensor with no reading in the period isn't in the answer. To find a sensor that stopped sending data, ask about a period that starts before the sensor stopped.
* The coverage is a percentage of the intervals with a reading: 0.9 means 0.9 %. The coverage and the pauses use the report's default interval for the period. When you choose another interval on the report page, the page can show other coverage and pauses.

The client reads the same data as the report page, so the data is as current as in the report. See [How report data is prepared](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/how-report-data-works).

## Assets in your questions

The AI client knows your assets by their names when the key's role allows at most 200 assets. Then you can name an asset in your question, such as Volvo FH 4521. With more assets, the client reads all of them, or the assets whose IDs you give.

The client reads the totals for all assets, or for up to 500 assets that it names one by one. A report link covers all assets, or up to 200 assets.

## Report links

The AI client can prepare a report and give you a link that opens the report in Reports. The report opens with the period, the assets, and the view options that the client chose, such as the **Days** tab. Navixy checks the report before it returns the link, so the report opens as prepared. When the interval of **Sensor readings** is too short for the period, Navixy uses the shortest interval that the period allows. The client tells you about the change.

Open the link in a browser where you are signed in to Navixy. The link opens the report in the workspace that the client read.

The link has no time zone. The report page uses your browser's time zone, so its totals can differ from the client's answer when the client used another time zone. When the period ends after today in the browser's time zone, the report opens with its default period instead.

## What the client doesn't read

The AI client reads the totals of a report, not its lines. It leaves out this data:

* Single trips and stops, with their times and coordinates, from the **Trip and stop log**
* The trip track on the map
* Single sensor readings and the chart of **Sensor readings**
* Driving violations and other figures of **Driver behavior**

To see this data, ask the client for a link to the report and open it.

## Limits

The AI client can read report totals 250 times in 24 hours with one key in one workspace. Each read is one report for one period, so one question can take several reads. For example, a comparison of 2 weeks takes 2 reads. Report links and the list of report types don't count. When the key reaches the limit, the client reports the error `tool_rate_limited`. Try again when the earliest of those reads is more than 24 hours old.

When a report has more data than one read allows, the client gets the error `invalid_tool_call`, which says so. Ask for a shorter period or fewer assets. When Reports is busy, the client reports the error `tool_unavailable`. When Reports can't read the report data, the client reports the error `report_source_unavailable`. Ask again later.

These limits are separate from the limits of [Ask AI in Reports](../navixy-ai-assistant/reports.md). [Analytics MCP tools](tools.md#limits) lists all the limits.

## See also

* [Analytics MCP tools](tools.md#reports-tools): Look up the parameters of the Reports tools and their errors.
* [Ask AI in Reports](../navixy-ai-assistant/reports.md): Ask for a report in a chat next to the report page.
* [Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports): Learn what each report type shows and who can run it.
