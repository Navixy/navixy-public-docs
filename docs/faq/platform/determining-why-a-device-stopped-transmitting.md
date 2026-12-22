---
title: GPS device stops sending data
description: Navixy sees only that messages stopped, not why. The battery, power, and signal values that the device sent before it went silent point to the cause
tags:
  - troubleshooting
---

# GPS device stops sending data

## Question

How can I determine why my GPS device stopped transmitting data?

## Answer

Navixy can tell that a device stopped sending messages, but not why. [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking) shows a device as offline after 10 minutes without any message. The Live status dashboard uses the same 10 minutes, as described in [Connection status](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards/live-status#connection-status).

The usual causes are on the side of the device or the mobile network:

* **Device and power:** a discharged battery, cut or disconnected power, a device failure, or faulty wiring.
* **Network:** a fault in the mobile network, poor coverage, no money on the SIM card, an outage of the carrier, or GSM jamming.

To narrow down the cause, look at what the device sent before it went silent:

1. Run a [Sensor readings](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/sensor-readings) report for the asset and the days before the device stopped.
2. In the **Sensors** filter, select the battery, power, and signal values. Each value is listed under the key that the device sends. The device documentation names each value's key, such as the battery voltage key.
3. Click a value's row to open its [reading panel](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports/sensor-readings#reading-panel). **Pauses** lists each long gap in the readings with its start and end. **Coverage** shows the share of the period's intervals that have a reading. Together they show when the readings stopped.
4. Check how the values changed before the last reading. A falling battery voltage or board voltage points to a power problem. A weak signal points to poor coverage.

For a device that didn't connect after you created it, the device page in Device management lists more causes, such as sleep mode, a SIM card PIN, or roaming settings. See [If the device doesn't connect](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/device-management/activate-device#if-the-device-doesnt-connect).
