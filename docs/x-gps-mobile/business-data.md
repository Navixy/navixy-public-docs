---
description: >-
  Check your fleet's assets, GPS devices, geo objects, and schedules on your
  phone: an asset's device and latest readings, or a depot's opening hours.
tags:
  - reference
  - beta
---

# Business data

On the road, you might need information about your fleet, not just a geoposition. For example, you can check which GPS device is assigned to your van, what your trailer's sensors last reported, or when a depot is open. The **Business data** tab of X-GPS Mobile lists your workspace's assets, GPS devices, geo objects, and schedules, each complete with details.

This page describes the **Business data** tab and the details that it shows. To follow your assets on the map, see [Tracking](tracking/README.md).

The **Business data** tab is dedicated to viewing. To create or change assets, geo objects, and schedules, use [Business Data Repository](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr) in the Navixy web interface.

## Business data tab

{% columns %}
{% column width="60%" %}
The **Business data** tab is where you find an asset, device, geo object, or schedule and see its details. To open the tab, tap **Business data** in the tab bar.

Here's what you can do on this screen:

* Switch between lists: **Assets**, **Devices**, **Geo objects**, and **Schedules** each open one list.
* Find an asset: In the **Assets** list, <picture><source srcset=".gitbook/assets/icons/search-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/search.svg" alt="Open search" data-size="line"></picture> and <picture><source srcset=".gitbook/assets/icons/filter_list-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/filter_list.svg" alt="Open filters" data-size="line"></picture> in the tab's header limit the list to the assets that you need.
* Open the details: Tap an entry to see its details.
* Get the latest data: Pull down a list to reload it.
  {% endcolumn %}

{% column width="40%" %}
<figure><img src=".gitbook/assets/business-data-assets.png" alt="The Business data tab with the Assets list open. The header shows the number of assets, with a search button and a filter button. Under the Assets, Devices, Geo objects, and Schedules buttons, a section heading shows an asset group's name and its number of assets. Each entry shows the asset's name and type, its connection and motion status, its speed while it moves, and its device's model." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

A list shows up to 2,000 assets, 1,000 devices, 500 geo objects, or 1,000 schedules. When your workspace has more items, a notice above the list says how many items the list shows.

## Assets

The **Assets** list shows your workspace's assets, such as vehicles, people, and containers. The app shows how many assets match your search and filters.

The list has one section for each asset group, sorted by name. Each group's heading shows its number of assets. An asset in several groups appears in each group. Assets without a group are shown at the end, under **No asset group**.

