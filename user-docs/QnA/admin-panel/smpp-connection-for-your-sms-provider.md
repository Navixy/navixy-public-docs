---
title: SMPP connection for your SMS provider
description: "Send the SMPP details of your SMS provider to Support to connect it to Navixy for device commands, device activation, and SMS alerts."
tags:
  - legacy
---

# SMPP connection for your SMS provider

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

If my SMS provider isn't integrated with Navixy, how do I connect it?

## Answer

Send the SMPP details of your provider to Navixy Support at [support@navixy.com](mailto:support@navixy.com). Only Support can enter them, and the connection applies to the whole Navixy Admin Panel.

SMPP (Short Message Peer-to-Peer) is a protocol for sending SMS between an application and an SMS center. Navixy connects to SMS centers through SMPP version 3.4. In Navixy Admin Panel, this connection is called the SMS gateway.

Send these details:

* Server address
* Port
* Login (system id)
* Password
* Sender phone number

The sender phone number is the Sender ID. Navixy sends messages from this number, and devices send their replies to it.

With the SMS gateway connected, Navixy can:

* Send commands to devices and receive their replies.
* Activate a device automatically.
* Send commands to a device by SMS when its mobile data connection is unavailable, for example in roaming.
* Send SMS alerts to users, for example when a device goes offline or leaves a geofence.

Navixy already has built-in connections for Twilio, Vonage, Webex Interact, Infobip, Tyntec, and other providers. For these providers, send the credentials that the SMS gateway page lists instead. Send the SMPP details only when your provider supports SMPP v3.4 and Navixy has no built-in connection for it.

## Links

* [SMS gateway](https://app.gitbook.com/s/KdgeXg71LpaDrwexQYwp/settings/messaging-gateways/sms-gateway)
* [Change SMS gateway](change-sms-gateway.md)
