---
description: >-
  Run trip, stop, geo object visit, sensor, and driving violation reports for the assets and the
  period that you choose, and download the tables as CSV or Excel files.
tags:
  - overview
  - beta
---

# Reports

Reports answers the questions that a fleet manager asks about a whole period. How far did each van drive last week, how long did it stand still, and how warm did the refrigerated trailer get? Reports shows how your fleet worked over the period that you choose. You see the totals first, then one asset, trip, or sensor. [Tracking](../tracking/) shows where your assets are now, and Reports shows what they did.

<figure><img src="../.gitbook/assets/reports-trips-and-stops.png" alt="The Trips and stops report on the Summary tab, next to the Reports menu. The menu lists the report types in four groups: Fleet activities, Sensors and equipment, Safety and security, and Employee activities. Trips and stops, Locations and visits, Sensor readings, and Driver behavior have no lock, and the other report types show a lock. The Ask AI button is at the top of the page. At the top of the report are the button with the asset of the report, the period button for yesterday, and the Run button. Under them are the time zone of the report and the line Data up to. Six tiles show the totals: Trips, Distance, Driving time, Stops, Stop time, and Max speed. The By asset table has one row for the asset of the report. Under it, the Trip and stop log lists trips and stops with their start, end, duration, distance, driving time, speeds, and coordinates."><figcaption><p>Trips and stops: the totals for the period, one row for each asset, and the log of trips and stops</p></figcaption></figure>

{% hint style="info" %}
**Get a report by asking for it**

Click **Ask AI** on any page in Reports and describe the report that you need, for example "Trips of all my assets yesterday". Navixy AI Assistant proposes the report type, the period, and the assets, and one click opens and runs the report.

<a href="https://app.gitbook.com/s/QZR0A6r78SoqVYXZIB0p/navixy-ai-assistant/reports" class="button primary">Learn how to use Ask AI</a>
{% endhint %}

## What you can do with Reports

**See how your fleet moved, from the totals to a single trip.** At the end of a week or a month, the [Trips and stops](trips-and-stops.md) report shows the totals for the period in tiles. The tiles show the number of trips and stops, the distance, the driving time, the stop time, and the maximum speed. The **By asset** table splits these totals by asset, and the **By day** table splits them by day. Open a tab for one asset to see its days. The **Trip and stop log** lists every trip and stop with its start, end, duration, distance, and speed. Click a trip in the log to see where it started and ended on a map.

**See which places your assets visited.** The [Locations and visits](locations-and-visits.md) report shows when each asset entered and left your geo objects, such as depots and customer sites, and how long it stayed. The tiles show the number of visits, how many geo objects and assets have visits, and the average duration of a visit. The **Visit log** lists every visit, with the assets still inside.

**Check what the sensors reported.** When a load arrives too warm or a tank runs low, open the [Sensor readings](sensor-readings.md) report. It shows the readings of every sensor on your assets' GPS devices over a period. Sensors measure values such as fuel level, temperature, or battery voltage. For each sensor, the report shows the average, the lowest and the highest reading, how much the value changed, and how much of the period has readings. A chart for each unit of measure shows how the readings changed. Click a sensor to open its reading panel, which also lists the pauses: the gaps when the sensor sent no readings for longer than usual.

**Find the assets with the most driving violations.** The [Driver behavior](driver-behavior.md) report counts speeding, idling, high engine RPM, trips that last too long, exits from zones, harsh driving, an unbuckled seatbelt, and SOS alarms for each asset. It compares the totals with the previous period, so you see whether the violations rise or fall. From an asset, open its trips. From a trip, open a panel with the track, the speed, and where each violation happened.

**Share a report and download its tables.** The page address keeps the assets and the period that you chose, so a link to the page opens the same report. Hide the columns that you don't need and download each table as a CSV or Excel file. See [Manage reports](manage-reports.md) to learn how to run a report, share it, and download its tables.

{% hint style="info" %}
**Navigation**

Reports is a Location Intelligence product. To open it, click **Reports** on the sidebar. Reports opens the first report type that you have access to in the Reports menu.
{% endhint %}

## Who it is for

Reports is for the people who manage a fleet and are responsible for it:

* A fleet manager or an operations manager reviews how far the vehicles drove and how long they stood still.
* A dispatcher checks the trips and stops of the day before.
* A maintenance manager checks what the sensors of vehicles and equipment reported.
* A safety manager finds the vehicles with the most speeding or idling.
* An analyst finds the assets and trips behind a total.

A report gives each of them one record of what happened over a period, in one table. They don't have to check each vehicle on the map.

