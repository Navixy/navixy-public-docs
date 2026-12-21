---
tags:
  - reference
  - beta
---

# Roads and speed limits

The road nearest to a point with its speed limit, and the roads along a track with the intervals where the speed was over the limit. The queries belong to the `geo` field of the `Query` type: `query { geo { nearestRoads { ... } } }`.

## Queries

### nearestRoads

The road a car may use that lies nearest to each point, in the order of `points`. At most 100
  points; split a longer list into several calls. The road may lie far from the point:
  `distance` says how far.

```graphql
nearestRoads(
    points: [GisPointInput!]!
  ): [GisNearestRoadResult!]!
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

<summary>GisNearestRoadResult</summary>

The nearest road of one point.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `road` | [GisNearestRoad](#gisnearestroad) | The road. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the point was not looked up. Set only when `status` is REFUSED. |

</details>

---

### roadsAlongTrack

The road a car may use that the engine's map matching put each point of a track on: one result
  per point after the context, in input order, and the runs of points over the limit when the
  query selects `speeding`. A point's result depends on the points beside it, since the engine
  matches them together. NOT_FOUND means the engine left the point unmatched or found no path a
  car may use through the track.

  A call takes one window of the engine: at most 500 points with the context, whose straight
  steps, the great-circle distances between neighbouring points, add up to at most 100 km. A
  point at zero latitude or longitude counts in no step, and two points more than 100 km apart
  still make one window. A longer track fails the field with VALIDATION_ERROR naming
  `track.points`, and the service is not asked. Split it, and pass the last points of each call,
  up to five, as the next call's `context`, which are neither answered nor counted.

```graphql
roadsAlongTrack(
    track: GisTrackInput!
  ): GisRoadsAlongTrack! @dataClass(class: PERSONAL)
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `track` | `GisTrackInput!` | The track to match. |

**Input types:**

<details>

<summary>GisTrackInput</summary>

