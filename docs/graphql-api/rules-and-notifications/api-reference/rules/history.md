---
tags:
  - reference
  - beta
---

# Rule history

The history of each rule: one event every time a rule turns on or off for an asset, with the device, the message, and the values that met the equations. The `events` query lists the events. It belongs to the `rules` field of the `Query` type: `query { rules { events { ... } } }`.

## Queries

### events

Lists the transitions of the rules' alarms in the caller's workspace, about the assets the caller may read.

```graphql
events(
    filter: RulesRuleEventFilter
    first: Int
    after: String
    last: Int
    before: String
    orderBy: RulesRuleEventOrder = { field: EVENT_TIME, direction: DESC }
  ): RulesRuleEventConnection!
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `filter` | `RulesRuleEventFilter` | Filtering options for the returned events. |
| `first` | `Int` | The first `n` elements from the [paginated list](../../../pagination.md). |
| `after` | `String` | The elements that come after the specified [cursor](../../../pagination.md). |
| `last` | `Int` | The last `n` elements from the [paginated list](../../../pagination.md). |
| `before` | `String` | The elements that come before the specified [cursor](../../../pagination.md). |
| `orderBy` | `RulesRuleEventOrder` | The ordering options for the returned events. |

**Input types:**

<details>

<summary>RulesRuleEventFilter</summary>

Filtering options for events. All criteria are ANDed; each list holds at most 100 ids, and an empty list matches
nothing.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `ruleIds` | `[ID!]` |  |
| `assetIds` | `[ID!]` |  |
| `deviceIds` | `[ID!]` |  |
| `kinds` | [[RulesRuleEventKind](#rulesruleeventkind)!] |  |
| `occurredFrom` | [DateTime](../../../core-api-reference/common.md#datetime) | Events at or after this time. |
| `occurredTo` | [DateTime](../../../core-api-reference/common.md#datetime) | Events at or before this time. |

</details>

<details>

<summary>RulesRuleEventOrder</summary>

Ordering options for events.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `field` | [RulesRuleEventOrderField](#rulesruleeventorderfield) | The standard field to order by. |
| `direction` | [OrderDirection](../../../core-api-reference/common.md#orderdirection)! | The direction to order. |

</details>

**Output types:**

<details>

<summary>RulesRuleEventConnection</summary>

A paginated list of RulesRuleEvent items.

**Implements:** [Connection](../../../core-api-reference/common.md#connection)

| Field | Type | Description |
| ----- | ---- | ----------- |
| `edges` | [[RulesRuleEventEdge](#rulesruleeventedge)!]! | A list of edges. |
| `nodes` | [[RulesRuleEvent](#rulesruleevent)!]! | A list of nodes in the connection (without edge metadata). |
| `pageInfo` | [PageInfo](../../../core-api-reference/common.md#pageinfo)! | Information about the current page. |
| `total` | [CountInfo](../../../core-api-reference/common.md#countinfo) | The total count of items matching the filter. |

</details>

---

## Objects

<a id="rulesruleactivationstats"></a>

### RulesRuleActivationStats

How often a rule's alarm turned on within a period.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `count` | [Long](../../../core-api-reference/common.md#long)! | Activations with an event time at or after `since`. |
| `lastEventTime` | [DateTime](../../../core-api-reference/common.md#datetime) | The event time of the latest of them. Absent when there is none. |

---

<a id="rulesruleevent"></a>

### RulesRuleEvent

One transition of a rule's alarm for an asset: the message that caused it and the values that
satisfied the equations. An activation's id is the key the notification service deduplicates its
notification on; the notification has an id of its own, which `deliveries` gives once it is accepted.

**Implements:** [Node](../../../core-api-reference/common.md#node)

| Field | Type | Description |
| ----- | ---- | ----------- |
| `id` | `ID!` | A globally unique identifier. This ID is opaque and should not be parsed by clients. |
| `kind` | [RulesRuleEventKind](#rulesruleeventkind)! |  |
| `ruleId` | `ID!` |  |
| `ruleTitle` | `String` | The rule's title as it is now, whether or not the rule is deleted; not the title it had when the event was written. Absent when the platform no longer holds the rule. |
| `isRuleDeleted` | `Boolean!` | Whether the rule is deleted; its events stay in the history until the retention removes them. |
| `assetId` | `ID!` | The asset whose alarm changed. |
| `deviceId` | `ID!` | The device whose message caused the transition. |
| `messageId` | [UUID](../../../core-api-reference/common.md#uuid)! | The telemetry message's own id, as the platform's telemetry contract minted it. |
| `eventTime` | [DateTime](../../../core-api-reference/common.md#datetime)! | When the message's event happened; a buffered upload delivers events hours or months old. |
| `mayNotify` | `Boolean!` | Whether the message's delivery allowed a notification: a message received within the module's notification window of its event time does, whether or not the device marked it as buffered; a later one and a replay do not. Only an activation notifies; a deactivation records the same decision. |
| `deliveries` | [[RulesRuleEventDelivery](#rulesruleeventdelivery)!]! | Where the activation's notification went, one entry per channel. Empty for a deactivation, for an activation that may not notify, and for an activation whose hand-off ended before the platform recorded outcomes. |
| `values` | [[RulesEvaluatedValue](#rulesevaluatedvalue)!]! | The values the equations were satisfied with, one per satisfied parameter equation. |
| `sourceEventId` | `String` | The activation in the engine's own terms, carried by its notification as a reference. Absent on a deactivation. |
| `activationCounter` | [Long](../../../core-api-reference/common.md#long) | How many times this rule's alarm has turned on for this asset, this activation included. Absent on a deactivation. |

---

<a id="rulesruleeventdelivery"></a>

### RulesRuleEventDelivery

The hand-off of an activation's notification to one channel.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `channel` | [RulesDeliveryChannel](#rulesdeliverychannel)! |  |
| `status` | [RulesDeliveryStatus](#rulesdeliverystatus)! |  |
| `notificationId` | `ID` | The notification's id, once the channel accepted it. `node(id:)` resolves it as `NotificationsEvent` for a user who may read the notification, for as long as the notification service keeps it, which by default is shorter than the history's retention. |

---

<a id="rulesevaluatedvalue"></a>

### RulesEvaluatedValue

A value an equation was satisfied with and where it came from: the device's own message or another device's.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `field` | `String!` |  |
| `index` | `Int` | The channel, for a field that has one. Absent otherwise. |
| `value` | [RulesValue](rules.md#rulesvalue)! |  |
| `unit` | `String` | The unit as the device's decoder labelled it. Absent when the field carried none. |
| `deviceId` | `ID!` | The device that reported the value. |
| `eventTime` | [DateTime](../../../core-api-reference/common.md#datetime)! | When that device's message happened. |

---

## Inputs

<a id="rulesruleeventfilter"></a>

### RulesRuleEventFilter

Filtering options for events. All criteria are ANDed; each list holds at most 100 ids, and an empty list matches
nothing.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `ruleIds` | `[ID!]` |  |
| `assetIds` | `[ID!]` |  |
| `deviceIds` | `[ID!]` |  |
| `kinds` | [[RulesRuleEventKind](#rulesruleeventkind)!] |  |
| `occurredFrom` | [DateTime](../../../core-api-reference/common.md#datetime) | Events at or after this time. |
| `occurredTo` | [DateTime](../../../core-api-reference/common.md#datetime) | Events at or before this time. |

---

<a id="rulesruleeventorder"></a>

### RulesRuleEventOrder

Ordering options for events.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `field` | [RulesRuleEventOrderField](#rulesruleeventorderfield) | The standard field to order by. |
| `direction` | [OrderDirection](../../../core-api-reference/common.md#orderdirection)! | The direction to order. |

---

## Enums

<a id="rulesdeliverychannel"></a>

### RulesDeliveryChannel

Where a rule's notification can go.

| Value | Description |
| ----- | ----------- |
| `NOTIFICATIONS` | The notification service, which delivers to the users of the workspace who may read the asset. |

---

<a id="rulesdeliverystatus"></a>

### RulesDeliveryStatus

How the hand-off of a notification stands. It says nothing of who received the notification.

| Value | Description |
| ----- | ----------- |
| `PENDING` | Not yet accepted: the platform repeats the hand-off. |
| `ACCEPTED` | The channel took the notification. |
| `GIVEN_UP` | No hand-off succeeded within the platform's bound, and the platform stopped repeating it. A hand-off under way at that moment can still succeed, and the status is then `ACCEPTED`. |

---

<a id="rulesruleeventkind"></a>

### RulesRuleEventKind

The two transitions of an alarm.

**Values:** `ACTIVATION`, `DEACTIVATION`

---

<a id="rulesruleeventorderfield"></a>

### RulesRuleEventOrderField

Fields available for ordering events. Within one event time the id breaks the tie.

| Value | Description |
| ----- | ----------- |
| `EVENT_TIME` | Order by the event's time. |

---

## Pagination types

<a id="rulesruleeventconnection"></a>

### RulesRuleEventConnection

A paginated list of RulesRuleEvent items.

**Implements:** [Connection](../../../core-api-reference/common.md#connection)

| Field | Type | Description |
| ----- | ---- | ----------- |
| `edges` | [[RulesRuleEventEdge](#rulesruleeventedge)!]! | A list of edges. |
| `nodes` | [[RulesRuleEvent](#rulesruleevent)!]! | A list of nodes in the connection (without edge metadata). |
| `pageInfo` | [PageInfo](../../../core-api-reference/common.md#pageinfo)! | Information about the current page. |
| `total` | [CountInfo](../../../core-api-reference/common.md#countinfo) | The total count of items matching the filter. |

---

<a id="rulesruleeventedge"></a>

### RulesRuleEventEdge

An edge in the RulesRuleEvent connection.

**Implements:** [Edge](../../../core-api-reference/common.md#edge)

| Field | Type | Description |
| ----- | ---- | ----------- |
| `cursor` | `String!` | An opaque cursor for this edge. |
| `node` | [RulesRuleEvent](#rulesruleevent)! | The event at the end of the edge. |

---

## See also

* [Pagination](../../../pagination.md)
* [Filtering and sorting](../../../filtering-and-sorting/README.md)
* [Error handling](../../../error-handling.md)
* [Optimistic locking](../../../optimistic-locking.md)
* [Limits](../../../limits.md)
