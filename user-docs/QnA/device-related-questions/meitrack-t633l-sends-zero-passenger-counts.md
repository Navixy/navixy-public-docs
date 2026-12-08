---
title: Meitrack T633L sends zero passenger counts
description: "The T633L sends counts only for passages while a door input is active, in the message at door closing. Check inputs 2 and 4 and the RS485 address."
tags:
  - legacy
---

# Meitrack T633L sends zero passenger counts

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

Why does the Meitrack T633L send zero passenger counts when the ASPC102 web page shows passengers?

## Answer

Usually the T633L didn't detect the door, or the RS485 connection between the T633L and the ASPC102 doesn't work. The ASPC102 counts a passenger only while the door is open, and it receives the door event from the T633L over RS485. Check these points:

1. **Door inputs.** Each door is wired to a digital input of the T633L: one door to input 2, the other to input 4. Check that the input of the door was active when the ASPC102 counted the passenger.
2. **RS485 address.** Set the RS485 address on the ASPC102. It is the only setting that the connection needs, and the T633L needs none. Both devices must be powered.
3. **RS485 wiring.** The usual connection is the 4-pin connector. On a hard-wired installation, check that the RS485 wires are connected correctly.

The T633L sends the counts of each stop in the message that it sends when the door closes. The messages that it sends while the door stays open have no passenger counts. A message with door status 0 means that the T633L didn't detect the door opening or closing, and Navixy records no counts for that door from this message.

To clear the total entered and total exited counts of both doors, send the command `BDA,1`. Add it to the device in the **Commands** block of **Devices and settings**, and send it from the Object widget. The notification after you send it means only that Navixy sent the command. To check the reset, wait for the next message from the T633L. Then open the **Sensor readings** block of the Object widget: the total entered and total exited readings of both doors are 0.

## Links

* [Commands](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/devices-and-settings/object-management/commands)
* [Object widget](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/tracking/objects-list/object-widget#data-blocks)
* [Meitrack ASPC102 valid and invalid counts](meitrack-aspc102-valid-and-invalid-counts.md)