A track to match to the roads.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `points` | [[GisTrackPointInput](#gistrackpointinput)!]! | The points in the order the vehicle passed them, the context first. One window: see the field. |
| `context` | `Int!` | How many of the first points only shape the match: sent, but neither answered nor counted. From 0 to 5, and fewer than the points. A client that splits a track passes the last points of its previous call here. A context point is not used when a straight step between it and the first point answered is longer than 2 km. |
| `searchRadius` | `Int!` | How far from a point the engine looks for its road, in whole metres: from 5 to 200. An engine may refuse a radius over 100 m, and then every point is refused as INVALID_INPUT. |
| `tolerance` | [GisSpeedToleranceInput](#gisspeedtoleranceinput) | How far over a road's limit a speed may go before it counts as speeding. Absent: no tolerance. |
| `minSpeedingDuration` | [Duration](../../core-api-reference/common.md#duration) | The shortest interval `speeding` answers, unless it is open; zero or more. Absent: every interval. A client that splits a track into calls leaves it out and applies its own minimum to the joined intervals, since an interval at the start of a call may go on with the open one of the call before. |

</details>

<details>

<summary>GisTrackPointInput</summary>

A point of a track.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `lat` | [Latitude](../../core-api-reference/common.md#latitude)! |  |
| `lng` | [Longitude](../../core-api-reference/common.md#longitude)! |  |
| `time` | [DateTime](../../core-api-reference/common.md#datetime) | When the vehicle was at the point. Every point has a time, or none has. A time earlier than the time of the point before it fails the field; equal times are taken. |
| `speed` | `Float` | The speed the device reported, in km/h, 0 or more. Absent: the point is not checked for speeding. No speed is computed from times and distances. |

</details>

<details>

<summary>GisSpeedToleranceInput</summary>

The threshold of speeding is the limit plus `absolute` plus the limit times `relative`.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `absolute` | `Float!` | In km/h, 0 or more. |
| `relative` | `Float!` | A share of the limit, 0 or more: 0.1 is ten per cent. |

</details>

**Output types:**

<details>

<summary>GisRoadsAlongTrack</summary>

The roads along one track.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `points` | [[GisTrackRoadResult](#gistrackroadresult)!]! | One result per point after the context, in input order. |
| `speeding` | [[GisSpeedingInterval](#gisspeedinginterval)!]! | The runs of points over the same limit, in track order, built from the points of this call only. Needs a time at every point: selecting it for a track without times fails the field with VALIDATION_ERROR naming `track.points`. |

</details>

---

## Objects

<a id="gisnearestroadresult"></a>

### GisNearestRoadResult

The nearest road of one point.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `road` | [GisNearestRoad](#gisnearestroad) | The road. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the point was not looked up. Set only when `status` is REFUSED. |

---

<a id="gisnearestroad"></a>

### GisNearestRoad

The road a car may use that lies nearest to a point, as the engine's map knows it. Show
`attribution` wherever the road is shown.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `wayId` | [Long](../../core-api-reference/common.md#long)! | The id of the road's way in OpenStreetMap. |
| `roadClass` | [GisRoadClass](#gisroadclass)! | The class of the road. |
| `names` | `[String!]!` | The road's names as the map lists them, its route numbers among them. |
| `speedLimit` | [GisSpeedLimit](#gisspeedlimit) | Null when no limit is known. The same in both directions: a sign for one direction only is not read. |
| `point` | [GisPoint](addresses.md#gispoint)! | The point of the road nearest to the input. |
| `distance` | `Int!` | The straight distance from the input to `point`, in whole metres. |
| `source` | [GisSource](addresses.md#gissource)! | The data the road comes from. More values may come. |
| `attribution` | [GisAttribution](addresses.md#gisattribution)! | The credit a display of the road needs. More values may come. |
| `storage` | [GisStoragePolicy](addresses.md#gisstoragepolicy)! | How long the caller may store the road. More values may come. |

---

<a id="gisspeedlimit"></a>

### GisSpeedLimit

A road's speed limit and where it comes from.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `speed` | `Int` | The limit in whole km/h; a sign over 140 reads as 140. Null when the road's sign sets no limit, such as OpenStreetMap's `maxspeed=none`. |
| `source` | [GisSpeedLimitSource](#gisspeedlimitsource)! | Where the limit comes from. More values may come. |

---

<a id="gisroadsalongtrack"></a>

### GisRoadsAlongTrack

The roads along one track.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `points` | [[GisTrackRoadResult](#gistrackroadresult)!]! | One result per point after the context, in input order. |
| `speeding` | [[GisSpeedingInterval](#gisspeedinginterval)!]! | The runs of points over the same limit, in track order, built from the points of this call only. Needs a time at every point: selecting it for a track without times fails the field with VALIDATION_ERROR naming `track.points`. |

---

<a id="gistrackroadresult"></a>

### GisTrackRoadResult

The road of one point of a track.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `road` | [GisTrackRoad](#gistrackroad) | The road. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the point was not looked up. Set only when `status` is REFUSED. |

---

<a id="gistrackroad"></a>

### GisTrackRoad

The road a car may use that the engine's map matching put a point of a track on, as the
engine's map knows it. Show `attribution` wherever the road is shown.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `wayId` | [Long](../../core-api-reference/common.md#long)! | The id of the road's way in OpenStreetMap. |
| `roadClass` | [GisRoadClass](#gisroadclass)! | The class of the road. |
| `names` | `[String!]!` | The road's names as the map lists them, its route numbers among them. |
| `speedLimit` | [GisSpeedLimit](#gisspeedlimit) | Null when no limit is known. The same in both directions: a sign for one direction only is not read. |
| `point` | [GisPoint](addresses.md#gispoint)! | The point of the road the engine matched the input to, not always on the nearest road. |
| `distance` | `Int!` | The straight distance from the input to `point`, in whole metres. |
| `match` | [GisTrackMatch](#gistrackmatch)! | How the engine placed the point. |
| `excess` | `Float` | By how much the speed was over the limit plus the tolerance, in km/h. Null when it was not over, when the point has no speed, or when the road has no limit in km/h. A limit holds in both directions, so on a road whose signs differ by direction speeding can be missed, or reported where the vehicle's own sign differs. On a road posted over 140 km/h, whose limit reads 140, a speed between 140 and the sign counts as over. |
| `source` | [GisSource](addresses.md#gissource)! | The data the road comes from. More values may come. |
| `attribution` | [GisAttribution](addresses.md#gisattribution)! | The credit a display of the road needs. More values may come. |
| `storage` | [GisStoragePolicy](addresses.md#gisstoragepolicy)! | How long the caller may store the road. More values may come. |

---

<a id="gisspeedinginterval"></a>

### GisSpeedingInterval

A run of points of a track whose speed was over the same limit. Show `attribution` wherever the
interval is shown.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `first` | `Int!` | The position in `points` of the first point over the limit, from 0. |
| `last` | `Int!` | The position in `points` of the last point over the limit, from 0. |
| `start` | [DateTime](../../core-api-reference/common.md#datetime)! | The time of the first point over. |
| `end` | [DateTime](../../core-api-reference/common.md#datetime)! | The time of the last point over; equal to `start` for an interval of one point. |
| `duration` | [Duration](../../core-api-reference/common.md#duration)! | From `start` to `end`. |
| `limit` | [GisSpeedLimit](#gisspeedlimit)! | The limit the speed was over. Its `speed` is always set. |
| `largestExcess` | `Float!` | The largest excess of the interval's points over the limit plus the tolerance, in km/h. |
| `largestDistance` | `Int!` | The largest distance of the interval's points from their road, in whole metres: a large one tells a poor match. |
| `open` | `Boolean!` | Whether the interval reaches the last point of the track. The vehicle was then still over the limit at the end of what was sent, so `end` is the time of the last point, not the end of the speeding. An open interval is answered whatever `minSpeedingDuration`. A client that splits a track into calls leaves out `minSpeedingDuration`, joins an open interval with the next call's interval whose `first` is 0, when both name the same limit and the straight step between their points is at most 2 km, and applies its own minimum to the joined intervals. |
| `attribution` | [GisAttribution](addresses.md#gisattribution)! | The credit a display of the interval needs, the same as its roads'. More values may come. |

---

## Inputs

<a id="gistrackinput"></a>

### GisTrackInput

A track to match to the roads.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `points` | [[GisTrackPointInput](#gistrackpointinput)!]! | The points in the order the vehicle passed them, the context first. One window: see the field. |
| `context` | `Int!` | How many of the first points only shape the match: sent, but neither answered nor counted. From 0 to 5, and fewer than the points. A client that splits a track passes the last points of its previous call here. A context point is not used when a straight step between it and the first point answered is longer than 2 km. |
| `searchRadius` | `Int!` | How far from a point the engine looks for its road, in whole metres: from 5 to 200. An engine may refuse a radius over 100 m, and then every point is refused as INVALID_INPUT. |
| `tolerance` | [GisSpeedToleranceInput](#gisspeedtoleranceinput) | How far over a road's limit a speed may go before it counts as speeding. Absent: no tolerance. |
| `minSpeedingDuration` | [Duration](../../core-api-reference/common.md#duration) | The shortest interval `speeding` answers, unless it is open; zero or more. Absent: every interval. A client that splits a track into calls leaves it out and applies its own minimum to the joined intervals, since an interval at the start of a call may go on with the open one of the call before. |

---

<a id="gistrackpointinput"></a>

### GisTrackPointInput

A point of a track.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `lat` | [Latitude](../../core-api-reference/common.md#latitude)! |  |
| `lng` | [Longitude](../../core-api-reference/common.md#longitude)! |  |
| `time` | [DateTime](../../core-api-reference/common.md#datetime) | When the vehicle was at the point. Every point has a time, or none has. A time earlier than the time of the point before it fails the field; equal times are taken. |
| `speed` | `Float` | The speed the device reported, in km/h, 0 or more. Absent: the point is not checked for speeding. No speed is computed from times and distances. |

---

<a id="gisspeedtoleranceinput"></a>

### GisSpeedToleranceInput

The threshold of speeding is the limit plus `absolute` plus the limit times `relative`.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `absolute` | `Float!` | In km/h, 0 or more. |
| `relative` | `Float!` | A share of the limit, 0 or more: 0.1 is ten per cent. |

---

## Enums

<a id="gisroadclass"></a>

### GisRoadClass

The class of a road, as the engine classes the ways of OpenStreetMap.

| Value | Description |
| ----- | ----------- |
| `MOTORWAY` |  |
| `TRUNK` |  |
| `PRIMARY` |  |
| `SECONDARY` |  |
| `TERTIARY` |  |
| `UNCLASSIFIED` |  |
| `RESIDENTIAL` |  |
| `SERVICE` | Service roads, tracks, parking aisles, living streets and the like. |

---

<a id="gisspeedlimitsource"></a>

### GisSpeedLimitSource

Where a speed limit comes from.

| Value | Description |
| ----- | ----------- |
| `POSTED` | A sign: the road's `maxspeed` in OpenStreetMap. A sign for one direction only is not read, so a road with only such signs has no known limit. |

---

<a id="gistrackmatch"></a>

### GisTrackMatch

How the engine placed a point of a track on its road.

| Value | Description |
| ----- | ----------- |
| `MATCHED` | The engine matched the point itself. |
| `INTERPOLATED` | The engine left the point out of its matching, as it does for a point close to the one before it, and placed it on the matched path between its neighbours. |

---

## See also

* [Pagination](../../pagination.md)
* [Filtering and sorting](../../filtering-and-sorting/README.md)
* [Error handling](../../error-handling.md)
* [Optimistic locking](../../optimistic-locking.md)
* [Limits](../../limits.md)
