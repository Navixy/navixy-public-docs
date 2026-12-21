---
tags:
  - reference
  - beta
---

# Time zones

The time zone of a point, returned as an ID from the IANA time zone database. The query belongs to the `geo` field of the `Query` type: `query { geo { timeZones { ... } } }`.

## Queries

### timeZones

The time zone of each point, in the order of `points`. At most 100 points; split a longer list
  into several calls. A point at sea is in the nautical zone of its longitude, and a point in a
  country's waters in that country's zone. Where the boundaries overlap, in a few disputed areas,
  the answer is the zone whose id sorts first, such as `Asia/Shanghai` rather than `Asia/Urumqi`.
  NOT_FOUND means the point lies in no zone of the boundaries.

```graphql
timeZones(
    points: [GisPointInput!]!
  ): [GisTimeZoneResult!]!
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `points` | `[GisPointInput!]!` | The points to look up. |

**Input types:**

<details>

<summary>GisPointInput</summary>

A point of the map.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `lat` | [Latitude](../../core-api-reference/common.md#latitude)! |  |
| `lng` | [Longitude](../../core-api-reference/common.md#longitude)! |  |

</details>

**Output types:**

<details>

<summary>GisTimeZoneResult</summary>

The time zone of one point.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `timeZone` | [GisTimeZone](#gistimezone) | The time zone. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the point was not looked up. Set only when `status` is REFUSED. |

</details>

---

## Objects

<a id="gistimezoneresult"></a>

### GisTimeZoneResult

The time zone of one point.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `timeZone` | [GisTimeZone](#gistimezone) | The time zone. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the point was not looked up. Set only when `status` is REFUSED. |

---

<a id="gistimezone"></a>

### GisTimeZone

The time zone that holds a point. It holds no offset: read the offset at any instant from `zone`
with a time zone database, such as `java.time` or the browser's `Intl`. Show `attribution`
wherever the zone is shown.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `zone` | `String!` | The zone's id in the IANA time zone database, such as `Europe/Berlin`. At sea it is a nautical zone such as `Etc/GMT+3`, whose sign is POSIX's: `Etc/GMT+3` is three hours behind UTC. |
| `source` | [GisSource](addresses.md#gissource)! | The data the zone comes from. More values may come. |
| `attribution` | [GisAttribution](addresses.md#gisattribution)! | The credit a display of the zone needs. More values may come. |
| `storage` | [GisStoragePolicy](addresses.md#gisstoragepolicy)! | How long the caller may store the zone. More values may come. |

---

## See also

* [Pagination](../../pagination.md)
* [Filtering and sorting](../../filtering-and-sorting/README.md)
* [Error handling](../../error-handling.md)
* [Optimistic locking](../../optimistic-locking.md)
* [Limits](../../limits.md)
