---
description: >-
  Create your first GPS device and the vehicle that it tracks, assign the
  device to the vehicle, and see the vehicle on the map.
tags:
  - guide
  - beta
---

# Getting started

This guide takes you from a GPS device in a box to a vehicle that you can follow on the map. When you complete it, your workspace will have one connected device, one vehicle, and a link between the two. The map will show the device's position as the vehicle's position.

The guide is for the person who sets up Navixy for their fleet: a fleet manager, an installer, or an administrator. It follows the simplest path through Devices and Assets.

## Prerequisites

Before you start, make sure that you have the following:

* Access to a workspace where you can open **Assets** and **Devices**
* A role that lets you view and create devices and assets in that workspace, as described in [Access and roles](access-and-roles.md)
* A GPS device of a supported model, with a SIM card installed and the device powered on
* The access point name (APN) of the mobile carrier of the SIM card, and the IMEI of the device
* Access to the configuration of the device, for example through the configuration tool of the manufacturer

If you don't have a GPS device yet, create an [emulator](device-management/emulators.md) in place of the device in step 1. An emulator is a virtual device that sends data along a city route.

The SIM card needs mobile data. If you don't know the APN, the mobile carrier publishes it, usually on its website. The IMEI is printed on the device and on its box.

## How to get started with Location Intelligence

### 1. Create the GPS device

Creating the device in **Devices** connects it to Navixy. You select the device model and enter the IMEI. Then you set the server address, the port, and the APN on the device yourself. Create each device once, when you install it.

{% hint style="info" %}
Automatic setup is coming soon. With it, Navixy sends the settings to the device by SMS, and you don't configure the device by hand.
{% endhint %}

To create the device, follow these steps:

1. Go to **Devices**, point to **Create device**, and click **Manual setup**. The **Create device** page opens on the **Model** step.
2. In the search field, enter the model name or the vendor name, for example, FMB920.
3. Open the vendor group, select the model, and click **Next**. The **Details** step opens. It shows the **Server address** and the **Port** that the device must send its data to.
4. (Optional) In **Name (optional)**, enter a name for the device. If you leave the field empty, Navixy names the device after its model and IMEI, for example, `FMB920 356938035643809`.
5. In **IMEI**, enter the 15-digit IMEI of the device.
6. Click **Create**. The device page opens and shows the device as **Awaiting connection**.
7. Set the server address, the port, and the APN of the mobile carrier on the device, for example in Teltonika Configurator. The device page shows the server address and the port under **Manual setup**.

If the workspace has no devices yet, the **Device list** shows a **Create device** button with the same menu. If no model matches your search, check the model name on the device label or on its box. If a field is missing or has the wrong format, the form shows the error under the field and doesn't create the device. For details, see [Create a device](device-management/activate-device.md).

Now you have a device in the **Device list**. The device page shows the connection progress. When the first data arrives, **Awaiting connection** disappears, and **Last activity** shows when the device sent its data. You can continue with the vehicle while the device connects.

{% hint style="warning" %}
If Navixy refuses to create the device because the IMEI is already in use, the device is already on the Navixy platform. Check the IMEI.

If the device sends no data within 2 minutes, its page shows "Device not connected" and lists the possible causes. Fix the causes that apply. For details, see [If the device doesn't connect](device-management/activate-device.md#if-the-device-doesnt-connect).
{% endhint %}

### 2. Create the vehicle and assign the device to it

A GPS device reports its position but doesn't know whether it's installed in a van or who drives that van. In **Assets**, you describe the van as an asset: something that your business tracks, such as a vehicle, a person, or a container. The asset uses the position of the device assigned to it, so the map shows the van, not the device. A device can be assigned to one asset at a time, though an asset can have several devices.

You can also follow a device without an asset: the device list in **Tracking** shows each GPS device at its own position. An asset gives you more:

* Your own properties in the form of custom fields
* Asset groups to organize the list and color the asset names on the map
* Notification rules, which check a device only through its asset
* Reports, which you run for assets
* A single place to view all devices assigned to a vehicle

Every asset is based on an asset type, which is a template that decides which properties the asset has. Your workspace starts with three preset asset types: **Vehicle** for cars, vans, trucks, and equipment, **Workforce** for the people you track, and **Cargo** for containers, pallets, and parcels. This guide uses **Vehicle**. To build an asset type of your own, see [Create asset](bdr/assets/create-asset.md).

To create the vehicle and assign the device to it, follow these steps:

1. Click **Assets** on the sidebar.
2. Click the **Vehicle** tab.
3. Click **Create asset**. A panel titled **Vehicle** opens.
4. Enter a **Name**, for example, the vehicle's fleet number or its license plate.
5. In the **Vehicle kind** field, select the kind that fits, such as Van or Truck.
6. (Optional) Enter the **License plate** and any other details that you have.
7. In the **Device** field, select the device that you created.
8. Check that **Primary device** is turned on. If you have only one device selected, Navixy turns it on automatically. The primary device is the one whose position is displayed as the vehicle's position. A vehicle without a primary device won't appear on the map.
9. Click **Save**.

The vehicle appears in the **Vehicle** tab of the **Assets** page with the device assigned to it. When you move the device to another vehicle later, you assign it in that vehicle's **Device** field, and Navixy transfers it. If the device already belongs to another asset, Navixy will ask you to confirm its transfer.

### 3. View the vehicle on the map

Go to **Tracking**. The vehicle is listed under **Assets** and shown on the map at the last position that its device reported. If the device hasn't connected yet, the vehicle will show on the map as soon as the first data package arrives.

To follow the device without the vehicle, click the panel title and select **By device**. The device list shows every device of your workspace, including the devices that have no asset.

Add every other vehicle the same way: create its device, then create the vehicle and assign the device to it.

{% hint style="success" %}
You created a GPS device and a vehicle, and assigned the device to the vehicle. The position that the device reports is now the vehicle's position, and your team can follow the vehicle in Tracking.
{% endhint %}

## Next steps

* [Create a device](device-management/activate-device.md): Create the next device and find what to do when a device doesn't connect.
* [Create asset](bdr/assets/create-asset.md): Build an asset type of your own when the preset types don't fit what you track.
* [Manage assets](bdr/assets/manage-assets.md): Reassign a device, group assets, and add a custom field to an asset type.
* [Track assets](tracking/track-assets.md#find-a-gps-device-on-the-map): Find a GPS device on the map, including a device that has no asset.
* [Manage devices](device-management/manage-devices.md): Find a device, rename it, and delete it.
* [Assets](bdr/assets/): Learn how assets, asset types, and custom fields work.
* [Devices](device-management/): Learn how devices, models, and setup work.
* [Access and roles](access-and-roles.md): Learn what your role lets you do in each product, and what to do when something isn't available.
