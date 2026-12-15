---
description: >-
  Follow your assets on a live map on your phone: find an asset, check its
  status and speed, filter the list, and show geo objects on the map.
tags:
  - reference
  - beta
---

# Tracking

The **Tracking** tab of X-GPS Mobile shows where your assets are right now on a map that automatically updates. Use it to see which are moving and which are parked. You can also find a car by its license plate or check when an asset's device last sent its position.

Tracking shows the assets of the workspace that you selected in the **Account** tab. An asset appears on the map at its primary GPS device's position, so an asset without a device has no position. To see your workspace's GPS devices in place of your assets, switch to **Devices**. That includes devices that no asset uses. See [Devices](#devices).

This page describes the **Tracking** tab, its panels, and its settings. To review an asset's earlier routes, see [Trips](trips.md). To save your filters or add a trip widget to the trip player, see [Customize Tracking](customize-tracking.md).

## Tracking tab

{% columns %}
{% column width="60%" %}
The **Tracking** tab is where you find your assets on the map and view their details and trips. It's the first tab that you see after you sign in.

Here's what you can do on this tab:

* See your assets on the map: Every asset with a position has a marker in its status color. The markers move as new positions arrive.
* Find an asset: <picture><source srcset="../.gitbook/assets/icons/list-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/list.svg" alt="Asset list" data-size="line"></picture> on the map opens your asset list, with a search field and filters.
* See the location of your GPS devices: In the asset list, tap **Devices**. The map and the list then show your GPS devices in place of your assets. See [Devices](#devices).
* Check an asset: Tap a marker or a list entry to see the asset's status and speed. Then tap **Details** for the asset's devices and readings or **Trips** for its trips.
* Change the map: <picture><source srcset="../.gitbook/assets/icons/layers-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/layers.svg" alt="Open map settings" data-size="line"></picture> on the map opens the map settings, where you select the map and show geo objects.
  {% endcolumn %}

{% column width="40%" %}
<figure><img src="../.gitbook/assets/tracking-tab.png" alt="The Tracking tab. A city map fills the screen, with colored markers that show where the assets are and what they are doing, each with the asset's name. Buttons on the map show all assets, open the map settings, zoom in and out, and open the asset list. The tab bar at the bottom has the Tracking, Business data, and Account tabs." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Map

The map fills the whole tab. It shows a marker for every asset that has a position and matches your filters. You don't need to refresh the map: the app receives new positions as the devices send them.

The map has the following buttons:

<table><thead><tr><th width="130">Button</th><th>What it does</th></tr></thead><tbody><tr><td><picture><source srcset="../.gitbook/assets/icons/zoom_out_map-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/zoom_out_map.svg" alt="Show all assets" data-size="line"></picture></td><td>Moves the map so that all your assets are visible. In the <strong>Devices</strong> view, it shows all your GPS devices.</td></tr><tr><td><picture><source srcset="../.gitbook/assets/icons/layers-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/layers.svg" alt="Open map settings" data-size="line"></picture></td><td>Opens the <a href="#map-settings">map settings</a>.</td></tr><tr><td><picture><source srcset="../.gitbook/assets/icons/add-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/add.svg" alt="Zoom in" data-size="line"></picture> <picture><source srcset="../.gitbook/assets/icons/remove-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/remove.svg" alt="Zoom out" data-size="line"></picture></td><td>Zoom in and zoom out.</td></tr><tr><td><picture><source srcset="../.gitbook/assets/icons/list-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/list.svg" alt="Asset list" data-size="line"></picture></td><td>Opens the <a href="#asset-list">asset list</a>. A dot on this button means that a filter hides some of your assets.</td></tr></tbody></table>

If the app loses connection, the map keeps the last positions that it received. The top bar shows when the app received that data. The positions update again when the connection returns. Updates also pause while the app is in the background and resume when you reopen the map.

## Asset list

{% columns %}
{% column width="60%" %}
The asset list shows your workspace's assets arranged by asset group. You can search, filter, and sort the list. To open it, tap <picture><source srcset="../.gitbook/assets/icons/list-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/list.svg" alt="Asset list" data-size="line"></picture> on the map.

The list has one section for each asset group, sorted by name. Each group's heading shows the group's color and its number of assets. An asset in several groups appears in each group. Assets without a group are shown at the end, under **No asset group**.
{% endcolumn %}

{% column width="40%" %}
<figure><img src="../.gitbook/assets/tracking-asset-list.png" alt="The asset list over the map. At the top are the Assets and Devices switch, a search field, a filter button, and a close button. Under a section heading with the number of assets, each entry shows the asset's name, its speed or a note that the position is the last known one, and its status with how long ago the position arrived." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

On a phone, the list opens over the map. On an Android tablet or another wide screen, the list is next to the map. To change the list's width, drag the divider between the list and the map.

Each entry shows:

* The asset's name and its license plate, when the asset has a license plate
* The asset's [status](#asset-statuses) and the age of its position
* The asset's speed or the GPS device's model when the asset has no speed
* A note when the position is the last known position or when the asset has no primary device

Tapping an entry centers the map on the asset and opens the [asset panel](#asset-panel). On a phone, the list closes and opens again when you tap <picture><source srcset="../.gitbook/assets/icons/close-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/close.svg" alt="Close" data-size="line"></picture> to close the asset panel. Tapping an entry of an asset without a position does nothing.

To collapse a group, tap its heading. To expand the group, tap the heading again. The app remembers the collapsed groups in each workspace until you close the app.

The search finds assets by name and by license plate. It also finds assets in a collapsed group.

## Asset statuses

Every asset has a status. Navixy sets the status from the messages of the asset's primary device. The status shows in the asset list and in the asset panel, and it sets the marker's color.

A device is considered to be online while Navixy receives its messages.

<table><thead><tr><th width="170">Status</th><th width="130">Color</th><th>Meaning</th></tr></thead><tbody><tr><td><strong>Moving</strong></td><td>Green</td><td>The device is online, and the asset is moving.</td></tr><tr><td><strong>Stopped</strong></td><td>Blue</td><td>The device is online, and the asset stands still for a short time, for example, at a traffic light or a delivery.</td></tr><tr><td><strong>Parked</strong></td><td>Blue</td><td>The device is online, and the asset stands still for a longer time.</td></tr><tr><td><strong>Online</strong></td><td>Blue-gray</td><td>The device is online, but Navixy doesn't know yet whether the asset is moving.</td></tr><tr><td><strong>Offline</strong></td><td>Gray</td><td>The device stopped sending messages.</td></tr><tr><td><strong>Never reported</strong></td><td>Gray</td><td>The device never sent a message, or the asset has no device.</td></tr></tbody></table>

Navixy uses the same rules in the app and the web interface. To learn after how many minutes a device counts as offline or parked, see [Asset statuses](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking#asset-statuses) in the Tracking documentation.

The asset's details and the **Business data** tab show the status in 2 parts with more detail:

<table><thead><tr><th width="170">Part</th><th>Values</th></tr></thead><tbody><tr><td>Connection status</td><td><strong>Online</strong>, <strong>Offline</strong>, <strong>No GPS fix</strong>, or <strong>No device</strong>. <strong>No GPS fix</strong> means that the device is online, but no message had a GPS position for 5 minutes or more. A device might have no GPS fix in a tunnel or an underground car park.</td></tr><tr><td>Motion status</td><td><strong>Moving</strong>, <strong>Stopped</strong>, <strong>Parked</strong>, or <strong>Idling</strong>. <strong>Idling</strong> means that the asset is parked and its device reports that the ignition is on.</td></tr></tbody></table>

For an offline asset, the details show the asset's last motion status and when its device sent its last message.

## Filters

The filters hide the assets that you don't need, in the list and on the map at the same time. To open the filters, tap <picture><source srcset="../.gitbook/assets/icons/filter_alt-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/filter_alt.svg" alt="Open filters" data-size="line"></picture> in the asset list's header.

By default, every checkbox is checked. Uncheck a checkbox to hide the assets with that status, type, or group. Your changes apply when you tap **Show assets**. If you close the panel without tapping it, nothing changes. <picture><source srcset="../.gitbook/assets/icons/refresh-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/refresh.svg" alt="Clear filters" data-size="line"></picture> in the panel's header checks every checkbox again and sets the sort back to A to Z. The icon is unavailable while a preset is selected.

The **Filters** panel has these sections. **Asset type** shows only when your workspace has asset types, and **Asset group** shows only when an asset belongs to a group.

<table><thead><tr><th width="170">Section</th><th>What it does</th></tr></thead><tbody><tr><td><strong>Status</strong></td><td>Shows or hides the assets with each status.</td></tr><tr><td><strong>Asset type</strong></td><td>Shows or hides each asset type's assets.</td></tr><tr><td><strong>Asset group</strong></td><td>Shows or hides each asset group's assets. An asset in several groups stays visible while at least one of its groups is checked. Assets without a group are always visible.</td></tr><tr><td><strong>Sort</strong></td><td>Sorts the list by name, from A to Z or from Z to A.</td></tr></tbody></table>

In the **Devices** view, the **Filters** panel has only **Status** and **Sort**, and its button reads **Show devices**. Presets work with assets only.

A preset saves a set of filters under a name, so that you can apply the set again with one tap. The app can also apply one preset each time it starts. The app saves presets on your phone, separately for each workspace. You don't see them on another phone. To learn how to create a preset, see [Customize Tracking](customize-tracking.md#save-filters-as-a-preset).

## Asset panel

{% columns %}
{% column width="60%" %}
The asset panel shows what one asset is doing now. It opens when you tap the asset's marker or its list entry, and the map centers on the asset.

The panel shows the asset's name, license plate, status, and speed.
{% endcolumn %}

{% column width="40%" %}
<figure><img src="../.gitbook/assets/tracking-asset-panel.png" alt="The map centered on a selected asset, whose marker is highlighted. The asset panel at the bottom shows the asset's name, its status, and its speed, with the Details, Trips, and Live buttons." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

The panel has these buttons:

<table><thead><tr><th width="170">Button</th><th>What it does</th></tr></thead><tbody><tr><td><strong>Details</strong></td><td>Opens the asset's details: its last known position, its devices with their latest readings, and its custom fields. The same information is shown in <strong>Business data</strong>. See <a href="../business-data.md#asset-details">Asset details</a>.</td></tr><tr><td><strong>Trips</strong></td><td>Opens the asset's trip list. The button is unavailable for an asset without a primary device, because Navixy builds trips from the primary device's positions. It's also unavailable until the app loads the asset's devices. See <a href="trips.md">Trips</a>.</td></tr><tr><td><strong>Live</strong></td><td>Opens the asset's current trip and follows it live. The button appears while the asset is moving or stopped and its primary device is online. See <a href="trips.md#trip-under-way">Trip under way</a>.</td></tr></tbody></table>

## Devices

The **Devices** view shows your workspace's GPS devices in place of your assets. Use it to find a GPS device that no asset uses or to check a device before you assign it to an asset.

To open the view, tap **Devices** in the asset list. To go back, tap **Assets**. The app remembers your choice for each workspace on this phone.

The device list is sorted by name. Each entry shows the device's name, its status, and the age of its position. Under the name, the entry shows the device's vendor and model, and the name of its asset. The search finds devices by name, by asset name, by vendor, and by model. The statuses are the same as for assets: see [Asset statuses](#asset-statuses).

On the map, each GPS device with a position has a marker. Tapping a marker or an entry opens the device panel with the device's name, status, and speed. A device without a position has no marker, so tapping its entry opens its details.

The device panel has these buttons:

<table><thead><tr><th width="170">Button</th><th>What it does</th></tr></thead><tbody><tr><td><strong>Details</strong></td><td>Opens the device's details: its status, the age of its position, its model, the asset that it's assigned to, and every reading that it last sent. The details also have the <strong>General</strong> and <strong>Identifiers</strong> sections of the device in <strong>Business data</strong>.</td></tr><tr><td><strong>Trips</strong></td><td>Opens the device's trip list. The button is always available, because Navixy builds a device's trips from its readings. See <a href="trips.md">Trips</a>.</td></tr><tr><td><strong>Live</strong></td><td>Opens the device's current trip and follows it live. The button appears while the device is moving or stopped and online.</td></tr></tbody></table>

If Navixy can't read a device's latest state, its entry shows the state before. **Not updated** replaces the age of its position.

## Map settings

The map settings change which map the app shows and what the map shows on it. To open the settings, tap <picture><source srcset="../.gitbook/assets/icons/layers-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/layers.svg" alt="Open map settings" data-size="line"></picture> on the map.

The panel has 2 tabs: **Base map** and **Geo objects**.

The **Base map** tab has these settings:

<table><thead><tr><th width="170">Setting</th><th>What it does</th></tr></thead><tbody><tr><td><strong>Map provider</strong></td><td>Sets the map service that the app uses. The choice depends on your phone: Android offers Google Maps and MapLibre, and iOS also offers Apple Maps.</td></tr><tr><td><strong>Map type</strong></td><td>Switches between the standard map, satellite images, and a hybrid of both. The available types depend on the map provider.</td></tr><tr><td><strong>Appearance</strong></td><td>Sets the map's light or dark look. <strong>System</strong> follows the app's color scheme, which you set in <a href="../account-and-settings.md#settings">Settings</a>.</td></tr></tbody></table>

The app saves these settings on your phone. The map previews in the **Business data** tab use the same map provider. If the map doesn't load, the app asks you to select another map provider.

## Geo objects

Geo objects are the places that matter to your fleet, such as depots, customer sites, and delivery zones. The **Geo objects** tab in the map settings lists your workspace's geo objects, and the tab's title shows their number.

Select a geo object to show its shape on the map. The map moves to show every selected geo object. **Show on map** closes the map settings. The app doesn't save the selection after you close the app.

<picture><source srcset="../.gitbook/assets/icons/info-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/info.svg" alt="Show details" data-size="line"></picture> on an entry opens the geo object's details: its type, its shape, its coordinates under **Geo data**, and its custom fields. You can't change a geo object in the app. To learn how to create geo objects, see [Geo objects](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr/geo-objects) in the Business Data Repository documentation.

At the moment, the list shows up to 500 geo objects. When your workspace has more geo objects, a notice in the list says so.

## Access to Tracking

Tracking in the app follows the same access rights as the web interface. If your workspace doesn't include Tracking, or your role doesn't give you access to Tracking, the tab says so and shows no assets. If your role doesn't give you access to geo objects, the **Geo objects** tab says so.

To learn what a role limits, see [Access to Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking#access-to-tracking) in the Tracking documentation. To get access, contact your account administrator.
