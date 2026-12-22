---
title: Tracker transfer to another user without losing history
description: "Use Change owner in Admin Panel to move the tracker to another user together with its history."
tags:
  - legacy
---

# Tracker transfer to another user without losing history

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

How do I move a tracker to another user and keep its history?

## Answer

Use **Change owner** in Navixy Admin Panel. The tracker keeps its history and its plan.

1. In Admin Panel, open **Trackers**.
2. Select one or more trackers and click **Change owner** in the toolbar.
3. Select the user in **New owner** and click **Save**.

After the transfer:

* The new user also sees the trips recorded before the transfer. If you later assign a plan with shorter history access, older trips are hidden.
* The tracker is removed from the previous user's alert rules. If you move the tracker back, add it to the rules again.
* The tracker gets a new tracker ID, so update the ID in your API integrations.

You can't change the owner of a clone. To move a tracker to a different Admin Panel, contact Navixy Support.

Don't cancel the activation to activate the device again, because the new activation starts with an empty history.

## Links

* [Tracker details and operations](https://app.gitbook.com/s/KdgeXg71LpaDrwexQYwp/devices/basic-operations)
* [Data retention](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/account/data-retention)
