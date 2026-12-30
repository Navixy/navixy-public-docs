---
description: >-
  When trips and sensor readings appear in Reports, how long report data is
  kept, what happens to late data, and which GPS devices and time zone apply.
tags:
  - fundamentals
  - beta
---

# How report data is prepared

Reports doesn't read your GPS devices directly. Navixy prepares trips, stops, and sensor readings from device data and stores them. When you run a report, Reports reads this stored data. This page explains when data appears, how long it is kept, and which data a report includes. These rules apply to every report type, except where a section names a single report type. Driver behavior uses the same trips and stops as Trips and stops.

## When new data appears in a report

A report shows trips, stops, and sensor readings up to the time that Navixy has loaded. The report names this time under the period, in the line "Data up to …". When your period goes past this time, the line also says "Later data isn't loaded yet." When your period starts before the earliest report data, the line starts with "No data before …". The report doesn't update by itself while it is open. To see newer data, [run the report again](manage-reports.md#run-a-report) later.

Navixy adds a trip to report data only after the trip ends. A trip ends when the asset stands still for at least 5 minutes. As a result, no report counts a trip that is in progress. Trips and stops says how many of these trips started in the period, for example "1 trip in progress isn't included." See [Tabs and tables](trips-and-stops.md#tabs-and-tables).

When the GPS device sends no data for more than 15 minutes, the trip ends at the last position before the gap. Navixy adds this trip when the GPS device sends data again, or about 32 hours after the trip started. To see where an asset is now, use [Tracking](../tracking/).

Navixy adds visits to geo objects every hour. A visit appears in [Locations and visits](locations-and-visits.md) up to about 1 hour and 20 minutes after the GPS device enters the geo object.

Driver behavior counts the violations of a trip or a stop only after Navixy checks it. Navixy checks trips and stops for violations every 4 hours, so they appear up to about 5 hours after the trip or stop ends. See [When a violation type shows a number](driver-behavior.md#when-a-violation-type-shows-a-number).

## How far back report data goes

Navixy keeps each kind of report data for a fixed time. Navixy keeps sensor readings in steps. A step groups one sensor's values over a fixed time, from 5 minutes to 1 hour. [Sensor readings](sensor-readings.md#how-readings-are-grouped-into-5-minute-steps) explains how steps work.

| Data | Kept for |
| --- | --- |
| Trips and stops | 6 months |
| Sensor readings, in 5-minute to 30-minute steps | 3 months |
| Sensor readings, in 1-hour steps | 12 months |
| Visits to geo objects | 3 months after the visit ends |

A report has no data for a period that is older than the time shown in the table. For sensor readings from 3 to 12 months ago, Navixy keeps only the 1-hour steps.

A report can cover a period of up to 31 days. The earliest report data is from the time when your workspace was created.

## Late data in sensor readings and trips

Late data is data that reaches Navixy long after the GPS device recorded it. Late data is common after a GPS device was offline: the device sends its stored data when it connects again.

Sensor readings includes late data. Navixy adds each late value to the 5-minute step of the time when the GPS device recorded it, so the readings for the period when the device was offline appear in the report.

Trips and stops also includes late data. When a GPS device sends stored positions after it was offline, Navixy adds the trips and stops from them in the next calculation, also those that ended long before.

Navixy doesn't change trips and stops that it already stored. When Navixy ended a trip or a stop while the GPS device was offline, that trip or stop stays as it is. The stored positions after it become new trips and stops. As a result, a report can show a shorter trip, followed by the trips and stops from the stored positions. A position that arrives after a newer position from the same GPS device is left out of trips.

## A GPS device must be assigned to the asset first

A report includes only the trips and readings that Navixy prepared while the GPS device was assigned to an asset. Data from before the assignment isn't added, even after you assign the device.

When you move a GPS device to another asset, the earlier trips and readings stay with the old asset. New trips and readings go to the new asset. A trip or a stop belongs to the asset that the GPS device was assigned to when the trip or stop started, even when the device sends it after the move. Sensor readings go to the new asset within about 30 minutes.

Every report type includes every GPS device of the asset. Trips and stops and Driver behavior include the trips and stops of each device, and Sensor readings shows the readings of each device. When two GPS devices of one asset record the same trip, [Trips and stops](trips-and-stops.md) shows the trip twice, once for each device.

## Which time zone a report uses

A report uses your computer's time zone, as your browser reports it. Reports names this time zone under the assets and the period at the top of the report, in the line "Times are in …".

The period that you choose, the times in the tables, and the days of a report all use this time zone. The days include the rows of the **By day** table and the day groups in the **Trip and stop log**. The period options use this time zone as follows:

* **Today** starts at midnight in this time zone.
* **Yesterday** is the whole previous day, from 00:00 to 23:59.
* **This week** starts on the first day of the week for the language set in your browser.

A downloaded file names the time zone in its column headings, for example "Start (Europe/Berlin)".

In Sensor readings, the intervals use this time zone too. An **Interval** of 1 day starts and ends at midnight in this time zone.

A trip that crosses midnight is one trip. It appears in full on the day when it started.

## Which trips a period includes

A report includes a trip when the trip starts inside the period. A trip that starts before the period and ends inside it isn't included. A trip that starts inside the period and ends after it is included in full, with its whole distance.

Stops follow the same rule. Under the **By asset** table, Reports states it as "A trip or a stop counts in full in the period that it starts in." Under the **By day** table, it says "A trip or a stop counts in full on the day that it starts on."

## Which units a report uses

Reports shows distance in kilometers, speed in km/h, and engine speed in rpm. On screen, a duration shows as hours and minutes, such as "2 h 05 min". In a downloaded file, most durations are a decimal number of hours, such as 1.25 for 1 hour 15 minutes. See [Download a table](manage-reports.md#download-a-table). Sensor values use the unit that the GPS device reports.

## See also

* [Trips and stops](trips-and-stops.md): Learn how a trip and a stop are detected.
* [Sensor readings](sensor-readings.md): Learn how readings are grouped into 5-minute steps.
* [Manage reports](manage-reports.md): Run a report, choose the period, and download a table.
* [Troubleshooting reports](troubleshooting.md): Find out why a trip or a reading is missing from a report.
