---
description: >-
  The panels of the Live status dashboard: connection and asset status of
  your assets, speed over 24 hours, geofences, and the latest data per asset.
tags:
  - reference
  - beta
---

# Live status

**Live status** shows the current state of every asset in your workspace that has a GPS device. Use it during a shift to see which assets report, which of them move, and which stopped reporting. It's the first dashboard in [Dashboards](./).

<figure><img src="../.gitbook/assets/dashboards-live-status.png" alt="The Live status dashboard for a fleet of 29 assets. The numbers at the top show 29 assets in total, 28 online, 0 offline, and 1 that has never reported. Below them, a donut chart shows the same split, next to a table of the assets that haven't reported the longest, with the time of their last message."><figcaption>Live status for a fleet of 29 assets, 28 of them online</figcaption></figure>

Here's what you can do:

* Check how many assets report right now, in [Connection status](#connection-status).
* See which assets move, stand, or idle, in [Asset status](#asset-status).
* Find the assets that stopped reporting, in [Assets that stopped reporting](#assets-that-stopped-reporting).
* Compare the fleet's speed over the last 24 hours, in [Speed over the last 24 hours](#speed-over-the-last-24-hours).
* See which assets are inside each geo object, in [Geo objects](#geo-objects).
* Look up one asset's latest data, in [Fleet details](#fleet-details).

## Connection status

The connection status shows whether an asset's GPS device sends messages. When an asset has several GPS devices, its connection status comes from the device that sent a message last. Navixy sets the status from the time when it received the last message:

| Status on the dashboard | Meaning |
| --- | --- |
| **Online** | Navixy received a message in the last 10 minutes. |
| **Offline** | Navixy received the last message 10 minutes ago or earlier. |
| **Never reported** | Navixy hasn't received any message from the asset's GPS devices yet. |

The next message makes the asset **Online** again. Navixy uses the time when it received the message, not the time on the device's clock, so a device whose clock is ahead doesn't stay **Online** longer.

The map in [Tracking](../tracking/) uses the same rule and shows a device as offline after 10 minutes without a message.

These panels show the connection status:

* **Total assets:** The number of assets that have a GPS device and that your roles let you see.
* **Online**, **Offline**, and **Never reported:** The number of assets with each status.
* **Connection status:** The same three groups as a donut chart, with their shares of the fleet.

Each asset has exactly one status, so the three numbers add up to **Total assets**. An asset without a GPS device isn't counted on this dashboard.

## Asset status

The asset status shows whether an asset is driving or standing. Navixy sets it from the latest position that the asset's GPS devices sent. When an asset has several devices, the device with the newest position decides the status:

| Status on the dashboard | Meaning |
| --- | --- |
| **Moving** | The speed is at or above the device's moving threshold, 3 km/h by default. |
| **Idling** | The ignition is on, but the asset is stopped or parked. |
| **Stopped** | The asset has stood still for less than the device's parking time, for example at a traffic light. |
| **Parked** | The asset has stood still for the device's parking time or longer, 5 minutes by default. An asset that has no position yet is also **Parked**. So is an asset whose device with the newest position has sent no message for 10 minutes while another device of the asset still reports. |
| **Offline** | Navixy received the last message 10 minutes ago or earlier, or the asset has sent no message yet. These are the assets that are **Offline** or **Never reported** in [Connection status](#connection-status). |

A message without a position, such as a sensor reading, doesn't change the asset status. The asset status also doesn't change while no message arrives: an asset that stopped and then went silent stays **Stopped** and doesn't become **Parked**. After 10 minutes without a message, the asset status is **Offline**.

**Parked** on this dashboard is what [Trips](trips.md) calls a stop between two trips. **Stopped** is a short halt inside a trip. **Idling** needs the ignition to be on, the same rule that **Top 10 assets by idling time** on Trips uses.

**Assets by status** shows the number of assets with each status as a bar chart. **Asset status** shows the same numbers as a donut chart. If you need only one of them, hide the other, as described in [Dashboard tools](dashboard-tools.md).

## Assets that stopped reporting

**Top 10 assets by offline time** lists the 10 assets whose last message is the oldest. **Last message** shows the time of that message. It helps you find a device that lost power or connection. An asset whose device has never sent a message comes first.

The usual reasons why a device goes silent are on the device side:

* The device's battery is dead or disconnected.
* The vehicle is in a place with poor mobile coverage, such as an underground car park.
* The SIM card's data allowance is used up.
* The device was removed or retired, but it's still assigned to the asset in Navixy. Check the asset's devices.

## Speed over the last 24 hours

Two panels show speed over the last 24 hours:

* **Average and maximum speed:** A line chart with one point per hour. One line is the fleet's average speed in that hour. The other line is the highest speed that any asset reached in that hour.
* **Top 10 assets by speed:** The 10 assets with the highest speed in the last 24 hours. The panel leaves out assets that didn't move.

Both panels leave out speeds above 300 km/h, because such a speed comes from a GPS error. A lower speed that is still implausibly high can also come from a GPS error. To find the assets that have many positions with poor accuracy, see [GPS accuracy](conditions.md#gps-accuracy) on the Fleet health dashboard.

The average line in **Average and maximum speed** leaves out speeds below 3 km/h. So assets that stand don't lower the average, and an hour in which no asset drove has no average.

## Geo objects

**Geo objects** lists every geo object, such as a geofence, that has assets inside it, with the number of assets and their names. The geo object that has the most assets comes first. Navixy updates the list with each message, so the panel shows a change when the dashboard reloads. The geo objects come from [Business Data Repository](../bdr/geo-objects/). A geo object without a name appears as `#` and its ID. The panel shows up to 1,000 geo objects.

## Fleet details

**Fleet details** shows each asset's latest data, one row per asset, with the most recent message first. It lists up to 1,000 assets that have a GPS device.

| Column | What it shows |
| --- | --- |
| **Asset** | The asset's name. An asset without a name appears as its ID. |
| **Last message** | The time of the last message. |
| **Offline for** | How long ago an **Offline** asset sent its last message: "10+ minutes", "24+ hours", "3+ days", "7+ days", "14+ days", or "30+ days". It shows "—" for an asset that is **Online** or **Never reported**. |
| **Last connection status** | The latest connection status of the asset, with the same values as in [Connection status](#connection-status). |
| **Last motion status** | The last known asset status of the asset: **Moving**, **Idling**, **Stopped**, or **Parked**, as in [Asset status](#asset-status). An **Offline** asset keeps the asset status of its last position. An asset without a position shows **Unknown**. |
| **Speed**, **Altitude**, **Heading** | The speed, the height above sea level, and the direction of travel from the latest position. The heading appears as a compass arrow and direction, such as "↗ NE". A speed above 300 km/h shows "—". |
| **HDOP** | GPS accuracy of the latest position. HDOP (horizontal dilution of precision) is a number that the GPS device reports: the lower it is, the more accurate the position. |
| **Latitude**, **Longitude** | The latest position. |
| **Current geo object** | The geo objects that the asset is inside. |

The **Offline for** column counts from the last message, so "24+ hours" appears 24 hours after the last message. An asset that has been silent for a few hours shows "10+ minutes".

The **Address** and **Satellites** columns always show "—". To choose which columns you see, use **Columns** in the panel header.

## See also

* [Trips](trips.md): Learn how the fleet was used in a period that you choose.
* [Fleet health](conditions.md): Learn which devices report poor GPS accuracy or falling voltage.
* [AI Assistant in Dashboards](https://app.gitbook.com/s/QZR0A6r78SoqVYXZIB0p/navixy-ai-assistant/dashboards): Learn how to ask questions about the Live status dashboard.
* [Dashboard tools](dashboard-tools.md): Learn how to hide panels, choose columns, and export a panel's data.
