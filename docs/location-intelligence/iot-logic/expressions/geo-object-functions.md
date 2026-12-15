---
description: >-
  Make an IoT Logic flow act when a device is inside a geo object, enters it,
  or leaves it, and store the name of the geo object on each message.
tags:
  - fundamentals
  - beta
---

# Geo object functions

A flow can check where a device is, not only what its sensors report. A formula can check whether the device is inside a geo object, has just entered it, or has just left it. A formula can also return the name of the geo object that the device is in.

A geo object is a place or an area that you draw on the map in Business Data Repository, such as a depot or a delivery zone. See [Geo objects](../../bdr/geo-objects/). The function names use the word geofence, which means a geo object.

## What the functions are for

The functions tell you whether a device is in an area, whether it has just crossed the boundary, and which area it is in:

* **Is the device in an area?** Send a command only while a vehicle is inside the depot. Skip an alert while an asset is in its permitted area.
* **Did the device just cross the boundary?** Send a webhook request when a vehicle arrives at a customer's site or leaves the depot.
* **Which area is the device in?** Store the name of the geo object on every message, so that Data Stream Analyzer and Tracking show it like any other attribute.

Both **IF/THEN Logic** conditions and **Initiate Attribute** formulas can use the functions. The other nodes have no formulas. See [Expressions](README.md) to learn how to write a formula.

## The functions

| Function | What it returns |
| --- | --- |
| `inGeofence(id)` | `true` when the device is inside the geo object, `false` when it's outside |
| `enterGeofence(id)` | `true` when the device is inside the geo object and its previous position was outside. Otherwise `false` |
| `leaveGeofence(id)` | `true` when the device is outside the geo object and its previous position was inside. Otherwise `false` |
| `geofenceName()` | The name of the geo object that the device is in. Empty text when the device is in no geo object |

