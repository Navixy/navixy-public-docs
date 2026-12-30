---
description: >-
  Connect GPS devices to Navixy: create a device and set it up by SMS or by
  hand, follow it until it connects, and see all your devices in one list.
tags:
  - overview
  - beta
---

# Devices

A GPS device that you install in a vehicle sends nothing to your workspace until Navixy knows the device. In **Devices**, you connect devices to Navixy: you create each device once, and Navixy starts to accept its data.

## What you can do here

**Connect a device in one form, by SMS or by hand.** You choose the model and enter the identifier of the device. It's the IMEI, the device factory ID of a Suntech device, or the identifier that an NGP device sends. With automatic setup, you also enter the phone number of the SIM card and the APN of the mobile carrier. Navixy then sends the device an SMS with its settings. Automatic setup is coming soon. With manual setup, Navixy shows the server address and the port, and you set them on the device yourself, together with the APN.

**Try Navixy without a GPS device.** Create an emulator: a virtual device of the model that you choose. Navixy sends data for it along a route in the city that you select, with the values that you set. See [Emulators](emulators.md).

**Follow each device until it connects.** The device page shows the connection progress, and the device list marks each device that is still awaiting connection. If the device doesn't connect, the page lists the possible causes. For a device with automatic setup, you can also send the configuration SMS again from the page.

**See every device in one list.** For each device, the list shows the model, the device identifier, the phone number, the time when the device last sent data, and the tags. Search finds a device by its name, its device identifier, or the phone number of its SIM card.

**Label devices with tags.** Add tags, for example, Spare or Reefer, to a device from its page or from the list. The tags are the same ones that your assets and geo objects use in Business Data Repository.

**Create a device from its asset.** Start from the **Device** field of the asset that the device will belong to. You create the device and assign it to the asset in one step.

## Who it is for

Devices is for the people who install and maintain GPS devices: installers, fleet managers, and the support staff of a telematics service provider. It is part of [Business Data Repository](../bdr/README.md), so every workspace that has Business Data Repository has **Devices**. Create a device before you assign it to an asset in Business Data Repository, or create it from the asset itself. An asset shows on the map in [Tracking](../tracking/README.md) only when its primary device sends data.

## Core concepts

A device is the hardware. The thing that the device is fitted to, such as a vehicle, is an asset. You link the two in Business Data Repository.

* **Device:** a piece of tracking hardware, such as a GPS device, a sensor, or a beacon.
* **Device model:** the product of one vendor, such as Teltonika FMB920. The model defines how Navixy reads the data of the device and which settings the configuration SMS sends.
* **Device identifier:** the value that the device reports to Navixy. For most GPS devices, the identifier is the IMEI, a 15-digit number printed on the device label. For a Suntech device, it's the device factory ID, 6 to 10 digits. Some other devices, such as SinoTrack devices and HHD locks, have [an ID from the vendor](activate-device.md#enter-the-details-of-a-device-with-a-vendor-id). For an NGP device, which sends its data in the Navixy Generic Protocol, it's the identifier that you choose, up to 64 characters. Two devices can't have the same identifier, because Navixy uses it to recognize which device sent the data.
* **Setup:** how a device gets its settings after you create it. With automatic setup, Navixy sends the settings in a configuration SMS. With manual setup, you set them on the device. You create and set up a device once.
* **Emulator:** a virtual device. Navixy generates its data, so there is no GPS device to set up. See [Emulators](emulators.md).

## How device data reaches Navixy

A device connects to Navixy over mobile data and reports its device identifier. Navixy accepts data only from devices that it knows and refuses data from an unknown device. Navixy then processes the data in the [IoT Logic](../iot-logic/README.md) flows that the device is in. Navixy also shows the data on the asset that the device is assigned to.

A device decides on its own when to send a position, for example after a set time, a set distance, or a change of direction. Many devices also have sleep or power-saving modes, in which they turn off satellite positioning or the mobile data connection between reports. These settings are in the configuration of the device, not in Navixy. When Navixy sets up a Teltonika device by SMS, it sets most models to report every 60 seconds while moving and every 180 seconds while stopped. With manual setup, Navixy doesn't change these settings.

Navixy reads the time in a message as UTC and doesn't adjust it for each device. Keep the clock of the device on UTC: a device set to local time shows its positions and readings shifted by its time zone offset. If the time in a message is more than 70 minutes ahead of the time when Navixy receives it, or more than a year behind, Navixy replaces it with the time of receipt. The configuration SMS doesn't set the clock of the device.

A device can keep data in its internal memory, for example while it has no coverage, and send it later. Navixy accepts this stored data, whatever its age. The device counts as connected when its first data arrives, even when that data is old.

## Access to Devices

**Devices** follows your access to devices and inventories in [Business Data Repository](../bdr/README.md#access-to-business-data-repository). It has no access settings of its own.

* The device list shows only the devices that your role lets you see.
* To create a device, your role must let you create devices. If the device is already in your workspace and isn't connected yet, your role must also let you view and edit it.
* To change a device, such as renaming it or changing its tags, your role must let you view and edit devices. To see the list of tags, your role must let you view types and tags. To create a new tag, it must also let you create them.

Everyone sees **Create device** and the other actions. If your role doesn't allow the action, an error message appears when you try it. To learn more, see [Access and roles](../access-and-roles.md).

## Where to start

Start with [Create a device](activate-device.md). It takes you from a GPS device with a SIM card to a device that sends data to your workspace. If you don't have a GPS device yet, start with [Emulators](emulators.md).

## Section contents

* [Create a device](activate-device.md): Choose automatic or manual setup, select the model, enter the device details, and wait for the device to connect.
* [Manage devices](manage-devices.md): Find a device, rename it, tag it, change its phone number or APN, and delete it.
* [Emulators](emulators.md): Create a virtual device that sends data, choose what it sends, and delete it after your test.
* [Electronic locks](electronic-locks/README.md): Connect an electronic lock, see whether it's locked, and lock or unlock it remotely.
