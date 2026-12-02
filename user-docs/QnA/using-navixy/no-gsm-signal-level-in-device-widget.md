---
title: No GSM signal level in device widget
description: >-
  GSM signal level shows as unknown in the widget when the device data frame
  contains no signal intensity field for that data packet
tags:
  - legacy
---

# No GSM signal level in device widget

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

Why is there no GSM signal level in my device widget?

## Answer

The GSM signal level refers to the intensity of the GSM signal perceived by the device, and this value is sent through the frame. Unfortunately, being unknown in the messages, the platform chooses to display **no GSM signal**.

![](<../.gitbook/assets/Unknown image (8)>)

## Links

* [Object widget](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/tracking/objects-list/object-widget)