Reports has a set of ready report types. To build your own reports and dashboards from the same kind of data, use [IoT Query Premium](https://app.gitbook.com/o/YVLWhgAwCZPoU5vlRsCs/s/75iUkTidqKcVcd2J49aB/). You query its tables with SQL from your own BI tool.

## Core concepts

* **Report type**: What a report answers. The Reports menu groups the report types under **Fleet activities**, **Sensors and equipment**, **Safety and security**, and **Employee activities**. You can run four report types: [Trips and stops](trips-and-stops.md), [Locations and visits](locations-and-visits.md), [Sensor readings](sensor-readings.md), and [Driver behavior](driver-behavior.md). The other report types show a lock and are offered as paid options. See [Report types with a lock](manage-reports.md#report-types-with-a-lock).
* **Ask AI**: Navixy AI Assistant in Reports. It builds a report from a request in plain language and answers with totals. Open it with the **Ask AI** button, which is on every page in Reports. To learn how to use it, see [AI Assistant in Reports](https://app.gitbook.com/s/QZR0A6r78SoqVYXZIB0p/navixy-ai-assistant/reports).
* **Report**: A report type run for the assets and the period that you choose.
* **Trip**: A movement of an asset from the moment it starts to move until it stands still for at least 5 minutes.
* **Stop**: A period of at least 5 minutes when the asset stands still and its GPS device keeps sending positions.

## Where report data comes from

A report is about your assets, not about GPS devices. Reports combines two things:

* **What the GPS devices send**: Positions, speed, and sensor values.
* **Your assets in** [**Business Data Repository**](../bdr/): A report covers the vehicles, people, or containers that the GPS devices are assigned to.

A report shows data up to the time that it names under the period, in the line "Data up to …". See [How report data is prepared](how-report-data-works.md) to learn when data appears, how far back it goes, and which time zone a report uses.

## Before you start

Check the following before you run your first report:

* **You have access to Reports.** Reports is on the sidebar when your workspace includes Reports and one of your roles includes it. If it isn't on the sidebar, ask [someone who manages roles](../who-manages-your-workspace.md) for access. If your workspace doesn't include Reports, ask someone who can enable products in Console. See [Access to Reports](./#access-to-reports).
* **Your assets have GPS devices.** An asset without an assigned GPS device isn't included in any report. Assign the device before you need the data. Trips that a device recorded before it was assigned to the asset never appear in the reports of this asset. See [Manage assets](../bdr/assets/manage-assets.md).

## Access to Reports

Your role decides which report types you can use. Reports has no access settings of its own.

A role gives access to each report type separately. It can give you one or both of these permissions:

| Access | What it allows |
| --- | --- |
| See the report type | The report type is in the Reports menu, and you can open it |
| Run the report | You can run a report of this type |

To run a report, you need both permissions. A report type that you can't see isn't in the Reports menu, so you can't run it either. If you can see a report type but not run it, its page shows this message instead of the report: "You can see this report but not run it. Running it takes a role with the run permission, which is granted in Console."

In Console, a role gives access to Reports when it includes the **Reports** product with the **Standard reporting** feature. Each report type is a **Report template**: **View** lets you see it, and **execute** lets you run it.

The **Fuel** template isn't a report type. It adds nothing to the Reports menu. It only lets an AI client that uses Analytics MCP read fuel data. See [What the client reads](https://app.gitbook.com/s/QZR0A6r78SoqVYXZIB0p/mcp-servers/analytics-mcp/reports#what-the-client-reads).

The [report types with a lock](manage-reports.md#report-types-with-a-lock) appear in the Reports menu for everyone, whatever their role.

A report includes only the assets that your roles let you see in **Assets**. For each asset, it includes only the data of the GPS devices that your roles let you see. If your roles let you see no asset, every report shows **No data yet**.

Anyone who can open Reports can use **Ask AI**. AI Assistant has no access settings of its own. It proposes only the report types that you can run, and it uses only the assets that your roles let you see.

If you need a report type that isn't in your Reports menu, ask someone who manages roles. See [Access and roles](../access-and-roles.md) to learn how roles give access to the products.

## Where to start

Start with [Manage reports](manage-reports.md). It takes you from opening Reports to your first report for the assets and the period that you choose. To learn what each figure and column means, read [Trips and stops](trips-and-stops.md), [Locations and visits](locations-and-visits.md), [Sensor readings](sensor-readings.md), and [Driver behavior](driver-behavior.md). If a report is empty or a trip is missing, see [Troubleshooting reports](troubleshooting.md).

## Section contents

* [Manage reports](manage-reports.md): Run a report, ask for one in plain language, share it by its link, and download its tables.
* [How report data is prepared](how-report-data-works.md): Learn when new data appears in a report, how far back reports go, and which time zone a report uses.
* [Trips and stops](trips-and-stops.md): Learn how trips and stops are detected and what the tiles, tables, and log of the report show.
* [Locations and visits](locations-and-visits.md): Learn which stays count as visits to a geo object and what the tiles and the visit log show.
* [Sensor readings](sensor-readings.md): Learn which values the report includes and how the average, the change, and the coverage are calculated.
* [Driver behavior](driver-behavior.md): Learn which driving violations the report counts, when a violation type shows a number, and what the tabs and the trip panel show.
* [Troubleshooting reports](troubleshooting.md): Find out why a report is empty, a trip is missing, or you can't open a report.
* [Reports in Analytics MCP](https://app.gitbook.com/s/QZR0A6r78SoqVYXZIB0p/mcp-servers/analytics-mcp/reports): Ask your own AI client, such as Claude Code or Cursor, about the totals of your reports, and get links that open them.
