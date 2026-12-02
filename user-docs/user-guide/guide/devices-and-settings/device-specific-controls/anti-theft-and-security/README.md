---
description: >-
  Device-side anti-theft blocks in Navixy: unauthorized movement, no movement,
  vibration detection, accelerometer, security mode, and social distance.
tags:
  - legacy
---

# Anti-theft and security

{% include "../../../../.gitbook/includes/legacy-note.md" %}

These blocks arm the device to detect tampering, impact, or movement and report security events to the platform. They are configured on the device, separate from platform-side [Rules](../../../events-and-notifications/). Each block appears only on supported hardware.

<table data-view="cards"><thead><tr><th>Block</th><th>Purpose</th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h4>Unauthorized movement</h4></td><td>Report when a parked vehicle moves out of its zone.</td><td><a href="unauthorized-movement.md">unauthorized-movement.md</a></td></tr><tr><td><h4>No movement</h4></td><td>Report when a device that should move stays still.</td><td><a href="no-movement.md">no-movement.md</a></td></tr><tr><td><h4>Vibration detection</h4></td><td>Detect vibration or tampering after the ignition is off.</td><td><a href="vibration-detection.md">vibration-detection.md</a></td></tr><tr><td><h4>Vibration settings</h4></td><td>Tune the motion sensor sensitivity.</td><td><a href="vibration-settings.md">vibration-settings.md</a></td></tr><tr><td><h4>Accelerometer</h4></td><td>Report an impact above a force threshold.</td><td><a href="accelerometer.md">accelerometer.md</a></td></tr><tr><td><h4>Security mode</h4></td><td>Arm sensor and perimeter detection on the device.</td><td><a href="security-mode.md">security-mode.md</a></td></tr><tr><td><h4>Social distance</h4></td><td>Report Bluetooth proximity between tagged devices.</td><td><a href="social-distance.md">social-distance.md</a></td></tr></tbody></table>

## See also

* [Tow detection](../../location-and-movement/tow-detection.md): unauthorized-movement detection after engine off.
