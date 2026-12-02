---
title: How do I find the port for a given device?
description: "Find device port and server address on navixy.com/devices; EU uses tracker.navixy.com, US uses tracker.us.navixy.com"
tags:
  - legacy
---

# How do I find the port for a given device?

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

I'm trying to connect a device. How do I find the port and destination address?

## Answer

When setting up a device with Navixy, you must first point the device to the platform so it knows where to send data. To find this information, the easiest way is to navigate to [navixy.com/devices](http://navixy.com/devices). When you search for your device model, the specific device page provides the port and destination address for sending your data.

The server remains the same for all of your devices. For example, if you're on the US server, it's [tracker.us.navixy.com](http://tracker.us.navixy.com/), and on the EU server, it's [tracker.navixy.com](http://tracker.navixy.com/).

Every manufacturer has the same port for all of their devices. If using Teltonika and on the EU server, your device will need to point to [tracker.navixy.com](http://tracker.navixy.com/) with the port of 47776.

## Links

* [Device list](https://www.navixy.com/devices/)
