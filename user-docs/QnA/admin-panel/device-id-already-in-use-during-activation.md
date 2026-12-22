---
title: Device ID already in use during activation
description: "The IMEI already belongs to another tracker, so find that tracker in Admin Panel and change its owner."
tags:
  - legacy
---

# Device ID already in use during activation

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

What do I do when activation says "Device with this device-id is already in use"?

## Answer

The IMEI already belongs to a tracker on the platform, and each IMEI can be registered only once. The tracker is often in a test account, a reseller's account, or another Navixy Admin Panel of your company.

1. In Admin Panel, open **Trackers** and search for the full IMEI.
2. If you have several Admin Panels, repeat the search in each one.
3. Select the tracker and click **Change owner** in the toolbar.
4. Select the user in **New owner** and click **Save**.

If the tracker is in a different Admin Panel, or you can't find it, send the IMEI to Navixy Support. If you don't have access to Admin Panel, contact your service provider.

## Links

* [Tracker details and operations](https://app.gitbook.com/s/KdgeXg71LpaDrwexQYwp/devices/basic-operations)
