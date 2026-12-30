---
description: >-
  Try Navixy without a GPS device: create an emulator, a virtual device that
  drives a city route and sends data, for example, to test a notification rule.
tags:
  - guide
  - beta
---

# Emulators

An emulator is a virtual device. It drives along a route in a city and sends its position and sensor values, as a GPS device in a vehicle does. For example, you can show Navixy to a customer before any device is installed, or check that a speeding rule sends a notification.

This guide is for anyone who tests Navixy, trains colleagues, or prepares a demo. By the end, you will have an emulator that sends data to your workspace, and you will know where to see this data.

**Before you start**, make sure that you have a role that lets you create devices, as described in [Access to Devices](README.md#access-to-devices). An emulator needs no GPS device, SIM card, IMEI, or APN.

## What you can test with an emulator

Navixy processes an emulator's data like the data of any other device. The table shows what to set for common tests:

| What you want to test | What to set in the emulator |
| --- | --- |
| Live position and status in [Tracking](../tracking/README.md) | Keep the default values. |
| A speeding rule in [Rules and notifications](../rules-and-notifications/README.md) | Set the **Max** value of `speed` above the limit in your rule, for example, to 120. |
| A rule for an input, such as a door sensor or a panic button | Set **Time on, %** of the input, for example, `din1`, to the share of time that you need. |
| A rule for a low battery | Set the **Min** value of `battery_level` or `board_voltage` below the limit in your rule. |
| A flow in [IoT Logic](../iot-logic/README.md) | Select a model that has the parameters that your flow reads. |

## Create an emulator

You select a device model, a city, and the values that the emulator sends. To create an emulator, follow these steps:

{% stepper %}
{% step %}
### Start creating the emulator

1. Go to **Devices**.
2. Point to **Create device**, and then click **Emulator**.
   The **Create device** page opens on the **Model** step.

If the workspace has no devices yet, the **Device list** shows a **Create device** button with the same menu.

You can also create an emulator from the asset that it will belong to. Select **Emulator** on the **Setup** step, as described in [Start from an asset](activate-device.md#start-from-an-asset).
{% endstep %}

{% step %}
### Select the model

1. In the search field, enter the model name or the vendor name.
2. Open the vendor group and select the model.
3. Click **Next**.

You can select any model in the list. The model decides which parameters the emulator can send. To test Navixy for a customer, select the model that the customer will install.
{% endstep %}

{% step %}
### Name the emulator and choose the route

1. Optional: in **Name (optional)**, change the name.
   The field starts with the word "Emulator", the vendor, and the model, for example, `Emulator Teltonika FMB920`. The name can have up to 255 characters. If you clear the field, Navixy names the emulator after its model and generated identifier.
2. In **Route**, select the city where the emulator drives.

Keep the word "Emulator" in the name. The **Device list** doesn't mark emulators, so the name is how your colleagues tell an emulator from a GPS device.

The list has cities on several continents, such as Berlin, Dubai, New York, São Paulo, Singapore, and Sydney. Several emulators can use the same route. They usually start at different places on it.
{% endstep %}

{% step %}
### Set the parameters

Optional: under **Parameters**, change the values that the emulator sends. See [Parameters](#parameters) for what each group means.

You can't change these values in **Devices** later, so set the values that your test needs now.

<figure><img src="../.gitbook/assets/device-management-emulator-details.png" alt="The Details step of the Create device page with the Emulator setup, for the Teltonika FMB920 model. The Name (optional) field has the default name Emulator Teltonika FMB920, and the Route field has Berlin, Germany. Under Parameters, the Ranges group has a Min and a Max field for each parameter, with the default values."><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Create the emulator

Click **Create**. Navixy shows "Device created. The emulator will start sending data in a few seconds." The device page opens and shows **Awaiting connection** next to the name.

When the first data arrives, the page shows **Device connected**, and **Last activity** shows the time of the data.

<figure><img src="../.gitbook/assets/device-management-emulator-connected.png" alt="The device page of the emulator Emulator Teltonika FMB920 after its first data arrived. The details show the model, the generated device identifier, no phone number, and Just now as the last activity. A green Device connected panel says that the device is connected and sending data. Connection progress shows three completed steps: Registered, Configured with the text Emulator started in Berlin, Germany, and Connected."><figcaption></figcaption></figure>

If you started from an asset, the panel closes instead, and the asset's **Device** field shows the emulator. If the field already had a device, the emulator replaces it. Click **Save** to save the asset.
{% endstep %}
{% endstepper %}

## Parameters

A parameter is a value that the emulator sends with its position, such as the battery level. Each parameter has the name that IoT Logic shows for it. The form shows the parameters of the model that you selected, in up to 3 groups:

* **Ranges**: in **Min** and **Max**, enter the lowest and the highest value. The value moves gradually between them and back, in cycles of a few minutes. The values have as many decimal places as **Min** and **Max**. To send a value that never changes, enter the same number in both fields.
* **Inputs and outputs**: in **Time on, %**, enter the share of time that the parameter is on, from 0 to 100. It turns on and off in cycles of a few minutes. The group also has other parameters that are either on or off, such as `ignition`.
* **Starting values**: in **Value**, enter the value that the parameter has when the emulator starts. The mileage then grows as the emulator drives.

Most parameters don't depend on each other. For example, `ignition` can be off while the emulator drives.

The table shows the usual default values of common parameters:

| Parameter                        | Group                  | Default                                                                    |
| -------------------------------- | ---------------------- | -------------------------------------------------------------------------- |
| `speed`, km/h                    | **Ranges**             | 0 to 60                                                                    |
| `altitude`                       | **Ranges**             | 0 to 150                                                                   |
| `satellites`                     | **Ranges**             | 6 to 14                                                                    |
| `gsm_signal_level`               | **Ranges**             | -89 to -51                                                                 |
| `board_voltage`                  | **Ranges**             | 12 to 14.4, or 12,000 to 14,400 for Queclink models, which send millivolts |
| `battery_level`, %               | **Ranges**             | 20 to 100                                                                  |
| `din1`, `din2`, `dout1`, `dout2` | **Inputs and outputs** | 50                                                                         |
| `hw_mileage`, km                 | **Starting values**    | 12,000                                                                     |

The form has no text parameters, such as a vehicle identification number (VIN) or a driver's key. An emulator that you create in **Devices** doesn't send them.

### If the form doesn't accept a value

The form checks each row when you leave it:

* "Enter a value" or "Enter the minimum and the maximum": a field of the row is empty.
* "Enter a number": a field has something other than a number.
* "The minimum can't be greater than the maximum": the **Min** value is greater than the **Max** value.
* "Enter a value between 0 and 100": the **Time on, %** value is out of range.

Navixy checks the values again when you click **Create**. The accepted values depend on the parameter and on the model. For example, `satellites` accepts whole numbers from 0 to 255, and `speed` accepts 0 to 6553.5. If a value isn't accepted, the form shows "The platform didn't accept the parameter values. Check them and try again." and marks the row.

If the routes don't load, the form shows "Failed to load routes." If the parameters don't load, it shows "Failed to load emulator parameters." Click **Try again**. You can't create the emulator until both load.

## See the emulator's data

An emulator sends a message every 10 seconds and at each turn of the route. When it reaches the end of the route, it starts the route again.

You can see the data in these places:

* **Devices**: **Last activity** in the **Device list** shows when the last message arrived.
* **Tracking**: the emulator moves on the map. To see it without an asset, open the list of devices, as described in [Find a GPS device on the map](../tracking/track-assets.md#find-a-gps-device-on-the-map).
* **IoT Logic**: select the emulator in a **Data Source** node, as you select any other device. [Data Stream Analyzer](../iot-logic/monitoring.md) then shows its messages.

To see the emulator in the list of assets, and to use it in rules, reports, and dashboards, assign it to an asset. See [Assign a device to an asset](../bdr/assets/manage-assets.md#assign-a-device-to-an-asset).

{% hint style="info" %}
**Trips appear in Reports and Dashboards about a day later.** Both show a trip only after it ends, and a trip ends when the asset stands still for 5 minutes. An emulator slows down but doesn't park, so its trip continues until Navixy splits it at 24 hours. The first trip appears about 24 to 28 hours after the emulator starts to drive. Tracking shows the track immediately.
{% endhint %}

## Change, stop, or delete an emulator

In **Devices**, you can rename an emulator and change its tags: see [Manage devices](manage-devices.md). You can't change its route or parameters there. To get other values, create a new emulator and delete the old emulator. A developer can change them [through the API](#create-emulators-from-your-own-app).

An emulator sends data until you delete it. It has no pause, so delete it when your test is over:

1. In **Devices**, click the emulator.
2. In **Device deletion**, click **Delete device**.
3. Select the **I understand that this action can't be undone** check box.
4. Click **Delete device**.

The emulator stops sending data. If it's used in an IoT Logic flow, remove it from the flow first: see [Delete a device](manage-devices.md#delete-a-device).

## What an emulator can't do

* **Replace a GPS device.** An emulator can't become a GPS device later. When the GPS device arrives, [create it](activate-device.md) as a new device and assign it to the asset in place of the emulator.
* **Receive commands.** No command changes what an emulator does, whether you send it from a flow or from your own app. For example, you can't lock an emulated [electronic lock](electronic-locks/README.md).
* **Follow your own route.** You can select only the routes in the list.
* **Park.** To test a vehicle that stands still, set both **Min** and **Max** of `speed` to 0. The emulator then stays in one place all the time.

## If an emulator doesn't send data

If no data arrives within 2 minutes, the device page shows **Device deletion** with the **Delete device** button. Delete the emulator, and then create it again. If the new emulator doesn't send data either, ask [your service provider or Navixy support](../who-manages-your-workspace.md).

## Create emulators from your own app

A developer can create emulators through Navixy GraphQL API, for example, to prepare a demo workspace. The API can also change the route and the parameters of an emulator that already works, and send text parameters. For the requests and responses, see [Emulating a device](https://app.gitbook.com/s/eaPUYn5ATRhY1fALtOkq/products/business-data-repository/guides/emulating-a-device).

## Next steps

* [Track assets](../tracking/track-assets.md): Follow the emulator on the map.
* [Notification rules](../rules-and-notifications/notification-rules.md): Create a rule, and test it with the emulator's data.
* [Quick start](../iot-logic/quick-start.md): Build a flow that processes the emulator's data.
* [Create a device](activate-device.md): Connect a GPS device when you finish the test.
