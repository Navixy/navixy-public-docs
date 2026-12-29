---
description: >-
  Connect an electronic lock to Navixy, see whether it's locked, and lock or
  unlock it remotely, for example, when a trailer leaves the depot.
tags:
  - guide
  - beta
---

# Electronic locks

An electronic lock is a GPS device that also locks a door or a container. After you connect it to Navixy, you see where the lock is and whether it's locked. You can also lock and unlock it remotely, for example, lock a trailer when it leaves the depot.

This guide is for anyone who installs electronic locks or works with locked cargo. By the end, your lock will show its state in **Tracking**, and a flow in IoT Logic will be able to lock it.

**Before you start**, prepare the following:

- An electronic lock of a [supported model](supported-locks.md), with its SIM card installed
- A role that lets you create devices, as described in [Access to Devices](../README.md#access-to-devices)
- To lock and unlock with a flow: a workspace that has IoT Logic, and a role that lets you create flows

## 1. Create the lock in Devices

You create an electronic lock like any other GPS device.

1. Create the device with manual setup: see [Create a device](../activate-device.md).
   On the **Model** step, select the vendor and the model of the lock.
2. On the **Details** step, enter the lock's identifier.
   Most devices use the IMEI, and some locks use [an ID from the vendor](../activate-device.md#enter-the-details-of-a-device-with-a-vendor-id). The form shows the field that your model needs.
3. On the lock, set the server address and the port from the device page. Also set the SIM card's APN.
4. Assign the lock to an asset, such as the trailer that it's fitted to. See [Manage assets](../../bdr/assets/manage-assets.md).

Check [Supported electronic locks](supported-locks.md) for settings that your vendor's locks need. For example, some locks must stay connected between reports to receive commands.

## 2. Check the lock state

The lock state is the **locked** reading in **Tracking**: Yes means locked, and No means unlocked.

1. Go to **Tracking**.
2. In the **Assets** panel, click <picture><source srcset="../../.gitbook/assets/icons/info-dark.svg" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/icons/info.svg" alt="Show details" data-size="line"></picture> on the asset with the lock.
   To see a lock that has no asset, click the panel title and select **By device** first.
3. Find **locked** in the list, below **Address**.
   If the asset has several devices, look in the section of the lock.

The reading shows the state from the last message that contained it. If someone opens the lock with a card or a key, the reading changes when the lock reports it. If the lock is offline, the reading can be outdated, so check its connection status too.

## 3. Lock and unlock with a flow

A flow in IoT Logic processes each message of a device. It can send a command to the lock when a message meets a condition. The steps below create a flow that locks the lock when the trailer starts moving with the lock open.

1. In **IoT Logic**, create a flow. To learn how, see [Quick start](../../iot-logic/quick-start.md).
2. Add a **Data Source** node and select the lock.
3. Add an **IF/THEN Logic** node, and connect the **Data Source** node to it.
4. In **Condition expression**, enter the following condition:

   ```
   iot_out_of_order == false && locked == false && position_speed > 5
   ```

   The first part leaves out late messages, which are older than a message that IoT Logic already processed. If the lock was offline and sends its stored messages first, they aren't late, and an old message can still send a command.
5. Add a **Device Action** node, and connect the then branch to it.
6. In the **Device Action** node, select **Send GPRS command** in **Action type**.
7. In **Command string**, enter the command that locks your model, from [Supported electronic locks](supported-locks.md).
8. Add an **Output Endpoint** node, and connect both branches of the **IF/THEN Logic** node to it.
   The lock's data then reaches **Tracking** as before.
9. Save and enable the flow.

To check the flow, start with the lock open, and compare the **locked** reading before and after the command.

{% hint style="warning" %}
**An unlock command can arrive late.** If the lock is offline, the command waits for up to 1 hour, and Navixy sends it when the lock connects. By then, the vehicle can be in another place. Test an unlock command on one lock before you use it on cargo that is on the road.
{% endhint %}

The flow doesn't show whether the lock followed the command. The **locked** reading shows the result after the next report. If it doesn't change, see [A device command doesn't arrive](../../iot-logic/troubleshooting/README.md#a-device-command-doesnt-arrive).

## Lock and unlock from your own app

A developer can add lock and unlock buttons to your own web or mobile app. Navixy GraphQL API has one operation that locks and unlocks, whatever the vendor's command is. [Supported electronic locks](supported-locks.md) says which models it works with. It refuses the command when the lock is offline. The lock's answer arrives separately. See [deviceSetLock](https://app.gitbook.com/s/eaPUYn5ATRhY1fALtOkq/products/business-data-repository/api-reference/devices#devicesetlock) in the API reference.

## Next steps

* [Supported electronic locks](supported-locks.md): Find the models, their commands, and the limits of each vendor.
* [Track assets](../../tracking/track-assets.md): Follow the asset with the lock on the map.
* [Device Action](../../iot-logic/nodes/device-action.md): Learn how a flow sends commands and which limits apply.
* [Geo object functions](../../iot-logic/expressions/geo-object-functions.md): Add a place, such as a depot, to the condition of your flow.
