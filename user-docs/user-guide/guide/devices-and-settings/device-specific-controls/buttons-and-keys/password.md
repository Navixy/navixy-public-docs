---
description: Issue a time-limited unlock code for a GPS device in Navixy with the Password block. The code expires after the duration you set.
tags:
  - legacy
---

# Password

{% include "../../../../.gitbook/includes/legacy-note.md" %}

Sends a temporary access code to a GPS padlock device. The code is valid only for the specified time window, useful for granting one-time access to a delivery person or service worker without changing a permanent password.

## Settings

* **Duration** (minutes): how long the code stays active after it is set. The padlock rejects the code after this period expires.
* **Password**: the temporary code to send to the padlock.
* **Set a password**: sends the code and starts the countdown immediately.

## Availability

Appears on GPS padlock device models that support time-limited access codes.

## See also

* [Unlocking](unlocking.md): set a standard (non-expiring) unlock password.
