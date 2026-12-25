---
description: >-
  Reference for trips and stops: timelines derived from the message archive, the
  segmentation policy that cuts them, and the options that shape returned
  points.
tags:
  - reference
  - beta
---

# Trips and stops

Trips and stops derived from the message archive on read, with the segmentation policy and point options that shape them.

## Queries

### deviceTimeline

Trips and stops of one device over a window.

  `segmentation` applies only to devices that carry no policy of their own; the result reports
  which policy actually applied.

  Fails with `VALIDATION_ERROR`, before any data is read, when `from` is not before `to` (field
  `to`), when `options.maxPoints` is zero or negative (field `options.maxPoints`), or when
  `segmentation` holds an invalid value (`TrackingSegmentationInput`). The check does not depend on the device: an
  invalid request fails the same way for a device the caller cannot see.

```graphql
deviceTimeline(
    deviceId: ID!
    from: DateTime!
    to: DateTime!
    segmentation: TrackingSegmentationInput
    options: TrackingTrackOptions
  ): TrackingTimeline
    @requires(product: "bdr", resource: "bdr.device", action: "read")
    @requires(product: "tracking")
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `deviceId` | `ID!` |  |
| `from` | [DateTime](../../core-api-reference/common.md#datetime)! |  |
| `to` | [DateTime](../../core-api-reference/common.md#datetime)! |  |
| `segmentation` | `TrackingSegmentationInput` |  |
| `options` | `TrackingTrackOptions` |  |

**Input types:**

<details>

<summary>TrackingSegmentationInput</summary>

How a device's message stream is cut into trips and stops.

Two consecutive points of the requested `TrackingTrackOptions.fitness` that lie more than 25 hours apart are never
joined: no trip runs through the silence between them, and no `distance` counts a leg across it. A trip or stop whose
last point is followed by such a gap, or by more than 25 hours without a point up to the end of what the answer covers,
ends at that last point. When the points before such a gap or such an end finish with a still tail shorter than
`minStopDuration`, the tail is no stop: a trip before it ends at its last moving point and holds the events of the
tail's messages, which are later than its `endedAt`. Points that such gaps cut off and that hold only a still period
shorter than `minStopDuration` give no trip or stop, and their messages belong to none. Messages after the last point
before a gap and before the next point belong to no trip or stop.
The same messages can split differently under another `fitness`, since only points of the requested fitness count.

Resolution order per device: the device's own policy, else the policy supplied with the request,
else the platform default. `TrackingSegmentationApplied.source` reports which one was used, so a
caller never has to guess whether its request-level policy took effect.

The platform default is a deployment setting, the same one the live `motion` status is folded
with, so a timeline and `TrackingDeviceState.motion` use one stop policy unless a request overrides
it.

Values are validated before any data is read: a non-positive `minStopDuration`, or a negative or
non-finite `stopRadius` or `movingSpeedThreshold`, fails with `VALIDATION_ERROR` naming the field
(`segmentation.minStopDuration`, `segmentation.stopRadius`, `segmentation.movingSpeedThreshold`).
Zero is accepted for `stopRadius` and `movingSpeedThreshold`.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `minStopDuration` | [Duration](../../core-api-reference/common.md#duration) | How long a device must stay put before the pause counts as a stop and cuts the trip. A shorter pause is neither: it appears in no `stops` entry and the trip runs through it. Longer than the window, no pause qualifies: `stops` is empty, and the movement on each side of two points more than 25 hours apart is one trip (see `TrackingSegmentationInput`), so a window without such a gap holds one trip. A window without movement yields no trip either way, and a server-side cut (`TrackingTimeline.continueFrom`) still splits the answer. Must be positive. |
| `stopRadius` | `Float` | Radius, metres, within which points count as the same place rather than movement. Not negative. |
| `movingSpeedThreshold` | `Float` | Speed at or below which the device counts as not moving, km/h. Not negative. |

</details>

<details>

<summary>TrackingTrackOptions</summary>

| Field | Type | Description |
| ----- | ---- | ----------- |
| `fitness` | [[TrackingFitness](state/README.md#trackingfitness)!] | Which points to include. Defaults to `[GNSS, NETWORK]`. Adding `LAST_KNOWN` puts the repeated last position on the map, which is where it belongs; it never enters `distance`, whatever this argument says, because a stop in a tunnel would otherwise read as a trip. |
| `includePoints` | `Boolean` | Return the points of each trip, not just its summary. Off by default — points dominate the payload. |
| `maxPoints` | `Int` | Thin each trip's polyline to at most this many points (Douglas–Peucker). Null disables thinning; zero or negative fails with `VALIDATION_ERROR`. |
| `readingCodes` | [[Code](../../core-api-reference/common.md#code)!] | Include these readings on every point. |
| `eventCodes` | [[Code](../../core-api-reference/common.md#code)!] | Include only these event codes on segments and points. Empty list — the default — includes none; null includes all, which is rarely what a caller wants: a level alarm re-fires in every message while it holds, so a day of a stuck input is thousands of identical objects. The service collapses a repeated level alarm into one event with `since` set; this argument is the second lever. |
| `snapToRoad` | `Boolean` | Move each point of fitness `GNSS` onto the road the vehicle drove on, as map matching over OpenStreetMap roads places it. A point that map matching places on no road a car may use stays where the device reported it, and so does a point of another fitness. Only a point's `point` changes: its time, speed, heading and other fields stay, and so do the number of points, the trips' `startPoint`, `endPoint` and figures, the stops and the events. Takes effect only with `includePoints`. `TrackingTimeline.snapToRoad` says whether it applied. Points the lookup refused stay as reported, and that is never an error of the answer. Each point looked up counts toward the workspace's daily allowance of snapping to roads, and the lookup makes the answer slower. A display of snapped points credits "© OpenStreetMap contributors". |
| `speeding` | `Boolean` | Check each trip for speeding: compare the speed each point of fitness `GNSS` reports with the speed limit of the road that map matching over OpenStreetMap roads places it on. `TrackingTrack.speeding` holds the runs over a limit. Any speed over the limit counts, for any length of time. Takes effect only with `includePoints`, and checks the points that `maxPoints` leaves, as the device reported them, also with `snapToRoad`. A refusal of the lookup is never an error of the answer: `TrackingTrackSpeeding.status` says it. Each point looked up counts toward the workspace's daily allowance of snapping to roads, on its own beside `snapToRoad`, and the lookup makes the answer slower. A display of the limits or the road names credits "© OpenStreetMap contributors". |

</details>

**Output types:**

<details>

<summary>TrackingTimeline</summary>

Trips and stops of one device over a window, plus the policy that produced them.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `device` | [Device](../../business-data-repository/api-reference/devices/README.md#device)! |  |
| `from` | [DateTime](../../core-api-reference/common.md#datetime)! | Start of the requested window: the instant of the `from` argument, in UTC. |
| `to` | [DateTime](../../core-api-reference/common.md#datetime)! | End of the requested window: the instant of the `to` argument, in UTC. The answer covers the window up to `continueFrom` when that is set, and otherwise up to the earlier of `to` and the current time. |
| `segmentation` | [TrackingSegmentationApplied](#trackingsegmentationapplied)! |  |
| `snapToRoad` | [TrackingSnapToRoadStatus](#trackingsnaptoroadstatus) | Whether the points of `tracks` were snapped to roads, as `TrackingTrackOptions.snapToRoad` asked. Null when the request did not ask for it, or asked for no points. |
| `tracks` | [[TrackingTrack](#trackingtrack)!]! |  |
| `stops` | [[TrackingStop](#trackingstop)!]! |  |
| `totalDistance` | `Float!` | Sum of `TrackingTrack.distance`, km. |
| `totalDrivingTime` | [Duration](../../core-api-reference/common.md#duration)! | Sum of trip durations. |
| `totalStopTime` | [Duration](../../core-api-reference/common.md#duration)! | Sum of stop durations, an unfinished stop counted per `TrackingStop.duration` — which bounds it by what this answer covers, not by `to`, when `continueFrom` is set. Stable for a `to` in the past; grows between calls for a `to` in the future, for the same reason. |
| `continueFrom` | [DateTime](../../core-api-reference/common.md#datetime) | Where the answer stops when a server-side budget cut the window short — pass it back as the next call's `from`. Null means the whole window was covered. Figures summed across the pages of a cut window equal a one-page answer only in the cases listed on `TrackingTrack`; otherwise the still period crossing a cut, and the trips beside it, can be classified and measured differently, and a trip or stop whose last point is followed by more than 25 hours without a point runs on to a cut at most 25 hours after that point. A cursor rather than a boolean flag: truncation can land inside a stop, or leave `tracks` empty with only `stops` cut, and then "continue from the last segment's end" names nothing. The budget itself exists because segmentation re-reads the window's raw points on every call. |
| `readingSeries` | [[TrackingReadingSeries](#trackingreadingseries)!]! | The readings of `TrackingTrackOptions.readingCodes` on the points `tracks` holds, as series: one per code, channel, unit and value kind, in time order. Empty unless the query sets `includePoints` and `readingCodes`. Holds readings of the kinds in `TrackingSeriesKind` only; the others stay in `tracks.points.readings`. A series reads the same points as `tracks.points`, so `maxPoints` thins it as well. |

</details>

---

### assetTimeline

Trips and stops of an asset over a window, per device.
  An asset with several devices yields one timeline per device — the same no-merge rule as state.

  Validated as `deviceTimeline` is, including for an asset without devices, which would otherwise
  answer `[]`.

```graphql
assetTimeline(
    assetId: ID!
    from: DateTime!
    to: DateTime!
    segmentation: TrackingSegmentationInput
    options: TrackingTrackOptions
  ): [TrackingTimeline!]!
    @requires(product: "bdr", resource: "bdr.asset", action: "read")
    @requires(product: "tracking")
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `assetId` | `ID!` |  |
| `from` | [DateTime](../../core-api-reference/common.md#datetime)! |  |
| `to` | [DateTime](../../core-api-reference/common.md#datetime)! |  |
| `segmentation` | `TrackingSegmentationInput` |  |
| `options` | `TrackingTrackOptions` |  |

**Input types:**

<details>

<summary>TrackingSegmentationInput</summary>

How a device's message stream is cut into trips and stops.

Two consecutive points of the requested `TrackingTrackOptions.fitness` that lie more than 25 hours apart are never
joined: no trip runs through the silence between them, and no `distance` counts a leg across it. A trip or stop whose
last point is followed by such a gap, or by more than 25 hours without a point up to the end of what the answer covers,
ends at that last point. When the points before such a gap or such an end finish with a still tail shorter than
`minStopDuration`, the tail is no stop: a trip before it ends at its last moving point and holds the events of the
tail's messages, which are later than its `endedAt`. Points that such gaps cut off and that hold only a still period
shorter than `minStopDuration` give no trip or stop, and their messages belong to none. Messages after the last point
before a gap and before the next point belong to no trip or stop.
The same messages can split differently under another `fitness`, since only points of the requested fitness count.

Resolution order per device: the device's own policy, else the policy supplied with the request,
else the platform default. `TrackingSegmentationApplied.source` reports which one was used, so a
caller never has to guess whether its request-level policy took effect.

The platform default is a deployment setting, the same one the live `motion` status is folded
with, so a timeline and `TrackingDeviceState.motion` use one stop policy unless a request overrides
it.

Values are validated before any data is read: a non-positive `minStopDuration`, or a negative or
non-finite `stopRadius` or `movingSpeedThreshold`, fails with `VALIDATION_ERROR` naming the field
(`segmentation.minStopDuration`, `segmentation.stopRadius`, `segmentation.movingSpeedThreshold`).
Zero is accepted for `stopRadius` and `movingSpeedThreshold`.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `minStopDuration` | [Duration](../../core-api-reference/common.md#duration) | How long a device must stay put before the pause counts as a stop and cuts the trip. A shorter pause is neither: it appears in no `stops` entry and the trip runs through it. Longer than the window, no pause qualifies: `stops` is empty, and the movement on each side of two points more than 25 hours apart is one trip (see `TrackingSegmentationInput`), so a window without such a gap holds one trip. A window without movement yields no trip either way, and a server-side cut (`TrackingTimeline.continueFrom`) still splits the answer. Must be positive. |
| `stopRadius` | `Float` | Radius, metres, within which points count as the same place rather than movement. Not negative. |
| `movingSpeedThreshold` | `Float` | Speed at or below which the device counts as not moving, km/h. Not negative. |

</details>

<details>

<summary>TrackingTrackOptions</summary>

| Field | Type | Description |
| ----- | ---- | ----------- |
| `fitness` | [[TrackingFitness](state/README.md#trackingfitness)!] | Which points to include. Defaults to `[GNSS, NETWORK]`. Adding `LAST_KNOWN` puts the repeated last position on the map, which is where it belongs; it never enters `distance`, whatever this argument says, because a stop in a tunnel would otherwise read as a trip. |
| `includePoints` | `Boolean` | Return the points of each trip, not just its summary. Off by default — points dominate the payload. |
| `maxPoints` | `Int` | Thin each trip's polyline to at most this many points (Douglas–Peucker). Null disables thinning; zero or negative fails with `VALIDATION_ERROR`. |
| `readingCodes` | [[Code](../../core-api-reference/common.md#code)!] | Include these readings on every point. |
| `eventCodes` | [[Code](../../core-api-reference/common.md#code)!] | Include only these event codes on segments and points. Empty list — the default — includes none; null includes all, which is rarely what a caller wants: a level alarm re-fires in every message while it holds, so a day of a stuck input is thousands of identical objects. The service collapses a repeated level alarm into one event with `since` set; this argument is the second lever. |
| `snapToRoad` | `Boolean` | Move each point of fitness `GNSS` onto the road the vehicle drove on, as map matching over OpenStreetMap roads places it. A point that map matching places on no road a car may use stays where the device reported it, and so does a point of another fitness. Only a point's `point` changes: its time, speed, heading and other fields stay, and so do the number of points, the trips' `startPoint`, `endPoint` and figures, the stops and the events. Takes effect only with `includePoints`. `TrackingTimeline.snapToRoad` says whether it applied. Points the lookup refused stay as reported, and that is never an error of the answer. Each point looked up counts toward the workspace's daily allowance of snapping to roads, and the lookup makes the answer slower. A display of snapped points credits "© OpenStreetMap contributors". |
| `speeding` | `Boolean` | Check each trip for speeding: compare the speed each point of fitness `GNSS` reports with the speed limit of the road that map matching over OpenStreetMap roads places it on. `TrackingTrack.speeding` holds the runs over a limit. Any speed over the limit counts, for any length of time. Takes effect only with `includePoints`, and checks the points that `maxPoints` leaves, as the device reported them, also with `snapToRoad`. A refusal of the lookup is never an error of the answer: `TrackingTrackSpeeding.status` says it. Each point looked up counts toward the workspace's daily allowance of snapping to roads, on its own beside `snapToRoad`, and the lookup makes the answer slower. A display of the limits or the road names credits "© OpenStreetMap contributors". |

</details>

**Output types:**

<details>

<summary>TrackingTimeline</summary>

Trips and stops of one device over a window, plus the policy that produced them.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `device` | [Device](../../business-data-repository/api-reference/devices/README.md#device)! |  |
| `from` | [DateTime](../../core-api-reference/common.md#datetime)! | Start of the requested window: the instant of the `from` argument, in UTC. |
| `to` | [DateTime](../../core-api-reference/common.md#datetime)! | End of the requested window: the instant of the `to` argument, in UTC. The answer covers the window up to `continueFrom` when that is set, and otherwise up to the earlier of `to` and the current time. |
| `segmentation` | [TrackingSegmentationApplied](#trackingsegmentationapplied)! |  |
| `snapToRoad` | [TrackingSnapToRoadStatus](#trackingsnaptoroadstatus) | Whether the points of `tracks` were snapped to roads, as `TrackingTrackOptions.snapToRoad` asked. Null when the request did not ask for it, or asked for no points. |
| `tracks` | [[TrackingTrack](#trackingtrack)!]! |  |
| `stops` | [[TrackingStop](#trackingstop)!]! |  |
| `totalDistance` | `Float!` | Sum of `TrackingTrack.distance`, km. |
| `totalDrivingTime` | [Duration](../../core-api-reference/common.md#duration)! | Sum of trip durations. |
| `totalStopTime` | [Duration](../../core-api-reference/common.md#duration)! | Sum of stop durations, an unfinished stop counted per `TrackingStop.duration` — which bounds it by what this answer covers, not by `to`, when `continueFrom` is set. Stable for a `to` in the past; grows between calls for a `to` in the future, for the same reason. |
| `continueFrom` | [DateTime](../../core-api-reference/common.md#datetime) | Where the answer stops when a server-side budget cut the window short — pass it back as the next call's `from`. Null means the whole window was covered. Figures summed across the pages of a cut window equal a one-page answer only in the cases listed on `TrackingTrack`; otherwise the still period crossing a cut, and the trips beside it, can be classified and measured differently, and a trip or stop whose last point is followed by more than 25 hours without a point runs on to a cut at most 25 hours after that point. A cursor rather than a boolean flag: truncation can land inside a stop, or leave `tracks` empty with only `stops` cut, and then "continue from the last segment's end" names nothing. The budget itself exists because segmentation re-reads the window's raw points on every call. |
| `readingSeries` | [[TrackingReadingSeries](#trackingreadingseries)!]! | The readings of `TrackingTrackOptions.readingCodes` on the points `tracks` holds, as series: one per code, channel, unit and value kind, in time order. Empty unless the query sets `includePoints` and `readingCodes`. Holds readings of the kinds in `TrackingSeriesKind` only; the others stay in `tracks.points.readings`. A series reads the same points as `tracks.points`, so `maxPoints` thins it as well. |

</details>

---

## Objects

<a id="trackingsegmentationapplied"></a>

### TrackingSegmentationApplied

The segmentation policy that actually produced the result, and where it came from.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `minStopDuration` | [Duration](../../core-api-reference/common.md#duration)! |  |
| `stopRadius` | `Float!` |  |
| `movingSpeedThreshold` | `Float!` |  |
| `source` | [TrackingSegmentationSource](#trackingsegmentationsource)! |  |

---

<a id="trackingtrack"></a>

### TrackingTrack

A trip — a movement segment between two stops.

`id` identifies the trip **within one response**, nothing more. It is a hash over the device, the
request's parameters and the segment's bounds, so an identical request reproduces it, and any
change to the window or the segmentation policy does not. The device is part of the hash because
`assetTimeline` returns one timeline per device from a single request: two trackers on the same
vehicle, parked together, produce trips with identical bounds, and without the device in the hash
a UI holding a selection by id would highlight both.

Nothing stores it, `Query.node` does not resolve it, and no query takes it as an argument — use it
to correlate a trip with a client-side selection inside a single answer, not to link to a trip
later.

`endedAt` is the last point's own time when the trip simply ends there — the device stopped, or
the requested window ended with nothing left to cut. A server-side budget (`TrackingTimeline.continueFrom`)
that lands inside the trip, at most 25 hours after its last point, instead moves `endedAt` to `continueFrom` itself,
one moment past the page's last row, which can be a message without a position later than the last point; `endPoint`
still names the last point's own coordinates. That is what makes the next
page's first trip — which starts at `from`, itself set to that same `continueFrom` — touch this one
exactly, with no gap and no overlap; `id` differs per part because the bounds differ. The same
rule, for stops, is on `TrackingStop.duration`.

Figures summed across pages equal a one-page answer when both of these hold: the cut falls while the
device is moving, or inside a stop whose parts on both sides of the cut each last at least
`minStopDuration`; and the cut does not lie at most 25 hours after a point followed by more than 25
hours without a point (see `TrackingSegmentationInput`). Otherwise they can differ. When the still
period that crosses the cut is shorter than `minStopDuration` on either side, each page classifies its
part on its own: a page can end a trip at the cut that a one-page answer continues through a pause, or
split a stop into parts too short to count as one, so `stops`, the number of trips, `duration` and
`pointCount` can differ from the one-page answer. When the cut lies at most 25 hours after a point
followed by more than 25 hours without a point, the page before the cut ends its trip at the cut or
keeps its stop open there, and the next page does not continue it. A one-page answer ends that trip or
stop at that point, so its `duration` differs. A still tail shorter than `minStopDuration` after the
trip's last moving point, which a one-page answer drops, can count on the page before the cut as a
stop open to the cut, so `stops` and the stop time differ as well.
A caller that needs figures independent of paging requests windows short enough for `continueFrom`
to stay null.

Typed `String!`, not `ID!`, and that is not cosmetic: an `ID` the platform mints has a fixed
layout, and a content hash does not fit in it without collisions inside a single response.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `id` | `String!` |  |
| `startedAt` | [DateTime](../../core-api-reference/common.md#datetime)! | When the trip started: the event time of the last still point before the first moving one, or of the first point when no still point came before it or the point before it lies more than 25 hours earlier. Never before the timeline's `from`: a trip already under way at `from`, with a point at most 25 hours before its first point in the window, starts there. |
| `endedAt` | [DateTime](../../core-api-reference/common.md#datetime)! |  |
| `distance` | `Float!` | Trip length, km. Includes the leg from the last still point before the trip to its first moving point, which `startedAt` already dates at that still point. LAST_KNOWN repeats are excluded from the sum, and so is a leg between two points more than 25 hours apart, which no trip has. |
| `duration` | [Duration](../../core-api-reference/common.md#duration)! | Wall-clock duration. |
| `maxSpeed` | `Float` | Highest ground speed the trip's points report, km/h, over all the points `pointCount` counts, whether or not `points` returns them. Null when none of them reports a speed. |
| `avgSpeed` | `Float` | Mean of the ground speeds the trip's points report, km/h, over all the points `pointCount` counts, each counted once; not `distance` divided by `duration`. Null when none of them reports a speed. |
| `startPoint` | [GeoPoint](../../business-data-repository/api-reference/geo-objects.md#geopoint)! |  |
| `endPoint` | [GeoPoint](../../business-data-repository/api-reference/geo-objects.md#geopoint)! |  |
| `startAddress` | `String` | The address of `startPoint`, as one line of text, in the language the caller keeps in their preferences in Console. A caller who keeps none, or whose preferences Console does not give, gets the language the request's `Accept-Language` header prefers, English when the request has none. Null when the address is not known: the geocoder knows none for the point, refused it, or could not be reached. That is never an error of the answer. Selecting it or `endAddress` looks up the points of all the trips of the answer together; a query that selects neither looks nothing up. The addresses come from OpenStreetMap data: a display of them credits "© OpenStreetMap contributors". |
| `endAddress` | `String` | The address of `endPoint`, on the terms of `startAddress`. |
| `pointCount` | `Int!` |  |
| `points` | [[TrackingTrackPoint](#trackingtrackpoint)!]! | Points of the trip. Empty unless the query asked for them. |
| `simplified` | `Boolean!` | True when `points` was thinned to fit `TrackingTrackOptions.maxPoints`. |
| `events` | [[TrackingEvent](state/README.md#trackingevent)!]! | Events that occurred within the trip. |
| `speeding` | [TrackingTrackSpeeding](#trackingtrackspeeding) | The trip checked for speeding, as `TrackingTrackOptions.speeding` asked. Null when the request did not ask for it, or asked for no points. |

---

<a id="trackingstop"></a>

### TrackingStop

A stop — the device stayed within `stopRadius` for at least `minStopDuration`.
`id` is response-scoped, and `String!` rather than `ID!`, on the same terms as `TrackingTrack.id`.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `id` | `String!` |  |
| `startedAt` | [DateTime](../../core-api-reference/common.md#datetime)! | When the stop started: the event time of the first point at which the device was still. Never before the timeline's `from`: a stop already in progress at `from`, with a point at most 25 hours before its first point in the window, starts there. |
| `endedAt` | [DateTime](../../core-api-reference/common.md#datetime) | When the stop ended. Null for a stop still in progress at the end of what the answer covers — including the current one, which is the usual case for `to = now`. A stop whose last point is followed by more than 25 hours without a point, up to the next point or to the end of what the answer covers, is not in progress: it ended at that last point. |
| `duration` | [Duration](../../core-api-reference/common.md#duration)! | How long the stop lasted. For a finished stop, `endedAt - startedAt`. A stop that ends at its last point before more than 25 hours without a point counts toward `minStopDuration` only up to that point. For one still in progress — `endedAt: null` — it is measured to the end of what this answer actually covers: `min(to, now)`, or `continueFrom` when a server-side budget cut the window short. That is not the same bound as `to`, because truncation can land inside a stop. Never past the end of the requested window and never into the future, so the same `to` in the past yields the same duration on every call. A stop the truncation cut continues in the next page as a stop of its own, starting where that page starts: the parts are adjacent rather than overlapping, and when each part lasts at least `minStopDuration` the stop time summed across pages is the total. A part shorter than that does not count as a stop on its page, so the stop can be missing there and the sum falls short. A stop whose last point lies at most 25 hours before the cut and is followed by more than 25 hours without a point stays open to the cut and does not continue in the next page; see `TrackingTrack` for the cases. Separately, the case that does not settle is a `to` in the future — the window has not closed, `min(to, now)` is `now`, and the duration grows between calls. That is the honest answer for an open window rather than a defect. |
| `point` | [GeoPoint](../../business-data-repository/api-reference/geo-objects.md#geopoint)! | Representative point of the stop (centroid of its points). |
| `messageCount` | `Int!` | Number of messages from the stop's start to its end, or to the end of what this answer covers for a stop in progress. A stop that ended at its last point before more than 25 hours without a point counts every message at that point's time and none after it. |
| `events` | [[TrackingEvent](state/README.md#trackingevent)!]! |  |

---

<a id="trackingtrackpoint"></a>

### TrackingTrackPoint

| Field | Type | Description |
| ----- | ---- | ----------- |
| `at` | [DateTime](../../core-api-reference/common.md#datetime)! | Event time of the message this point came from; see `TrackingPosition.at`. |
| `point` | [GeoPoint](../../business-data-repository/api-reference/geo-objects.md#geopoint)! |  |
| `altitude` | `Float` | Metres above sea level. |
| `speed` | `Float` | Ground speed, km/h. |
| `heading` | `Float` | Course over ground, degrees clockwise from north. |
| `satellites` | `Int` |  |
| `fitness` | [TrackingFitness](state/README.md#trackingfitness)! |  |
| `timeSource` | [TrackingTimeSource](state/README.md#trackingtimesource) | Where `at` came from; see `TrackingPosition.timeSource`. A `SERVER` or `DEVICE_CORRECTED` point stands at its upload moment. |
| `reportReason` | [TrackingReportReason](state/README.md#trackingreportreason) | Why the device sent this point. |
| `readings` | [[TrackingReading](readings.md#trackingreading)!]! | Readings from the message this point came from, when the query asked for them. |
| `events` | [[TrackingEvent](state/README.md#trackingevent)!]! | Events carried by that message. |

---

<a id="trackingtimeline"></a>

### TrackingTimeline

Trips and stops of one device over a window, plus the policy that produced them.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `device` | [Device](../../business-data-repository/api-reference/devices/README.md#device)! |  |
| `from` | [DateTime](../../core-api-reference/common.md#datetime)! | Start of the requested window: the instant of the `from` argument, in UTC. |
| `to` | [DateTime](../../core-api-reference/common.md#datetime)! | End of the requested window: the instant of the `to` argument, in UTC. The answer covers the window up to `continueFrom` when that is set, and otherwise up to the earlier of `to` and the current time. |
| `segmentation` | [TrackingSegmentationApplied](#trackingsegmentationapplied)! |  |
| `snapToRoad` | [TrackingSnapToRoadStatus](#trackingsnaptoroadstatus) | Whether the points of `tracks` were snapped to roads, as `TrackingTrackOptions.snapToRoad` asked. Null when the request did not ask for it, or asked for no points. |
| `tracks` | [[TrackingTrack](#trackingtrack)!]! |  |
| `stops` | [[TrackingStop](#trackingstop)!]! |  |
| `totalDistance` | `Float!` | Sum of `TrackingTrack.distance`, km. |
| `totalDrivingTime` | [Duration](../../core-api-reference/common.md#duration)! | Sum of trip durations. |
| `totalStopTime` | [Duration](../../core-api-reference/common.md#duration)! | Sum of stop durations, an unfinished stop counted per `TrackingStop.duration` — which bounds it by what this answer covers, not by `to`, when `continueFrom` is set. Stable for a `to` in the past; grows between calls for a `to` in the future, for the same reason. |
| `continueFrom` | [DateTime](../../core-api-reference/common.md#datetime) | Where the answer stops when a server-side budget cut the window short — pass it back as the next call's `from`. Null means the whole window was covered. Figures summed across the pages of a cut window equal a one-page answer only in the cases listed on `TrackingTrack`; otherwise the still period crossing a cut, and the trips beside it, can be classified and measured differently, and a trip or stop whose last point is followed by more than 25 hours without a point runs on to a cut at most 25 hours after that point. A cursor rather than a boolean flag: truncation can land inside a stop, or leave `tracks` empty with only `stops` cut, and then "continue from the last segment's end" names nothing. The budget itself exists because segmentation re-reads the window's raw points on every call. |
| `readingSeries` | [[TrackingReadingSeries](#trackingreadingseries)!]! | The readings of `TrackingTrackOptions.readingCodes` on the points `tracks` holds, as series: one per code, channel, unit and value kind, in time order. Empty unless the query sets `includePoints` and `readingCodes`. Holds readings of the kinds in `TrackingSeriesKind` only; the others stay in `tracks.points.readings`. A series reads the same points as `tracks.points`, so `maxPoints` thins it as well. |

---

<a id="trackingreadingseries"></a>

### TrackingReadingSeries

The values of one code, channel, unit and kind over a timeline, gathered from all its points. Readings of another
unit or kind may lie between two pairs of a series, so consecutive pairs are not necessarily adjacent readings.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `code` | [Code](../../core-api-reference/common.md#code)! |  |
| `channel` | [Long](../../core-api-reference/common.md#long) | As `TrackingReading.channel`. |
| `unit` | `String` | As `TrackingReading.unit`. |
| `kind` | [TrackingSeriesKind](#trackingserieskind)! |  |
| `values` | [JSON](../../core-api-reference/common.md#json)! | The readings as a JSON array of `[at, value]` pairs in time order. `at` is written as `DateTime` writes it, and `value` as the field of the kind's `TrackingValue` member writes it: `boolValue`, `intValue`, `uintValue` (a decimal string), `floatValue` or `stringValue`. |

---

<a id="trackingtrackspeeding"></a>

### TrackingTrackSpeeding

A trip checked for speeding, as `TrackingTrackOptions.speeding` asked: the runs of its points over a road's speed limit,
and how many of its points could be compared with a limit at all.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [TrackingSpeedingStatus](#trackingspeedingstatus)! | Whether every point the check takes was looked up; otherwise why some or all were not. |
| `gnssPointCount` | `Int!` | The points of fitness `GNSS` among the trip's `points`: the points the check takes. |
| `comparedPointCount` | `Int!` | Of those points, the ones compared with a limit: looked up, placed on a road whose limit is known, a number or no limit, and with a speed the device reported. Only these can be over a limit, so on a trip where few of them are, `intervals` can miss speeding. |
| `intervals` | [[TrackingSpeedingInterval](#trackingspeedinginterval)!]! | The runs of points over a limit, in time order. |

---

<a id="trackingspeedinginterval"></a>

### TrackingSpeedingInterval

A run of a trip's points, one after another, whose speeds were over the same speed limit. A point not over its limit,
without a speed, over another limit, placed on no road or not looked up ends a run, and so does a straight step of more
than 2 km between two points.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `start` | [DateTime](../../core-api-reference/common.md#datetime)! | The time of the first point over the limit. |
| `end` | [DateTime](../../core-api-reference/common.md#datetime)! | The time of the last point over the limit; equal to `start` for a run of one point. |
| `duration` | [Duration](../../core-api-reference/common.md#duration)! | From `start` to `end`. |
| `speedLimit` | `Int!` | The speed limit the points were over, in whole km/h. A sign over 140 reads as 140. |
| `maxSpeed` | `Float!` | The highest speed the run's points report, km/h. |
| `startPoint` | [GeoPoint](../../business-data-repository/api-reference/geo-objects.md#geopoint)! | The position the device reported at the first point over the limit. |
| `endPoint` | [GeoPoint](../../business-data-repository/api-reference/geo-objects.md#geopoint)! | The position the device reported at the last point over the limit. |
| `roadNames` | `[String!]!` | The names of the road that map matching placed the point of `maxSpeed` on, as the map lists them, its route numbers among them. Empty when the map names none. |

---

## Inputs

<a id="trackingsegmentationinput"></a>

### TrackingSegmentationInput

How a device's message stream is cut into trips and stops.

Two consecutive points of the requested `TrackingTrackOptions.fitness` that lie more than 25 hours apart are never
joined: no trip runs through the silence between them, and no `distance` counts a leg across it. A trip or stop whose
last point is followed by such a gap, or by more than 25 hours without a point up to the end of what the answer covers,
ends at that last point. When the points before such a gap or such an end finish with a still tail shorter than
`minStopDuration`, the tail is no stop: a trip before it ends at its last moving point and holds the events of the
tail's messages, which are later than its `endedAt`. Points that such gaps cut off and that hold only a still period
shorter than `minStopDuration` give no trip or stop, and their messages belong to none. Messages after the last point
before a gap and before the next point belong to no trip or stop.
The same messages can split differently under another `fitness`, since only points of the requested fitness count.

Resolution order per device: the device's own policy, else the policy supplied with the request,
else the platform default. `TrackingSegmentationApplied.source` reports which one was used, so a
caller never has to guess whether its request-level policy took effect.

The platform default is a deployment setting, the same one the live `motion` status is folded
with, so a timeline and `TrackingDeviceState.motion` use one stop policy unless a request overrides
it.

Values are validated before any data is read: a non-positive `minStopDuration`, or a negative or
non-finite `stopRadius` or `movingSpeedThreshold`, fails with `VALIDATION_ERROR` naming the field
(`segmentation.minStopDuration`, `segmentation.stopRadius`, `segmentation.movingSpeedThreshold`).
Zero is accepted for `stopRadius` and `movingSpeedThreshold`.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `minStopDuration` | [Duration](../../core-api-reference/common.md#duration) | How long a device must stay put before the pause counts as a stop and cuts the trip. A shorter pause is neither: it appears in no `stops` entry and the trip runs through it. Longer than the window, no pause qualifies: `stops` is empty, and the movement on each side of two points more than 25 hours apart is one trip (see `TrackingSegmentationInput`), so a window without such a gap holds one trip. A window without movement yields no trip either way, and a server-side cut (`TrackingTimeline.continueFrom`) still splits the answer. Must be positive. |
| `stopRadius` | `Float` | Radius, metres, within which points count as the same place rather than movement. Not negative. |
| `movingSpeedThreshold` | `Float` | Speed at or below which the device counts as not moving, km/h. Not negative. |

---

<a id="trackingtrackoptions"></a>

### TrackingTrackOptions

| Field | Type | Description |
| ----- | ---- | ----------- |
| `fitness` | [[TrackingFitness](state/README.md#trackingfitness)!] | Which points to include. Defaults to `[GNSS, NETWORK]`. Adding `LAST_KNOWN` puts the repeated last position on the map, which is where it belongs; it never enters `distance`, whatever this argument says, because a stop in a tunnel would otherwise read as a trip. |
| `includePoints` | `Boolean` | Return the points of each trip, not just its summary. Off by default — points dominate the payload. |
| `maxPoints` | `Int` | Thin each trip's polyline to at most this many points (Douglas–Peucker). Null disables thinning; zero or negative fails with `VALIDATION_ERROR`. |
| `readingCodes` | [[Code](../../core-api-reference/common.md#code)!] | Include these readings on every point. |
| `eventCodes` | [[Code](../../core-api-reference/common.md#code)!] | Include only these event codes on segments and points. Empty list — the default — includes none; null includes all, which is rarely what a caller wants: a level alarm re-fires in every message while it holds, so a day of a stuck input is thousands of identical objects. The service collapses a repeated level alarm into one event with `since` set; this argument is the second lever. |
| `snapToRoad` | `Boolean` | Move each point of fitness `GNSS` onto the road the vehicle drove on, as map matching over OpenStreetMap roads places it. A point that map matching places on no road a car may use stays where the device reported it, and so does a point of another fitness. Only a point's `point` changes: its time, speed, heading and other fields stay, and so do the number of points, the trips' `startPoint`, `endPoint` and figures, the stops and the events. Takes effect only with `includePoints`. `TrackingTimeline.snapToRoad` says whether it applied. Points the lookup refused stay as reported, and that is never an error of the answer. Each point looked up counts toward the workspace's daily allowance of snapping to roads, and the lookup makes the answer slower. A display of snapped points credits "© OpenStreetMap contributors". |
| `speeding` | `Boolean` | Check each trip for speeding: compare the speed each point of fitness `GNSS` reports with the speed limit of the road that map matching over OpenStreetMap roads places it on. `TrackingTrack.speeding` holds the runs over a limit. Any speed over the limit counts, for any length of time. Takes effect only with `includePoints`, and checks the points that `maxPoints` leaves, as the device reported them, also with `snapToRoad`. A refusal of the lookup is never an error of the answer: `TrackingTrackSpeeding.status` says it. Each point looked up counts toward the workspace's daily allowance of snapping to roads, on its own beside `snapToRoad`, and the lookup makes the answer slower. A display of the limits or the road names credits "© OpenStreetMap contributors". |

---

## Enums

<a id="trackingsegmentationsource"></a>

### TrackingSegmentationSource

| Value | Description |
| ----- | ----------- |
| `DEVICE` | The device carries its own segmentation policy, which overrides the request. |
| `REQUEST` | The policy supplied with the request applied — the device has none of its own. |
| `PLATFORM_DEFAULT` | Neither device nor request supplied one; the platform default applied. The values are `TrackingWorkspaceSettings.statusThresholds` (`minStopDuration`, `stopRadius`, `movingSpeedThreshold`). |

---

<a id="trackingserieskind"></a>

### TrackingSeriesKind

The `TrackingValue` members a `TrackingReadingSeries` holds.

**Values:** `BOOL`, `INT`, `UINT`, `FLOAT`, `STRING`

---

<a id="trackingsnaptoroadstatus"></a>

### TrackingSnapToRoadStatus

How `TrackingTrackOptions.snapToRoad` applied to the points of a timeline. A value other than `APPLIED` says why some
or all points were not looked up and stayed where the device reported them. None of them is an error of the answer.

| Value | Description |
| ----- | ----------- |
| `APPLIED` | Every point of fitness `GNSS` was looked up: each one placed on a road moved onto it, the others stayed as reported. |
| `PRODUCT_DISABLED` | The workspace's plan does not include Geo. No point was looked up. |
| `PERMISSION_DENIED` | The caller's roles do not grant Geo's road functions. No point was looked up. |
| `DAILY_LIMIT_EXCEEDED` | The workspace has used its daily allowance of snapping to roads: the points it had no room for stayed as reported. The allowance renews at 00:00 UTC. |
| `UNAVAILABLE` | The road lookup could not answer for some or all points, which stayed as reported. A later request may snap them. |

---

<a id="trackingspeedingstatus"></a>

### TrackingSpeedingStatus

How `TrackingTrackOptions.speeding` checked the points of a trip. A value other than `CHECKED` says why some or all of
them were not looked up: `TrackingTrackSpeeding.intervals` holds the runs among the points that were. None of them is an
error of the answer.

| Value | Description |
| ----- | ----------- |
| `CHECKED` | Every point of fitness `GNSS` was looked up. |
| `PRODUCT_DISABLED` | The workspace's plan does not include Geo. No point was looked up. |
| `PERMISSION_DENIED` | The caller's roles do not grant Geo's road functions. No point was looked up. |
| `DAILY_LIMIT_EXCEEDED` | The workspace has used its daily allowance of snapping to roads: the points it had no room for were not looked up. The allowance renews at 00:00 UTC. |
| `UNAVAILABLE` | The road lookup could not answer for some or all points. A later request may check them. |

---

## See also

* [Pagination](../../pagination.md)
* [Filtering and sorting](../../filtering-and-sorting/README.md)
* [Error handling](../../error-handling.md)
* [Optimistic locking](../../optimistic-locking.md)
* [Limits](../../limits.md)