Each entry contains the asset's name, asset type, status, and primary GPS device's model. The status combines connection status and motion status, for example, online and moving. While the asset is moving, the entry also shows its speed. To learn what each status means, see [Asset statuses](tracking/README.md#asset-statuses).

You can narrow down the list in 2 ways:

* Search to find assets by name.
* Filter to show only the assets with the values selected under **Connection status**, **Motion status**, **Asset type**, and **Asset group**. An asset is shown when it has at least one match in every section where you selected values. For example, select **Moving** and **Idling** under **Motion status**, and select one asset type under **Asset type**. The list shows the assets of that type that are moving or idling. The filters apply when you tap **Show assets**. When you filter by asset group, the list shows only the sections of the selected groups.

## Asset details

{% columns %}
{% column width="60%" %}
The asset's details show the asset's last position, its devices, and device readings. The details open when you tap an asset in the **Assets** list. They also open from **Details** in the **Tracking** tab's asset panel.

The details have these sections, in this order:
{% endcolumn %}

{% column width="40%" %}
<figure><img src=".gitbook/assets/business-data-asset-details.png" alt="An asset's details in Business data. The Last known position section shows a map preview with the asset's position, the coordinates, the motion status and speed, the time of the last message, and the Trip history link. The General section starts under it, with the asset's type, its primary device, the number of assigned devices, and its connection status." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

<table><thead><tr><th width="210">Section</th><th>Contains</th></tr></thead><tbody><tr><td><strong>Last known position</strong></td><td>A map with the asset's last position, the coordinates, the motion status with the speed, and the last message's time. <strong>Trip history</strong> opens the asset's trips in the <strong>Tracking</strong> tab: see <a href="tracking/trips.md">Trips</a>. If the <strong>Tracking</strong> tab shows <strong>Devices</strong>, it switches back to <strong>Assets</strong>. For an asset without a primary device, <strong>Trip history</strong> is unavailable, and the row says why.</td></tr><tr><td><strong>General</strong></td><td>The asset's type, its primary device, the number of devices assigned to the asset, its connection status, and its asset groups.</td></tr><tr><td><strong>Telemetry by device</strong></td><td>One entry for each device assigned to the asset. The entry shows when the device was last active, its status, type, model, and latest readings. Each reading is listed under the code that the device reports, such as <strong>battery_level</strong>, and a code can end with a channel number, such as <strong>avl_io#16</strong>. At the moment, the app has no titles for readings, so a name can differ from the name in the web interface. An on-or-off reading shows yes or no. Tapping an entry opens the device details.</td></tr><tr><td><strong>Custom fields</strong></td><td>The asset's custom field values, when the asset has any. Custom fields are the properties that your company added to the asset type, such as a license plate or an inspection date. Tapping a value that refers to another asset, a geo object, or a schedule opens that item.</td></tr></tbody></table>

The readings reload every minute while the details are open. To reload all the details immediately, pull down the screen.

The readings come from Tracking. If your workspace doesn't include Tracking, **Telemetry by device** lists the devices without their readings.

## Devices

The **Devices** list shows your workspace's GPS devices by name, each with its model. The app shows the number of listed devices.

Tapping a device opens its details. The details consist of 3 sections:

<table><thead><tr><th width="210">Section</th><th>Content</th></tr></thead><tbody><tr><td><strong>General</strong></td><td>The device's type, model, and status. The section also shows the inventory when the device belongs to an inventory.</td></tr><tr><td><strong>Identifiers</strong></td><td>The numbers that identify the device, such as its IMEI, serial number, or MAC address.</td></tr><tr><td><strong>Asset</strong></td><td>The asset that the device is assigned to. Tapping the asset opens its details.</td></tr></tbody></table>

To learn how to activate and manage devices, see [Device management](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/device-management) in the Navixy platform documentation.

## Geo objects

The **Geo objects** list shows the places that matter to your fleet, such as depots, customer sites, and delivery zones. Each entry shows the geo object's name and type. An icon shows its shape, such as a point, a line, or a polygon.

Tapping a geo object opens it on its own map, which you can move and zoom.

<picture><source srcset=".gitbook/assets/icons/info-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/info.svg" alt="Details" data-size="line"></picture> then shows the geo object's type and shape, its coordinates under **Geo data**, and its custom fields. **Geo data** shows the coordinates as text in the GeoJSON format, for reference: you can't change them in the app. For a long shape, it shows the first 200 positions and the number of remaining positions. **Show on map** returns to the map.

To show geo objects on the map together with your assets, see [Geo objects](tracking/README.md#geo-objects) on the Tracking page.

## Schedules

The **Schedules** list shows your workspace's schedules, such as a depot's opening hours or a team's shift. Each entry shows the schedule's name and a summary of its time slots. A schedule that is turned off is marked **Disabled**.

Tapping a schedule opens its details.

A schedule's details show:

* Whether the schedule is **Enabled** or **Disabled**.
* The schedule's **Timezone** and **Description**.
* **Assets on this schedule**: The number of assets that the schedule is assigned to.
* **Time slots**: Each time slot's start, its time of day, and how often it repeats, with the dates that the schedule skips or adds.
* **Schedule data**: The schedule in the form stored by Navixy, for reference.

To learn how schedules and time slots work, see [Schedules](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr/schedules) in the Business Data Repository documentation.

## Access to business data

You can only see the assets, devices, geo objects, and schedules that you can access in the web interface. If your role doesn't give you access to something, you'll get a notice about that. To receive access, contact your [account administrator](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/access-and-roles/who-manages-your-workspace).
