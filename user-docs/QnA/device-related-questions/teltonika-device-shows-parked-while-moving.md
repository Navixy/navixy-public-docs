---
title: Teltonika device shows Parked while moving
description: "Delete the extra Ignition sensor, so Navixy reads the ignition again and a moving Teltonika device starts trips instead of showing Parked."
tags:
  - legacy
---

# Teltonika device shows Parked while moving

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

Why does my Teltonika device show the **Parked** status while it moves, after I added an Ignition sensor on a digital input?

## Answer

The device now has 2 **Ignition** sensors on different inputs. Navixy reads the ignition from only one of them, so it can read an input that has no ignition signal. The ignition then stays off, no trip starts, and the device shows **Parked** while it moves.

The ignition settings work together like this:

* **Ignition source** under **Location and movement** sets how the device detects ignition: from a digital input, from the vehicle voltage, or from movement. Navixy sends commands to the device to apply this setting.
* The device reports the ignition state on an input of its own. When the device is activated, Navixy creates an **Ignition** sensor that reads this input. The input number depends on the model.
* When **Use ignition** is on in **Parking detection**, a trip starts only when the speed is above the threshold and the ignition is on.

To fix it, delete the Ignition sensor that you added, and keep the one that Navixy created. To detect ignition from the ignition cable instead of the vehicle voltage, set **Ignition source** to **Digital input**. Don't add a sensor for the cable: the device reports the ignition state on the same input as before.

## Links

* [Ignition source](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/devices-and-settings/location-and-movement/ignition-source)
* [Discrete sensors](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/devices-and-settings/vehicle-sensors/discrete-sensors)
* [Ignition source (discrete sensor)](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/devices-and-settings/vehicle-sensors/discrete-sensors/ignition-source)
* [Parking detection](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/devices-and-settings/location-and-movement/parking-detection)
* [Short trips in history and long parking states](../using-navixy/short-trips-in-history-and-long-parking-states.md)
