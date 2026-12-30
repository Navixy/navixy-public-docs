---
description: >-
  Fix an empty report, a missing or repeated trip, a missing asset or sensor, a
  trip on the wrong day, violations that show no number, and messages when a
  report or Ask AI doesn't run or open.
tags:
  - troubleshooting
  - beta
---

# Troubleshooting reports

This page covers the most common problems in Reports and is organized by what you see. Each entry lists what to check first, then what to do. To learn how Navixy prepares report data, see [How report data is prepared](how-report-data-works.md).

## The report is empty

Reports shows one of the following messages:

* In Trips and stops, the **Trip and stop log** shows "No trip or stop started in this period." When you select **Trips** or **Stops** for the log, it shows "No trip started in this period." or "No stop started in this period."
* Sensor readings shows "No sensor reported a reading in this period."
* Sensor readings shows "No sensor matches the filters."
* Sensor readings asks you to select the assets to show readings for when you open it.
* A report shows **No data for this period** with "The data starts on … Select a later period." or "Data is loaded up to … Run the report again later."
* A report shows **No assets available** with "This workspace doesn't have assets yet, or you don't have access to them."
* A report shows **No data yet** with "The report will appear here when your fleet's data is available in this workspace."

Check the following, in this order:

1. **The period.** A trip or a stop belongs to the period in which it started. Choose a longer period, such as **Last week**, and click **Run**.
2. **The time of the report.** A report shows data up to the time in the line "Data up to …" under the period. Later data isn't loaded yet. Run the report again later to see newer data.
3. **The GPS device.** An asset without a GPS device has no trips and no readings. Assign a GPS device to the asset in [Manage assets](../bdr/assets/manage-assets.md). Data from before the assignment isn't added.
4. **The age of the data.** Navixy keeps trips for 6 months, sensor readings in 5- to 30-minute steps for 3 months, and sensor readings in 1-hour steps for 12 months. A period older than these limits has no data. For details, see [How far back report data goes](how-report-data-works.md#how-far-back-report-data-goes).
5. **The filters.** In Sensor readings, the **Sensors** and **Devices** filters can leave no rows. The report then shows "No sensor matches the filters." Click **Clear filters** to show every sensor again.

**No assets available** has two possible causes. If your workspace has no assets, create an asset and assign a GPS device to it in [Manage assets](../bdr/assets/manage-assets.md). A new asset can take about 30 minutes to appear in Reports. If your workspace has assets, your roles don't let you see them. Ask [someone who manages roles](../who-manages-your-workspace.md) for access to the assets.

**No data yet** means that report data isn't available in your workspace yet. Open the report again later. If the message stays, contact Navixy support.

When you open Sensor readings, it asks you to select the assets to show readings for, then click **Run**. The report has no assets yet. Click the button that shows the assets, choose the assets or **All assets**, then click **Run**.

The report is working when the **Trips** tile in Trips and stops, or the **Readings** tile in Sensor readings, shows a number above 0.

## A trip from today is missing

The trip is still in progress, or it ended after you ran the report. A trip appears in a report after it ends. A trip ends when the asset stands still for at least 5 minutes. When a trip was still in progress at the time in "Data up to …", that line ends with "1 trip in progress isn't included."

If the GPS device stopped sending data during the trip, the trip appears later. It appears when the device sends data again, or about 32 hours after the trip started. Check where the asset is now in [Tracking](../tracking/), and click **Run** to run the report again.

## A trip is missing or shorter than expected

Check the following:

* **The GPS device was offline.** When the GPS device was offline, Navixy ended the trip that was in progress. The trip stays shorter, and the positions that the GPS device sends afterwards appear as separate trips and stops. See [Late data in sensor readings and trips](how-report-data-works.md#late-data-in-sensor-readings-and-trips).
* **The distance was under 100 m.** A movement shorter than 100 m isn't a trip.
* **The GPS device was assigned later.** Trips from before the GPS device was assigned to the asset never appear. If you moved the GPS device from another asset, the earlier trips stay with the other asset.
* **The positions were unreliable.** Navixy doesn't use positions from a mobile network or Wi-Fi, or positions with poor satellite reception. A trip in an area with poor reception can be shorter or missing.
* **The GPS device reports rarely.** A trip ends when the GPS device sends no data for longer than the gap described in [How a trip is detected](trips-and-stops.md#how-a-trip-is-detected). Some devices are set to send positions less often than that gap while moving. Such a device gives split or missing trips, although it keeps sending data. When the device sends no odometer reading, too few positions also make the distance too short. The reason is that the straight lines between distant positions are shorter than the road. Shorten the reporting interval in the configuration of the GPS device, both for moving and for standing still. A shorter interval uses more mobile data on the SIM card.

## An asset is missing from the report

Check the following:

* **The asset is new.** A new asset can take about 30 minutes to appear in Reports.
* **The asset has no GPS device.** An asset without a GPS device has no trips, stops, visits, or readings, so most tables have no row for it. Assign a GPS device to the asset in [Manage assets](../bdr/assets/manage-assets.md).
* **Your roles don't let you see the asset.** A report includes only the assets that your roles let you see in **Assets**, and only the data of the GPS devices that your roles let you see. Ask someone who manages roles for access to the asset and its GPS devices. See [Access to Reports](./#access-to-reports).
* **The asset isn't chosen.** Click the button that shows the chosen assets, such as **All assets**. In the list, choose the asset or **All assets**. Then click **Run**. The search in the list of assets finds an asset by its name or ID. You can choose at most 200 assets one by one. To include more, choose **All assets**.

In Trips and stops, the **By asset** table has a row for every asset in the report, including an asset that made no trips or has no GPS device. When the asset has a row with no trips, the asset is in the report but has no finished trips in the period. See [The report is empty](#the-report-is-empty).

## A trip appears twice

The asset has two GPS devices, and both devices recorded the trip. Every GPS device of an asset counts in a report, so Trips and stops shows the trip once for each device. The asset's figures, such as **Trips** and **Distance**, count the trip twice.

The **Device** column in the **Trip and stop log** shows which GPS device recorded each row. The log has this column when an asset's rows come from more than one device. In Sensor readings, each device has its own rows in the same way.

If one of the GPS devices shouldn't belong to the asset, remove it from the asset in [Manage assets](../bdr/assets/manage-assets.md). The change applies to new trips. Trips that Navixy prepared before the change stay with the asset. See [A GPS device must be assigned to the asset first](how-report-data-works.md#a-gps-device-must-be-assigned-to-the-asset-first).

## A trip appears under the wrong day

A report uses your computer's time zone. Reports names this time zone under the assets and the period at the top of the report, in the line "Times are in …". Your computer can be in a different time zone from the place where the asset drove. In that case, a trip near midnight appears under the day in your computer's time zone.

To see the days in another time zone, open the report on a computer that is set to that time zone. For details, see [Which time zone a report uses](how-report-data-works.md#which-time-zone-a-report-uses).

A trip that crosses midnight appears in full on the day when it started.

## A sensor has an unfamiliar name or no unit

Sensor readings shows each sensor under the key that the GPS device sends, such as `fuel_level` or `temperature_2`. The key comes from the GPS device, and Reports shows no label for it. To find out what a key means, check the documentation of the GPS device.

A Teltonika device sends numbered keys, such as `avl_io_66`. Some of its values appear twice: under the numbered key, and under the name that Navixy gives the value, such as `board_voltage_mv`. See [Which values the report includes](sensor-readings.md#which-values-the-report-includes).

The **Unit** column shows the unit that the GPS device reports. When the GPS device reports no unit, the report shows the value without a unit. In the chart, such values are under **Readings with no unit**.

## A sensor is missing from the report

First, check that the **Sensors** and **Devices** filters in Sensor readings don't hide the sensor. Click **Clear filters** to show every sensor.

Sensor readings includes a sensor only when its GPS device sent numeric values for it in the period. Navixy can't add or configure a sensor: it stores what the GPS device sends. Check the GPS device and its installation:

* **The input.** The model of the GPS device has no such input, or the vehicle doesn't pass that CAN or OBD value to the device. Check the documentation of the GPS device and of the vehicle.
* **The device configuration.** Reading CAN or OBD data isn't enabled in the configuration of the GPS device.
* **The sensor.** The sensor has no power or is wired wrongly.

## A sensor has gaps

The line of the chart breaks where an interval has no reading, and **Coverage** is below 100%. A break doesn't always mean that the GPS device was off: a device can keep sending messages without this value. Navixy doesn't fill a break with the last known value.

The [reading panel](sensor-readings.md#reading-panel) lists the long breaks as gaps, with the length of each gap. A gap is a break that lasts more than 2.5 times as long as this sensor's usual break between readings. To open the reading panel, click the sensor's row in the table.

The usual causes are in the configuration of the GPS device:

* The device sends the value only when it changes.
* The device reports rarely.
* The device sleeps while the ignition is off and sends only short status messages.

To get more readings, change these settings in the configuration of the GPS device.

## A sensor shows a wrong value

Navixy can't change how a sensor is read. It has no sensor settings, such as a divider or a calibration table. It shows each value as the GPS device sends it, in the device's unit. When a value looks wrong, check the following:

* The power and the wiring of the sensor, or its Bluetooth pairing with the GPS device
* The configuration of the GPS device
* For a fuel level sensor, the tilt of the tank

Some fuel level sensors send a fixed value, such as 65454 or 65455, when the sensor is disconnected or has failed. Navixy shows such a value as a normal number, and it counts in **Avg**, **Min**, and **Max**. Check the documentation of the sensor for the values that it uses to report a fault.

## Driver behavior shows no number of violations

In **Driver behavior**, a violation cell shows **No rule**, **Not checked yet**, or **Not supported** instead of a number. The value says why:

| Value | What it means |
| --- | --- |
| **No rule** | There was no rule for this violation type when Navixy checked the trips and stops. A rule added later applies only to the trips and stops that Navixy checks after that. |
| **Not checked yet** | Navixy hasn't checked the trips and stops yet. Violations appear up to about 5 hours after a trip or stop ends, so run the report again later. Trips and stops from before Navixy started to check for violations stay **Not checked yet**. |
| **Not supported** | The GPS device doesn't send the ignition state that **Excessive idling** needs. Navixy can't count idling for the device. |

An asterisk (\*) next to a value means that some trips and stops aren't checked yet. A number with an asterisk counts only the trips and stops that Navixy has checked so far. To see the full count, run the report again after about 5 hours. For details, see [When a violation type shows a number](driver-behavior.md#when-a-violation-type-shows-a-number).

## A report doesn't run

Reports shows one of the following messages instead of the report:

| Message | What to do |
| --- | --- |
| **This report is too large**, "Select a shorter period or fewer assets." | Choose a shorter period or fewer assets, then click **Run**. |
| **This report is too large**, "Select a shorter period, fewer assets, or a longer interval." | This text appears in Sensor readings. Choose a shorter period, fewer assets, or a longer **Interval**, then click **Run**. |
| **The report can't run with this selection**, "Select a different period or other assets." | Choose a different period or other assets, then click **Run**. |
| **Report data is unavailable**, "Failed to load the report data. Try again later." | Wait a few minutes and click **Try again**. If the message appears again, contact Navixy support. |

A report that is too large doesn't run at all. Reports never shows only a part of a report.

## Ask AI doesn't answer

The **AI Assistant** panel can show a message in three places: instead of a reply, under a reply, or under the question box. To learn what each message means and what to do, see [Messages in the AI Assistant panel](https://app.gitbook.com/s/QZR0A6r78SoqVYXZIB0p/navixy-ai-assistant/reports#messages-in-the-ai-assistant-panel) in AI Assistant in Reports.

## The chart, the map, or a download doesn't appear

Reports shows one of the following messages:

| Message | What to do |
| --- | --- |
| "The chart can show up to 8 sensors. The filters match N. Select fewer sensors to see the chart." | In Sensor readings, N is the number of table rows that the filters leave. Use the **Sensors** and **Devices** filters to leave 8 rows or fewer. |
| "Failed to load the chart. Reload the page to see it." | Reload the page. |
| "There is no position to show on a map." | The trip panel or the stop panel has no coordinates to show. The GPS device sent no position for this trip or stop. |
| "Failed to load the map. Reload the page to see it." | Reload the page. |
| "The map requires WebGL2. Enable hardware acceleration in your browser." | Turn on hardware acceleration in the settings of your browser. If the message appears again, update your browser, or open Reports in another browser. |
| "Failed to create the file. Try again or reload the page." | Download the table again. If the message appears again, reload the page. |

## You can't open Reports or a report type

Reports shows one of the following messages:

| Message | What to do |
| --- | --- |
| "No access to Reports in this workspace. Ask someone who manages this workspace to enable Reports or give you access." | Ask someone who can enable products in Console to enable Reports. You also need a role that includes it. |
| "No permission for this action. Ask someone who manages roles for access." | Ask someone who manages roles for a role that gives access to this report type. |
| "No reports are available to you in this workspace." | Your roles give access to no report type in this workspace. Ask someone who manages roles for a role that gives access to Reports. |
| "This report isn't available to you in this workspace." | Your role doesn't give access to this report type, for example when you open it from a link. Ask someone who manages roles for a role that gives access to it. |
| "You can view this report but can't run it. Ask someone who manages roles for access." | Ask someone who manages roles for a role that lets you run this report type. |
| "Failed to read your permissions. Contact support." | Contact Navixy support. Trying again doesn't fix this error. |
| "Your session is incomplete. Sign in again." | Click **Sign in again**. |
| "Your session ended. Sign in again." | Click **Sign in again**. |
| "You don't have access to any workspace. Ask someone who manages roles for access." | Ask someone who manages roles to give you a role in the workspace. |
| "This workspace requires MFA. Sign out, then sign in with MFA." | Click **Sign out**, then sign in again and complete the multi-factor authentication (MFA) step. |
| "Failed to sign in. Try again later." | Wait a minute and click **Try again**. If the message appears again, contact Navixy support. |
| "Failed to load the data. Try again." | Wait a few minutes and click **Try again**. If the message appears again, contact Navixy support. |

A lock <picture><source srcset="../.gitbook/assets/icons/reports-lock-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/reports-lock.svg" alt="Locked" data-size="line"></picture> next to a report type in the Reports menu doesn't mean a problem with your role. Reports shows these report types to every user, whatever the role, because Navixy offers them as paid options. See [Report types with a lock](manage-reports.md#report-types-with-a-lock) to learn how to get them.

A report type that doesn't appear in the Reports menu isn't included in your role. See [Access to Reports](./#access-to-reports) to learn how a role gives access to report types.

A change to your roles doesn't apply immediately. To apply it sooner, sign out and sign in again. See [When a change to your access applies](../access-and-roles.md#when-a-change-to-your-access-applies).
