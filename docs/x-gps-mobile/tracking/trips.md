---
description: >-
  Review where an asset was and when: list its trips for a period, replay a
  trip on the map, and chart the speed or a sensor reading along the route.
tags:
  - reference
  - beta
---

# Trips

Trips in X-GPS Mobile show where an asset was and when. Use trips to check when a driver left the depot and how long the route took. You can also replay a delivery on the map or see how the speed or a temperature changed during a trip.

Navixy builds trips from the positions sent by the asset's primary GPS device. An asset without a primary device has no trips. In the **Devices** view, Navixy builds a GPS device's trips from its readings, whether or not an asset uses the device.

This page describes the trip list, the trip player, and the trip widgets. To learn how to add your own trip widget to the trip player, see [Customize Tracking](customize-tracking.md#add-a-trip-widget-to-the-trip-player).

## Trip list

The trip list shows the trips that an asset made in a period. You can open the list in 2 ways:

* In the **Tracking** tab, tap the marker or the list entry of an asset or a GPS device and then tap **Trips**.
* In the **Business data** tab, open the asset and tap **Trip history**.

The list opens with today's trips. Its header shows the device's name and the number of trips. Each trip shows its start time, its end time, its duration, and its distance in kilometers.

Here's what you can do:

* Choose another period: <picture><source srcset="../.gitbook/assets/icons/calendar_month-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/calendar_month.svg" alt="Change period" data-size="line"></picture> in the header opens the [trip period](#trip-period).
* See earlier trips: **Load 1 more day** loads the day before the period.
* Open a trip: Tap a trip to open its details: the trip's totals, its start and end, and the geo objects that it visited. **Show on map** in the details opens the [trip player](#trip-player).
* Follow the current trip: While the asset is moving or stopped, its trip under way is the first entry. The entry appears when you open the list with **Trips** in the asset panel. See [Trip under way](#trip-under-way).

If the asset made no trips in the period, the list says so. If a day has more data than the app can load, a warning says that some trips are missing.

## Trip period

The **Trip period** panel sets the dates for the trip list. To open the panel, tap <picture><source srcset="../.gitbook/assets/icons/calendar_month-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/calendar_month.svg" alt="Change period" data-size="line"></picture> in the trip list's header. The panel offers these periods:

* **Last 7 days**, which includes today
* **Yesterday**, **Last week**, and **Last month**
* **Today**, **This week**, and **This month**, which end at the current moment
* **Custom range**, for any dates that you choose in the calendar. The range includes both dates, and you can't choose a future date.

A week starts on the first weekday of your phone's region. **Apply** loads the trips for the period.

## Trip player

{% columns %}
{% column width="60%" %}
The trip player shows one trip on the map and moves a marker along the trip's track. The player opens when you tap **Show on map** in a trip's details. The map shows the track, and a panel with the player opens under the map.

<picture><source srcset="../.gitbook/assets/icons/play_arrow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/play_arrow.svg" alt="Play" data-size="line"></picture> moves the marker along the track, and the timeline lets you drag the marker to any moment in the trip. The player shows the time and the speed at that moment. It also shows the distance covered, out of the trip's total distance.
{% endcolumn %}

{% column width="40%" %}
<figure><img src="../.gitbook/assets/trips-player.png" alt="A trip's track drawn on the map, with the asset's marker at the start. The trip player under the map shows the trip's date, the device and the trip's times, the play button and the timeline, and the time, speed, and distance at the current moment. Under them are the Basic info, Full info, and Geo objects trip widgets, with Basic info open: Duration, Distance, Average speed, and Max speed." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

To change the playback speed, tap and hold the play button and select ×10, ×60, or ×300. The player starts at ×60. Each speed is a multiple of real time: at ×60, 1 second of playback covers 1 minute of the trip.

On a phone held upright, the panel has 3 sizes. To switch between the sizes, drag the panel's handle up or down:

* At the smallest size, the panel shows the timeline and the play button, and the map has the most room. The player opens at this size.
* At the middle size, the panel also shows the trip's date and one trip widget. The row of names under the timeline selects the trip widget.
* At the largest size, the panel is as tall as the screen. It shows every trip widget that isn't hidden, and **Start and end**, which shows when and where the trip started and ended.

On an Android tablet or another wide screen, the details are next to the map.

## Trip widgets

A trip widget is one block of trip data in the trip player, such as the trip's totals or a chart. The app has 3 built-in trip widgets, and you can add your own trip widgets, which are charts.

<table><thead><tr><th width="170">Trip widget</th><th>What it shows</th></tr></thead><tbody><tr><td><strong>Basic info</strong></td><td>The trip's <strong>Duration</strong>, <strong>Distance</strong>, <strong>Average speed</strong>, and <strong>Max speed</strong>. For a trip under way, <strong>Average speed</strong> shows a dash.</td></tr><tr><td><strong>Full info</strong></td><td>The message sent by the device at the moment that the player shows. The trip widget lists the time, the coordinates, the speed, the altitude, the heading, and the number of satellites. It also lists the quality of the position under <strong>Position fix</strong>, the time's source, and why the device sent the message under <strong>Reason</strong>. The device's own readings follow, each under the code that the device reports, such as <strong>battery_level</strong>.</td></tr><tr><td><strong>Geo objects</strong></td><td>Your workspace's geo objects that the trip passed through. To show a geo object over the trip, tap <picture><source srcset="../.gitbook/assets/icons/visibility-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/visibility.svg" alt="Show on map" data-size="line"></picture> next to it.</td></tr><tr><td>Your own trip widget</td><td>A chart of how one value changed during the trip, such as the speed, the altitude, or a device reading.</td></tr></tbody></table>

{% columns %}
{% column width="60%" %}
<picture><source srcset="../.gitbook/assets/icons/settings-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/settings.svg" alt="Open trip widgets" data-size="line"></picture> in the trip player opens the **Trip widgets** panel. The button shows at the player's middle size and at its largest size. In this panel, you put the trip widgets in order and decide where each trip widget shows:

* The trip widgets under **Shown in the trip player (up to 4)** show in the trip player, and the player's row of names offers them.
* The trip widgets under **Full screen only** show only at the player's largest size and next to the map.
* The trip widgets under **Hidden** aren't shown. At least one trip widget always stays visible.
{% endcolumn %}

{% column width="40%" %}
<figure><img src="../.gitbook/assets/trips-widgets.png" alt="The Trip widgets panel. Under Shown in the trip player, it lists the Basic info, Full info, and Geo objects trip widgets, each with a drag handle, followed by the Full screen only and Hidden lines. Under them are the Add trip widget button, the Save for options for the workspace, the asset type, and the asset, and the Save button." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

You can move the 3 built-in trip widgets, but you can't change or delete them. You can change and delete your own trip widgets.

**Save for** sets which assets get your layout:

<table><thead><tr><th width="170">Option</th><th>The layout applies to</th></tr></thead><tbody><tr><td><strong>Workspace</strong></td><td>Every asset in the workspace.</td></tr><tr><td><strong>Asset type</strong></td><td>Every asset of this asset's type.</td></tr><tr><td><strong>Asset</strong></td><td>This asset only.</td></tr></tbody></table>

Only **Workspace** is available for a GPS device's trip. It stays selected because a device has no asset or asset type.

When layouts are saved at several levels, the most specific layout applies. A trip shows its asset's layout. If the asset has no layout, the trip shows the asset type's layout, and then the workspace's layout. If you clear every option, your changes apply to this asset until you close the app.

The app saves the layouts on your phone. You don't see them on another phone.

## Trip under way

A trip under way is the trip that an asset is making now. You can follow the trip live: the track on the map gets longer as the device sends new positions.

You can open a trip under way in 2 ways:

* Tap **Live** in the asset panel or the device panel. The button appears while the asset or the device is moving or stopped and the device is online.
* Tap the first entry in the trip list, which is marked as under way.

The player stays at the trip's live end and marks it as **LIVE**. When you drag the timeline back to an earlier moment, a **LIVE** button returns the player to the present.

The app searches for the trip's start in the last 24 hours. For a trip that began earlier, the player shows the last 24 hours and says that the trip is longer.

## Limits

The app loads a limited amount of data for one trip and for one day:

* When a trip has more messages than the app can load, a warning says that the last messages are missing.
* The **Geo objects** trip widget checks the geo objects that the app loaded for your workspace. When the workspace has more geo objects, the trip widget says how many it checked.

Distances are in kilometers, and speeds are in kilometers per hour. At the moment, the app has no setting for miles.

## Access to trips

Trips require Tracking in your workspace and a role that gives you access to Tracking. Without either, the trip list says what is missing. If your workspace doesn't include Tracking, ask someone who can enable products in Console. If your role doesn't include it, ask someone who manages roles.
