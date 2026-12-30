---
description: >-
  Ask your AI client about the trips, driving, fuel, geo object visits, and
  sensors of your vehicles, and open a prepared report in Reports.
tags:
  - reference
  - beta
---

# Reports in Analytics MCP

Ask your AI client how far each vehicle drove last week, which vehicle brakes harshly most often, or how much fuel your fleet used, and get the answer without opening Reports. Through Analytics MCP, the client reads the data of [Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports) by topic: trips, driving, fuel, visits to geo objects, and sensors. It reads the figures of a period, and also the single trips, violations, fuel events, and visits that the figures count. A fuel event is a refuel, a drain, or an anomaly: an unexpected change of the fuel level. It can also prepare a report and give you a link that opens the report.

This page lists questions that work, what the client reads on each topic, and what it doesn't read. To connect your AI client first, see [Connect Analytics MCP](connect-analytics-mcp.md).

{% hint style="info" %}
**Access**

The API key's role must include Reports, with the **Standard reporting** feature. Each topic needs its **Report template** with **View** and **execute**, as the table in [What the client reads](#what-the-client-reads) lists. The role also needs the **View** action for assets and devices in Business Data Repository, and for geo objects to read visits and the violations that name a geo object, such as zone exits. See [Choose a role for the key](connect-analytics-mcp.md#choose-a-role-for-the-key).
{% endhint %}

## Questions that work

Name the period and the assets in your question. Without them, the AI client chooses a period and assets itself, and it may choose others than you meant. Also tell the client your time zone once, as [Connect Analytics MCP](connect-analytics-mcp.md) describes.

For example, you can ask:

* "How many kilometers did each of my vehicles drive last week, and which one drove the farthest?"
* "List the trips of Volvo FH 4521 yesterday that were longer than 20 km, with the coordinates where each trip started and ended."
* "Where did Volvo FH 4521 drive on its first trip yesterday?"
* "Which vehicles had the most harsh braking per 100 km last month?"
* "List the speeding violations of Volvo FH 4521 last week that were more than 20 km/h over the limit."
* "How much fuel did each vehicle use last week, in liters per 100 km? Were there any fuel drains?"
* "Which geo objects did my vehicles visit most often last month, and how long was the average stay?"
* "Which vehicles were inside a geo object between 18:00 and 08:00 last week?"
* "What did the fuel level sensor of Volvo FH 4521 read during each trip yesterday?"
* "How many hours was the ignition of Volvo FH 4521 on yesterday?"
* "What did our rules detect today, and which situations are still open?"
* "Give me a link to the Driver behavior report for all my assets for last month."

