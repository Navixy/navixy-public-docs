---
description: >-
  How to save your asset filters as a preset and how to add a trip widget with a chart of the
  speed or a sensor reading to the trip player in X-GPS Mobile.
tags:
  - how-to
  - beta
---

# Customize Tracking

In the **Tracking** tab of X-GPS Mobile, you can save the filters that you use often and add trip widgets to the trip player. The app saves both on your phone, so you set them up once on each phone.

## Save filters as a preset

A preset saves a set of filters under a name, such as one depot's online trucks. You then apply the preset with one tap, or the app applies it each time it starts. Presets work with assets only. If the asset list shows **Devices**, tap **Assets** first.

To create a preset, follow these steps:

1. In the **Tracking** tab, open the asset list.
2. Tap <picture><source srcset="../.gitbook/assets/icons/filter_alt-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/filter_alt.svg" alt="Open filters" data-size="line"></picture> in the list's header.
3. If a preset is selected, tap the preset to clear it.
4. Under **Status**, **Asset type**, and **Asset group**, uncheck the checkboxes for the assets to hide.
5. Tap **Save as preset**.
6. Enter a name in **Preset name**.
7. To apply this preset each time the app starts, turn on **Apply at launch**. Only one preset can have this setting.
8. Tap **Save**.

The app applies the new preset immediately and closes the panel. The preset now appears under **Presets** in the **Filters** panel. The preset applied at launch has <picture><source srcset="../.gitbook/assets/icons/star-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/star.svg" alt="Default" data-size="line"></picture>.

To apply a preset later, open the **Filters** panel, tap the preset under **Presets**, and tap **Show assets**. While a preset is selected, you can't change the checkboxes. To filter manually again, tap the preset once more.

To rename a preset, change its filters, or delete it, select the preset under **Presets** and tap **Edit**.

## Add a trip widget to the trip player

A trip widget that you add is a chart. It shows how one value changed during a trip, such as the speed on a route or the temperature in a refrigerated trailer. You select the value from the values that the asset's GPS device reports.

The trip widget form lists the values in 2 groups. **Position** lists the speed, the altitude, the heading, and the number of satellites. **Device** lists the GPS device's readings that are numbers or on-or-off values, each under the code that the device reports, such as **battery_level**. Next to each value, the form shows the value at the moment that the player shows. The app always draws an on-or-off value, such as ignition, as steps.

Before you start, open one of the asset's trips in the trip player: see [Trip player](trips.md#trip-player). The trip widgets button shows when the player is larger than its smallest size, so drag the player's handle up once.

To add a trip widget, follow these steps:

1. In the trip player, tap <picture><source srcset="../.gitbook/assets/icons/settings-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/settings.svg" alt="Open trip widgets" data-size="line"></picture>. The **Trip widgets** panel opens.
2. Tap **Add trip widget**.
3. To name the trip widget yourself, enter the name in **Name**. Otherwise, the trip widget gets the value's name.
4. Under **Chart type**, select how the app draws the chart.
5. Select the value for the trip widget.
6. Tap **Add trip widget**. The trip widget is now in the list.
7. Use <picture><source srcset="../.gitbook/assets/icons/drag_handle-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/drag_handle.svg" alt="Drag handle" data-size="line"></picture> to drag the trip widget under **Shown in the trip player (up to 4)**. The trip player then shows it.
8. Under **Save for**, select who gets this layout: the workspace, this asset type, or this asset.
9. Tap **Save**.

The trip widget now shows in the trip player for every trip of the selected assets. If a trip's messages don't include the value, the trip widget says so.

To change or delete a trip widget that you added, open the **Trip widgets** panel and tap the trip widget.