`id` is the identifier of the geo object, written as text in single quotes. The geo object button enters it for you: see [Choosing a geo object in a formula](#choosing-a-geo-object-in-a-formula).

The functions check the position in the message: `position_latitude` and `position_longitude`. A position on the edge of the area counts as inside.

When the device is in 2 or more geo objects that overlap, `geofenceName()` returns the name that comes first in alphabetical order. The order ignores case, and numbers in names sort by value: Zone 2 comes before Zone 10.

### Entering and leaving

`enterGeofence` and `leaveGeofence` compare the position in this message with the previous position of the device. The previous position comes from the last message that had a position, so messages without a position in between don't change the result.

Each function returns `true` on one message: the first message after the device crosses the boundary. The next message from the same side of the boundary returns `false` again.

These 2 functions accept only the ID. A device's first message with a position has no previous position to compare with, so both functions return nothing for that message.

### Checking an earlier position

`inGeofence` and `geofenceName` can check an earlier position instead of the current one. Add an index, and optionally the way to count, as for `value()`:

```
inGeofence('01a24c5e-1f20-8000-8001-47454f420001', 1, 'valid')
```

To get the name of the geo object at the previous position:

```
geofenceName(1, 'valid')
```

Keep the index within 0 to 11, as for `value()`. With `'valid'`, index 1 is the previous position of the device. Without `'valid'`, index 1 is the previous message, and the function returns nothing when that message had no position. See [Earlier values](history.md).

## Which geo objects the functions can check

The functions work only with a geo object that is one area: one polygon or one circle drawn on the map, or a `Polygon` or `MultiPolygon` entered as GeoJSON.

A geo object can also have a point, a line, or 2 or more drawn shapes. For such a geo object, `inGeofence` is always `false`, `enterGeofence` and `leaveGeofence` are never `true`, and `geofenceName()` never returns its name. The flow saves with such a geo object, but the result of the function never changes. To use a place that is a point or a line, draw an area around it. See [Geo objects](../../bdr/geo-objects/#shape-editor).

## Choosing a geo object in a formula

The **Condition expression** field in an **IF/THEN Logic** node has a geo object button below the attribute button. The button lists the geo objects of your workspace, so you don't enter an ID by hand.

<figure><img src="../../.gitbook/assets/iot-logic-geo-object-picker.png" alt="The Condition expression field of an IF/THEN Logic node, with the attribute button and, below it, the geo object button."><figcaption>The geo object button in an expression field</figcaption></figure>

The list has 3 lines for every geo object, one for each of `inGeofence`, `enterGeofence`, and `leaveGeofence`. A line shows the name of the geo object and its ID. When you click a line, the field gets the function with the ID and the name, such as:

```
inGeofence('01a24c5e-1f20-8000-8001-47454f420001' /*Depot*/)
```

The text between `/*` and `*/` is a comment: it shows you which geo object the ID belongs to, and the formula ignores it. A comment counts toward the 480-character limit of a condition.

<figure><img src="../../.gitbook/assets/iot-logic-geo-object-picker-list.png" alt="The geo object picker open, listing the named areas available in the workspace with a search field above them."><figcaption>Choosing a geo object</figcaption></figure>

If the list is empty, the workspace has no geo objects yet, or your role doesn't let you see any of them. First, [create a geo object](../../bdr/geo-objects/create-geo-object.md) in Business Data Repository.

The **Initiate Attribute** node has no geo object button. To use a geo object there, copy the function with its ID from a condition. `geofenceName()` needs no ID.

## What the save checks

When you save a flow, IoT Logic checks every geo object ID in each formula that you added or changed. The ID must belong to a geo object of your workspace, and your role must let you see that geo object. Otherwise the flow doesn't save. See [Why flows won't save](../troubleshooting/flow-wont-save.md#a-geo-object-isnt-found).

IoT Logic always refuses an ID written as a number. Write the ID as text in single quotes.

The check doesn't cover a geo object that someone deletes after the save. Business Data Repository allows the deletion, the flow keeps running, and the function returns nothing from then on. The next time you change that formula, the save refuses the ID.

## Examples

Replace the ID in each example with the ID of one of your geo objects. The geo object button enters it for you.

**Send a command only while a vehicle is inside the depot.** Use this condition in an **IF/THEN Logic** node, with a **Device Action** node on the then branch:

```
inGeofence('01a24c5e-1f20-8000-8001-47454f420001' /*Depot*/)
```

**Notify another system when a vehicle arrives at a customer's site.** Use this condition, with a **Webhook** node on the then branch:

```
enterGeofence('01a24c5e-1f20-8000-8001-47454f420002' /*Customer site*/)
```

**Detect that a vehicle has left the depot:**

```
leaveGeofence('01a24c5e-1f20-8000-8001-47454f420001' /*Depot*/)
```

**Check whether the device is in either of two areas.** Add `?? false` to each function, so that a function that returns nothing counts as `false`:

```
(inGeofence('01a24c5e-1f20-8000-8001-47454f420003' /*North yard*/) ?? false) || (inGeofence('01a24c5e-1f20-8000-8001-47454f420004' /*South yard*/) ?? false)
```

**Ignore a late message when you check for an entry.** A late message is a message that a device stored while it was offline and sent after a newer one. See [Late messages](history.md#late-messages).

```
iot_out_of_order == false && enterGeofence('01a24c5e-1f20-8000-8001-47454f420002' /*Customer site*/)
```

**Store the name of the area that the device is in.** Use this formula in an **Initiate Attribute** node:

```
geofenceName()
```

## Known limits

**The functions check where the device was when it recorded the message.** The answer is about the position in the message, not where the device is now.

**A function returns nothing when it has no answer.** This happens in 3 cases:

* The message has no position. A device can report a sensor reading without a location.
* The geo object doesn't exist anymore.
* IoT Logic couldn't read the geo objects: they didn't answer within one second, or too many reads were running at once.

In an **IF/THEN Logic** node, a condition that returns nothing sends the message to the else branch. In an **Initiate Attribute** node, the attribute is left out. When a function in a longer formula returns nothing, the whole formula stops and returns nothing. In the example with 2 areas, `?? false` prevents that. See [Missing values](missing-values.md).

**An entry or an exit can be lost.** While IoT Logic can't read the geo objects, `enterGeofence` and `leaveGeofence` return nothing. When reading works again, the device is already on the other side of the boundary, so the crossing is never reported.

**A late message can report a crossing that didn't happen.** A device that was offline can send stored messages after a newer one. For a late message, the previous position is the newest position of the device, not the position recorded before it. For example, `enterGeofence` compares a stored position inside the depot with a newer position outside it, and returns `true`. To ignore late messages, add `iot_out_of_order == false &&` before the function. See [Late messages](history.md#late-messages).