Places come as coordinates. The client doesn't get addresses. The driving questions need a rule for the violation type, or Navixy's built-in rules, as [What the client reads](#what-the-client-reads) explains.

The AI client answers with the figures and their units. It can also add up, sort, or compare the figures that it read, and combine data of different topics. For example, it can compare the fuel use of 2 vehicles, or match the sensor readings of a vehicle with the times of its trips.

## What the client reads

The AI client reads one topic at a time, for one period. It first reads the figures of the period, for example for each asset or each day. It reads single trips, violations, fuel events, and visits only when your question needs them, because each read counts toward the [limit](#limits).

In a role, each kind of Reports data has a **Report template**. 4 templates are report types, with a report page in Reports. The **Fuel** template has no report page. It only gives the role access to fuel data. The client can't prepare a report link for fuel data.

| Topic | What the client can answer | Report template in the role |
| ----- | -------------------------- | --------------------------- |
| Trips | Trips and stops, distance, driving time, stop time, top speed, average speed, and stops per 100 km. The hours that the engine ran, and the part of them when the vehicle stood still. Single trips and stops, with their times, distance, and speeds, the coordinates where each trip started and ended, and the coordinates of each stop. The track of one trip: its positions with times and speeds. | [Trips and stops](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/trips-and-stops) |
| Driving | For each vehicle: driving time, distance, speeding, the largest excess over the speed limit, the share of driving time spent speeding, harsh braking, harsh acceleration, and harsh turns, each of the last 3 also per 100 km, and all 4 types together per 100 km. Also the other violation types, such as zone exits. Single violations, with their times, limit, peak value, coordinates, and the geo object that a zone violation names. | [Driver behavior](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/driver-behavior) |
| Fuel | Fuel used, refueled, drained, and used while idling, the last fuel level, liters per 100 km and per engine hour, and the number of days that the fuel lasts. Single refuels, drains, and anomalies, with the tank, the fuel levels before and after, and the volume. | **Fuel** |
| Visits | Visits and passes through geo objects, the hours inside, and the average stay, also for a part of each day, such as 18:00 to 08:00. Single visits, with the entry and exit times and the stay. | [Locations and visits](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/locations-and-visits) |
| Sensors | For each sensor: the number of readings, the last, minimum, maximum, and average reading, the coverage, and the gaps. For an on/off sensor, such as the ignition, also the hours that it was on. The readings over time: one point for each interval that has a reading. | [Sensor readings](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/sensor-readings) |

The client gets the figures for all assets together, or for each asset, for each day, or for each asset on each day. It gets visits also for each geo object, and violations also for each violation type. It reads only the assets, GPS devices, and geo objects that the role allows in Business Data Repository.

A period is a set of calendar days in your time zone, and it ends today at the latest. For figures, a period has at most 92 days, such as a quarter. For single trips, violations, fuel events, visits, and readings over time, it has at most 31 days. "Last week" is Monday to Sunday, and "last month" is the calendar month. For a period that counts back from now, such as the last 24 hours, ask the client about your dashboards. See [Dashboards in Analytics MCP](dashboards.md).

The client gets the figures as follows:

* A distance is in kilometers, a duration in hours or minutes, a speed in km/h, and fuel in liters. A sensor reading is in the unit that the GPS device sends.
* A trip, a stop, and a violation count on the day when the trip or the stop starts. A trip that continues after midnight counts in full on its first day. A trip still in progress isn't in these figures, but the client gets a separate list of these trips. See [How a trip is detected](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/trips-and-stops#how-a-trip-is-detected).
* A stay in a geo object of at least 2 minutes is a visit, and a stay of 20 seconds to 2 minutes is a pass. A shorter stay doesn't count. A visit counts on the day of its entry, and its hours count on the days that it covers.
* An empty value means no data, not 0. For example, a violation type that has no rule, or trips that Navixy hasn't checked for violations yet, have empty values. A rate or an average is also empty when there is nothing to divide by, such as the average stay of a geo object with no visit.
* For an average or a rate, such as liters per 100 km, the client also gets the 2 numbers that it's calculated from. So the client can add up several assets or days correctly.
* With the figures, the client gets the time when the data starts. For trips, visits, and sensors, it also gets the time up to which the data is loaded. For a period with no data, such as a period before the data starts, it gets these times and no figures. So it tells you that the period has no data, rather than giving 0.
* An answer has up to 50 rows. A row has the figures of one group, such as one asset or one asset on one day. The client also gets the number of rows that the answer leaves out. Then the client can ask for larger groups, for example, for each asset instead of for each asset on each day. Single trips, violations, fuel events, and visits come 50 at a time, and the client reads the next 50 when it needs them.

Some figures need more explanation:

* Engine hours and idling: The GPS device must send the ignition state or the engine hours. Trips and stops without this data, and those from before December 8, 2026, aren't in the figure.
* Driving: The data doesn't name drivers, so the figures are for each vehicle. A rule is the limit at which Navixy counts a violation, such as a speed. When your workspace has no rule that Navixy can check, Navixy uses its built-in rules for every violation type. When it has at least one such rule, Navixy uses only your workspace's rules, and a type without a rule is empty. The built-in rules don't check harsh turns, so harsh turns are empty under them.
* Fuel: The fuel figures are for the whole asset, from all its GPS devices. When the role allows only some of the devices of the workspace, every fuel figure is empty. Give the role the **View** action for all devices.
* Sensors: A sensor with no reading in the period isn't in the answer. To find a sensor that stopped sending data, ask about a period that starts before the sensor stopped. The coverage is the percentage of intervals with a reading, at the report's default interval for the period, as the report page counts it.
* Tracks: A track has up to 200 positions. For a longer trip, the client gets one position at equal time intervals, and the last position. The GPS device's history keeps positions for 3 months, so a trip older than that has no track. The history keeps only the last position of each message from the GPS device, and no message that reached Navixy late. So a track can have gaps or no positions, for example when the device sent several positions in one message, or sent the trip after a time without a connection. The trip's distance and times come from all its positions, so they have no such gaps.

The client reads the same data as the report pages, so the data is as current as in Reports. See [How report data is prepared](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/how-report-data-works).

### Situations that your rules detected

The client can also read situations. A situation is something that a rule of your workspace detected, such as speeding or a door that was open too long. The client gets the situations that are open now and those that closed in the last 90 days, each with its rule, its asset or GPS device, and its times. For one situation, it can also read the events, which say why the situation opened and why it closed.

When your workspace has no rules, the client gets an empty list. The client can't list, create, or change rules. No **Report template** is needed for situations. See [The situation tools](tools.md#the-situation-tools).

## Assets in your questions

The AI client knows your assets by their names when the key's role allows at most 200 assets. Then you can name an asset in your question, such as Volvo FH 4521. With more assets, the client reads all of them, or the assets whose IDs you give.

The client reads the data of all assets, or of up to 500 assets that it names one by one. A report link covers all assets, or up to 200 assets.

The client learns the names of geo objects from the visits that it reads. Then it can read the visits of up to 500 geo objects that it names one by one.

## Report links

The AI client can prepare a report and give you a link that opens the report in Reports. Links work for **Trips and stops**, **Locations and visits**, **Driver behavior**, and **Sensor readings**. The report opens with the period, the assets, and the view options that the client chose, such as the **Days** tab. Navixy checks the report before it returns the link, so the report opens as prepared. When the interval of **Sensor readings** is too short for the period, Navixy uses the shortest interval that the period allows. The client tells you about the change. **Locations and visits** opens for all geo objects, with a **Minimum visit duration** of 2 minutes.

A report link covers a period of at most 31 days. Open the link in a browser where you are signed in to Navixy. The link opens the report in the workspace that the client read.

The link has no time zone. The report page uses your browser's time zone, so its figures can differ from the client's answer when the client used another time zone. When the period ends after today in the browser's time zone, the report opens with its default period instead.

## What the client doesn't read

The AI client doesn't read this data, because Navixy doesn't store or calculate it:

* Fuel costs and prices.
* How many days each asset was in use, and how much of the time.
* Distance after working hours, route adherence, and long, short, night, or weekend trips.
* Drivers' names: the data is for each vehicle.
* A risk score for each driver. The client can compare the rates of the violation types instead.
* Sensor limits: hours above or below a limit, limit breaches, out-of-range readings, and the number of switches of an on/off sensor.
* The start and end of each gap of a sensor, which the reading panel of the **Sensor readings** report shows.

To see the data that a report shows, ask the client for a link to the report and open it.

## Limits

The AI client can read Reports data 250 times in 24 hours with one key in one workspace. Each read of figures, each set of 50 single trips, violations, fuel events, or visits, each track, each set of sensor readings over time, each set of 50 situations, and each single situation is one read. So one question can take several reads. For example, a comparison of 2 weeks takes 2 reads. Report links and the list of topics and report types don't count. When the key reaches the limit, the client reports the error `tool_rate_limited`. Try again when the earliest of those reads is more than 24 hours old.

When a question needs more data than one read can return, the client gets the error `invalid_tool_call`, which says so. That read still counts toward the limit. Ask for a shorter period, fewer assets, or fewer geo objects. When Reports is busy, the client reports the error `tool_unavailable`. When Reports can't read the data, the client reports the error `report_source_unavailable`. Ask again later.

These limits are separate from the limits of [AI Assistant in Reports](../navixy-ai-assistant/reports.md). [Analytics MCP tools](tools.md#limits) lists all the limits.

## See also

* [Analytics MCP tools](tools.md#reports-tools): Look up the parameters of the Reports tools, their responses, and their errors.
* [AI Assistant in Reports](../navixy-ai-assistant/reports.md): Ask for a report in a chat next to the report page.
* [Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports): Learn what each report type shows and who can run it.
