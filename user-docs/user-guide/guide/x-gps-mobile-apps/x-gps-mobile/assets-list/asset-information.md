---
description: >-
  View detailed information for a tracked asset in X-GPS Mobile: map location,
  trip and event history, linked GPS device, tags, reminders, and custom fields.
tags:
  - legacy
---

# Asset information

{% include "../../../../.gitbook/includes/legacy-note.md" %}

The asset information screen in the **Tracking** section displays detailed information about the asset, including its location on the map, trip and event history, reminders, linked units, assigned GPS device, tags, and other data. It also allows you to quickly create a [geo link](../geo-links-in-x-gps-mobile.md) for this asset.

{% columns %}
{% column %}
<figure><img src="../../../../.gitbook/assets/image (19).png" alt="Vehicle information screen in X-GPS Mobile, Tracking section"><figcaption><p>Vehicle information</p></figcaption></figure>
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/image (24).png" alt="Staff member information screen in X-GPS Mobile, Tracking section"><figcaption><p>Staff information</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Map

{% columns %}
{% column %}
By default, the map appears at the top of the information screen. Tap and hold the address to copy it, or tap the image to switch to fullscreen view. The map automatically follows the asset’s route if it’s moving. You can also zoom in and out and center the map on your own GPS coordinates.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/image (9) (1) (1).png" alt="Fullscreen map"><figcaption><p>Fullscreen map</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Tap <img src="../../../../.gitbook/assets/72b55e8f-c207-46df-bb7b-df4900c1db13" alt="icon5.png" data-size="line"> to display the map options menu, where you can select places, geofences, and map type.

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top"><img src="../../../../.gitbook/assets/image (4) (2).png" alt="Places" data-size="original"></td><td valign="top"><img src="../../../../.gitbook/assets/image (5) (2).png" alt="Geofences" data-size="original"></td><td valign="top"><img src="../../../../.gitbook/assets/image (6) (2).png" alt="Map types" data-size="original"></td></tr></tbody></table>

### Trips

Tap **Trips** to display the list of trips taken by your asset. Tap any trip to view its details, including any visited POIs and geofences. You can also view the route of one or several trips on the map in fullscreen.

<table data-header-hidden><thead><tr><th valign="top"></th><th></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top"><img src="../../../../.gitbook/assets/image (10) (1) (1).png" alt="" data-size="original"></td><td><img src="../../../../.gitbook/assets/image (11) (1) (1).png" alt="Trip information" data-size="original"></td><td valign="top"><img src="../../../../.gitbook/assets/image (12) (1).png" alt="Trip route" data-size="original"></td></tr></tbody></table>

To filter the display of trips, such as by time period and other parameters, tap <img src="../../../../.gitbook/assets/image-20250328-095604.png" alt="Settings" data-size="line"> and open the **Date range and settings**:

<figure><img src="../../../../.gitbook/assets/image-20250328-095700.png" alt="Date range and settings" width="151"><figcaption><p>Date range and settings</p></figcaption></figure>

### Events

Tap **Events** to view the asset’s event history, such as leaving or entering a geofence, going idle, speeding, completing tasks, crashing, deviating from the route, arriving at a checkpoint, and more.

The menu below the asset’s name shows your current filters, all of which can be configured: time period, specific vehicles or staff, and event types. The **Unread** filter will display only unread notifications, while **Emergency** will narrow down your search to urgent events.

Tap an event to display its details. You can also tap the map on top of the screen to view it in fullscreen. The <img src="../../../../.gitbook/assets/72b55e8f-c207-46df-bb7b-df4900c1db13" alt="icon5.png" data-size="line"> button allows switching between different maps.

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top"><img src="../../../../.gitbook/assets/image (20).png" alt="Events list" data-size="original"></td><td valign="top"><img src="../../../../.gitbook/assets/image (17).png" alt="Event information" data-size="original"></td><td valign="top"><img src="../../../../.gitbook/assets/image (18).png" alt="Event map" data-size="original"></td></tr></tbody></table>

### Reminders

{% columns %}
{% column %}
The **Reminders** button is only displayed when there are pending issues, such as an expiring or expired driver's license or vehicle insurance. Tap it to learn more about the issue.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/image (13) (1).png" alt="Reminders"><figcaption><p>Reminders</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Sensors

{% columns %}
{% column %}
Tap the **Sensors** button to see the readings provided by the asset’s GPS device or devices, including engine hours, fuel level, temperature, and custom inputs and outputs.

Outputs let you control the equipment connected to the GPS device, for example to immobilize the vehicle. With a common installation, an immobilized vehicle can't start again after it stops and the ignition is off. What happens depends on the equipment and its installation, so switch outputs with caution. To send a command, tap <img src="../../../../.gitbook/assets/image-20250508-093253.png" alt="image-20250508-093253.png" data-size="line"> and choose **Send** in the confirmation prompt.

Vehicle sensors are configured in the Navixy web platform. To learn about them, see [Vehicle sensors](../../../devices-and-settings/vehicle-sensors/).
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/image (15) (1).png" alt="Sensors"><figcaption><p>Sensors</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Linked units

{% columns %}
{% column %}
Tap the name or label in the **Linked units** entry to access the information screen of the unit linked to the asset, such as the driver or the driven vehicle.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/image-20250508-095906.png" alt="Linked units"><figcaption><p>Linked units</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### GPS device

{% columns %}
{% column %}
Tap the device label in the **GPS Data** entry to display its details, including the ID, model, connection and movement status, location, speed, commands, and other technical data.

[Commands](../../../devices-and-settings/object-management/commands.md) are actions saved for the device. A device command sends an instruction to the GPS device, for example to restart it. A software command sends a request to another service, for example a message to a team chat. To send a command, tap the send button next to it. You can add or change commands only in the [Devices and settings](../../../devices-and-settings/) module of the Navixy web platform.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/image (52).png" alt=""><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}
