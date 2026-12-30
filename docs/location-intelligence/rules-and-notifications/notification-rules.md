---
description: >-
  Check when your rules were triggered, and set up a rule: its equations,
  their operators, and the assets that it covers.
tags:
  - reference
  - beta
---

# Notification rules page

A notification rule sends a notification when its equations become true for one of your assets. An equation is one check in a rule, such as a speed over 90 km/h or a position inside a geo object. For example, a rule can tell you when a vehicle goes faster than 90 km/h inside a depot during working hours.

This page describes the **Notification rules** page and the rule editor. To learn how Navixy checks a rule and when it sends a notification, see [How rules work](how-rules-work.md).

{% hint style="info" %}
**Access**

**Events** is on the sidebar only when your workspace has the [Rules product](README.md#rules-and-notifications-products). Your role decides whether you see rules and their history on this page and whether you can create, edit, or delete rules. A role gives access to all the workspace's rules or to none of them. See [Access to Notification rules](README.md#access-to-notification-rules) to learn which products and permissions you need.
{% endhint %}

**Notification rules** has 3 tabs: **History**, **Rules**, and **Notification channels**. To open it, click **Events** on the sidebar. The page opens on **History**.

## History

**History** shows when your rules were triggered, for which assets, and whether Navixy sent the notification. For example, you can check how many times a van went over the speed limit this week, or why a dispatcher didn't get a notification. You can filter the list by period, rule, and asset.

Each row is one event: a moment when a rule is triggered, which means that its equations became true for an asset. When the equations become false again, the rule is cleared, and the list gets no row. See [When a rule sends a notification](how-rules-work.md#when-a-rule-sends-a-notification) to learn when a rule is triggered and cleared. The newest events are at the top, and the list updates every 15 seconds.

| Column | Description |
|---|---|
| **Time** | When the GPS device recorded the message that triggered the rule, in your browser's time zone. A device that was offline sends its stored data later, so the time can be hours before the event appeared in the list. |
| **Rule** | The rule's current name. Click the name to open the rule in the rule editor. For a deleted rule, the name has the **Deleted** label, and you can't open the rule. |
| **Asset** | The asset that the rule was triggered for. |
| **Sent to** | Where Navixy sent the notification, and whether it was sent. See [Notification status](#notification-status) to learn what each status means. |

The list shows only the events of the assets that your role lets you see in **Assets**. The **Events** number shows how many events match the filters.

### Filters

You can show the events of one period, one rule, and one asset. The list opens with **Last 7 days**. Navixy keeps events for 90 days, so **All time** shows the last 90 days.

The **All rules** and **All assets** filters list the first 100 rules and the first 100 assets, in alphabetical order. To see the events of a rule that isn't in the filter, click the number of events in the rule's entry on the [Rules](#rules) tab.

**Reset filters** sets the period to **Last 7 days** and shows all rules and all assets again.

### Notification status

The **Sent to** column names the channel, the place where Navixy sent the notification: **Location Intelligence**, the notification box that users see on their screens. The icon next to the name shows the notification's status:

| Icon | Status |
|---|---|
| <picture><source srcset="../.gitbook/assets/icons/check_circle-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/check_circle.svg" alt="Sent" data-size="line"></picture> | Navixy sent the notification to the users who can see the asset. A user sees the notification only on a screen that they have open, so the status doesn't mean that a user saw it. Click **Location Intelligence** to open the notification. |
| <picture><source srcset="../.gitbook/assets/icons/schedule-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/schedule.svg" alt="Being sent" data-size="line"></picture> | Navixy is sending the notification. Navixy keeps trying for up to 1 day. |
| <picture><source srcset="../.gitbook/assets/icons/block-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/block.svg" alt="Failed to send" data-size="line"></picture> | Navixy couldn't send the notification because of a platform failure. Navixy tried to send it for 1 day and then stopped. |

A dash in **Sent to** means that Navixy has no notification status for the event. Point to the dash to see the reason. When the message arrived late or Navixy processed it a second time, Navixy sent no notification. A message is late when it arrives more than 15 minutes after the GPS device recorded it. See [Data that arrives late](how-rules-work.md#data-that-arrives-late) to learn what happens to late data. A dash without a reason means that Navixy didn't record the status of the event.

A sent notification opens in a dialog, as users got it. The dialog shows the rule's name as its title, the notification text, the asset, and the time. Navixy keeps notifications for 30 days. For an event older than 30 days, the dialog says that the notification is no longer available. The dialog says the same when your workspace doesn't have the [Notifications product](README.md#rules-and-notifications-products).

## Rules

**Rules** is where you search, create, edit, and delete your workspace's rules and turn them on or off.

<figure><img src="../.gitbook/assets/rules-notification-rules-page.png" alt="The Rules tab of Notification rules, with 4 rules: Ignition off, Ignition on, Overspeed, and Speed above 35 km/h. Each entry shows the rule's name, an Enabled or Disabled switch, a menu icon, and the rule's equation, such as speed > 15. Under the equation are 2 labels: Attribute, and the number of assets or All assets. The last line shows the rule's events in the last 7 days, such as 5089 events in 7 days, and the time of the last event. The History, Rules, and Notification channels tabs are at the top, with the search box and the Create rule button under them. Events is selected on the sidebar."><figcaption><p>The Rules tab, with one entry for each rule</p></figcaption></figure>

Here's what you can do:

* Create a rule: Click **Create rule** to open the rule editor.
* Edit a rule: Click the rule's entry, or select **Edit** in the entry's <picture><source srcset="../.gitbook/assets/icons/more_vert-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/more_vert.svg" alt="Open rule actions" data-size="line"></picture> menu.
* Turn on or turn off a rule: Click the switch in the rule's entry. A rule that is off sends no notifications.
* Delete a rule: Select **Delete** in the entry's <picture><source srcset="../.gitbook/assets/icons/more_vert-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/more_vert.svg" alt="Open rule actions" data-size="line"></picture> menu. You can't restore a deleted rule. The rule's events stay in [History](#history).
* See the rule's events: Click the number of events in the rule's entry, such as **3 events in 7 days**. **History** opens with the rule's events of the last 7 days.

Each rule entry shows the rule's name, its status, and its equations, such as `speed > 15` or inside a geo object. The entry also shows the types of equation that the rule uses and its covered assets: **All assets** or the number of assets. When your role doesn't let you see a geo object or a schedule that an equation uses, the entry shows that item as unavailable.

At the bottom, the entry shows how many times the rule was triggered in the last 7 days. When the rule was triggered in this period, the time of the last event is next to the number, such as **Last: 1 Dec 2026 11:20**. The number and the time include only the events of the assets that your role lets you see in **Assets**.

When you turn on a rule, Navixy checks the whole rule again. The check finds changes since the rule was saved, such as a geo object that is no longer one area. If the check fails, the rule stays off, and an error message names the rule.

## Notification channels

**Notification channels** lists where your rules send notifications. It has one channel, **Location Intelligence**: the notification box that users see on the Location Intelligence screens. The channel is always on, and you can't turn it off.

## Assets, geo objects, and schedules that a rule uses

You can't delete an asset, a geo object, or a schedule in Business Data Repository while a rule uses that item. You can delete the item after you delete the rule or remove the item from the rule. A rule that is off also blocks the deletion. A rule that covers all assets doesn't block the deletion of an asset.

## Rule editor

In the rule editor, you name a rule, write its notification text, add its equations, and choose the assets that the rule covers. The editor opens as a page. Its title is **Create rule** for a new rule. For an existing rule, the title is the rule's name.

| Element | Description |
|---|---|
| **Name** | Required. Up to 255 characters. Every notification from the rule shows the name. |
| **Status** | A new rule starts as **Enabled**, so the rule starts to send notifications when you save it. |
| **Notification text (optional)** | Up to 1,000 characters. Navixy sends the text exactly as you write it. The text can't include values such as the speed. The notification shows the rule's name and the asset's name next to the text. When the field is empty, the notification shows the rule's name in its place. |
| **Equations** | From 1 to 16 equations. See [Equations](#equations). |
| **Covered assets** | See [Covered assets](#covered-assets). |

When you save a new rule as **Enabled**, Navixy creates the rule and then turns it on. If Navixy can't turn on the rule, Navixy saves the rule as **Disabled**, and the editor marks the fields to fix.

When you click **Save rule** and someone else saved the rule after you opened it, Navixy asks whether to reload the rule. **Reload rule** shows the other person's version and discards your changes. **Keep editing** keeps your changes, but when you save them, Navixy asks again, because the rule has a newer version.

When you leave the editor with unsaved changes, the editor asks you to confirm that you want to discard them.

## Equations

In **Equations**, you add the rule's equations and choose how to join them. Each equation has a **Type**: **Attribute**, **Geo object**, or **Schedule**. Each equation after the first has an **and** or **or** switch that joins the equation to the equations before it. The switch is set to **and** by default. To learn how the order of equations changes the result, point to <picture><source srcset="../.gitbook/assets/icons/help_outline-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/help_outline.svg" alt="About equations" data-size="line"></picture> at the right end of the **Equations** heading, or see [How equations combine](how-rules-work.md#how-equations-combine).

**Create equation** adds an equation at the end. It's unavailable when the rule has 16 equations. You can't delete a rule's only equation.

When an equation uses a geo object or a schedule that your role doesn't let you see, the equation shows that item as unavailable. You can delete such an equation, but you can't edit it.

### Attribute equations

An attribute equation compares a value in the GPS device's message with the value that you enter.

| Element | Description |
|---|---|
| **Attribute** | The attribute to compare. The list shows each attribute that the GPS devices of the covered assets reported, with its type and unit, such as `speed · number · km/h`. The attribute that you select decides which operators you can select. |
| **Value** | For **in range** and **out of range**, the equation has **Min** and **Max** instead. **Max** can't be less than **Min**. |
| **Unit** | For a duration only: **Seconds**, **Minutes**, **Hours**, or **Days**. It starts on **Hours**. |

Each attribute type has its own operators and its own way to enter the value:

| Attribute type | Operators | Value |
|---|---|---|
| Number | **=**, **≠**, **>**, **≥**, **<**, **≤**, **in range**, **out of range** | A number |
| Date and time | The same operators as for a number | A date and a time |
| Duration | The same operators as for a number | A number, and a unit in **Unit** |
| Yes or no | **=**, **≠** | **true** or **false**, from a list |
| Text | **=**, **≠** | Text that has to match exactly |
| Bytes | **=**, **≠** | Hexadecimal digits that have to match the whole value, such as `0102ab`. See [Bytes](#bytes). |

To learn how Navixy compares values and what happens when a message doesn't contain the attribute, see [Attribute equations](how-rules-work.md#attribute-equations).

#### Bytes

Some GPS devices send a value as bytes and not as a number or text. To compare such a value, enter its bytes as hexadecimal digits: 0 to 9 and A to F, in uppercase or lowercase. Each byte is 2 digits. For example, enter the 3 bytes 01, 02, and AB as `0102ab`.

Don't enter spaces, separators, or `0x`. If the value has another format, Navixy doesn't save the rule, and an error under **Value** describes the correct format. The **Rules** tab adds `0x` to the value, such as `avl_io_10999 = 0x0102ab`.

#### Raw Teltonika elements

Teltonika devices send their data as numbered elements. Navixy converts many elements to attributes with a name, such as `board_voltage`, which is in volts. The attribute list also has each reported element as the device sends it: `avl_io` with the element's number, such as `avl_io_66`. With such a raw element, a rule can check data that has no named attribute.

Navixy compares a raw element without conversion, and the list shows no unit for it. For example, `avl_io_66` and `board_voltage` are the same voltage in different units:

| Attribute | Unit | Value to enter for 12 V |
|---|---|---|
| `board_voltage` | Volts | `12` |
| `avl_io_66` | Millivolts | `12000` |

If you enter `12` for `avl_io_66`, Navixy compares the voltage with 12 millivolts. The equation `avl_io_66 > 12` is then true for almost every message. When an element has a named attribute, use the named attribute.

Before you use a raw element, check these points in the Teltonika documentation for your device model:

* What the element's number means. The same number can mean different things on different models, so select **Covered assets** with this in mind.
* Which unit the element uses.
* Which codes the element sends when a sensor has no reading. Navixy compares such a code like any other value.

### Geo object equations

A geo object equation checks the GPS device's position against a geo object.

| Element | Description |
|---|---|
| **Condition** | **Inside**, **Outside**, **Enters**, or **Exits** |
| **Geo object** | **Select** opens the **Select geo object** dialog, which lists the workspace's geo objects. A rule can use only a geo object that is one area. |

To learn what each condition means and which geo objects a rule can use, see [Geo object equations](how-rules-work.md#geo-object-equations).

### Schedule equations

A schedule equation checks when the GPS device recorded the message.

| Element | Description |
|---|---|
| **Condition** | **Within** or **Outside** the schedule's time slots |
| **Schedule** | One of the workspace's [schedules](../bdr/schedules/README.md) |

To learn how the schedule's time zone and status affect the result, see [Schedule equations](how-rules-work.md#schedule-equations).

## Covered assets

In **Covered assets**, you choose the assets that the rule checks. When you select no assets, the section shows **All assets**. The rule then covers every asset in the workspace, including the assets that you add later. When you remove the last asset with <picture><source srcset="../.gitbook/assets/icons/cancel-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/cancel.svg" alt="Remove asset" data-size="line"></picture>, the rule covers all assets again. When the list is too long to show, the list ends with the number of assets that it doesn't show, such as **5 more**.

**Change** opens the **Select assets for this rule** dialog, which has these counts and options:

* **Available** counts the assets that you haven't selected, and **Total** counts all assets.
* **Select all** selects every asset that matches the search text. A rule can cover up to 25,000 assets. When more assets match, **Select all** is unavailable until you narrow the search.

When no assets are selected, the dialog says that the rule will cover all assets.

A rule can also cover assets that your role doesn't let you see. The editor doesn't show these assets, and they stay covered when you save the rule.

## Rule limits

| Limit | Value |
|---|---|
| Equations in a rule | 16 |
| Assets that a rule covers | 25,000, or all assets |
| Name | 255 characters |
| Notification text | 1,000 characters |
| Events in **History** | Kept for 90 days |

## See also

* [How rules work](how-rules-work.md): Learn which data a rule checks and when Navixy sends a notification.
* [Schedules](../bdr/schedules/README.md): Learn how schedules and their time slots work.
* [Emulators](../device-management/emulators.md): Test a rule with a virtual device that sends the values you choose.
