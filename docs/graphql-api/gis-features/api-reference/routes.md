---
tags:
  - reference
  - beta
---

# Routes and reachable areas

Routes through waypoints, travel times and distances between many points, the areas that you can reach from a point, and the order in which to visit stops, with the queries that return them. The queries belong to the `geo` field of the `Query` type: `query { geo { routes { ... } } }`.

## Queries

### routeMatrix

The duration and distance along the roads from each source to each target. At most 2500
  sources, 2500 targets and 2500 pairs; split a larger matrix into calls by sources. Points very
  close to each other on one side may share one answer, the legs of a point near both.

  The engine is asked about the pairs the service has no answer for yet, by default all in one
  request. When it refuses a request for its points, such as a point with no road nearby, every
  pair of that request is refused as INVALID_INPUT. A smaller call without the point that caused
  the refusal may answer the other pairs.

```graphql
routeMatrix(
    sources: [GisPointInput!]!
    targets: [GisPointInput!]!
    profile: GisRouteProfile! = AUTO
  ): GisRouteMatrix!
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `sources` | `[GisPointInput!]!` | The points the legs start from, one row of the answer each. |
| `targets` | `[GisPointInput!]!` | The points the legs end at, one leg of each row each. |
| `profile` | [GisRouteProfile](#gisrouteprofile)! | How the legs travel: by car by default. |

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

<summary>GisRouteMatrix</summary>

The legs of a matrix: a row per source, in the order of `sources`.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `rows` | [[GisRouteMatrixRow](#gisroutematrixrow)!]! |  |

</details>

---

### routes

The route through the waypoints of each input, in the order of `routes`. At most 1 route;
  send more routes in more calls.

```graphql
routes(
    routes: [GisRouteInput!]!
  ): [GisRouteResult!]!
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `routes` | `[GisRouteInput!]!` | The routes to find. |

**Input types:**

<details>

<summary>GisRouteInput</summary>

One route to find.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `waypoints` | [[GisPointInput](addresses.md#gispointinput)!]! | The stops in order, from 2 to 20: a leg ends at each stop after the first, and the next begins. |
| `profile` | [GisRouteProfile](#gisrouteprofile)! | How the route travels: by car by default. |
| `departure` | [DateTime](../../core-api-reference/common.md#datetime) | When the route departs. The answer then holds the arrival, the departure plus the duration. The duration does not depend on the time of day. Absent: the answer holds no arrival. |

</details>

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

<summary>GisRouteResult</summary>

The route of one input.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `route` | [GisRoute](#gisroute) | The route. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the route was not looked up. Set only when `status` is REFUSED. |

</details>

---

### reachableAreas

The area reachable from the origin of each input, in the order of `areas`. At most 1 area;
  send more areas in more calls.

```graphql
reachableAreas(
    areas: [GisReachableAreaInput!]!
  ): [GisReachableAreaResult!]!
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `areas` | `[GisReachableAreaInput!]!` | The areas to find. |

**Input types:**

<details>

<summary>GisReachableAreaInput</summary>

One area to find.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `origin` | [GisPointInput](addresses.md#gispointinput)! | Where the area starts. The engine starts from the road nearest this point, which may lie far from it. |
| `profile` | [GisRouteProfile](#gisrouteprofile)! | How the area is travelled: by car by default. |
| `limits` | [[GisReachLimitInput](#gisreachlimitinput)!]! | How far the area reaches: from 1 to 4 limits, no two equal, each answered with a contour in this order. Time and distance limits may be mixed. The shape of each contour depends on the largest limit, which sets the engine's grid. |

</details>

<details>

<summary>GisPointInput</summary>

A point of the map.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `lat` | [Latitude](../../core-api-reference/common.md#latitude)! |  |
| `lng` | [Longitude](../../core-api-reference/common.md#longitude)! |  |

</details>

<details>

<summary>GisReachLimitInput</summary>

How far an area reaches: exactly one of `time` and `distance`.

*This input type uses `@oneOf` - exactly one field must be provided.*

| Field | Type | Description |
| ----- | ---- | ----------- |
| `time` | [Duration](../../core-api-reference/common.md#duration) | Within this time: whole seconds, from `PT1S` to `PT1H`. |
| `distance` | `Int` | Within this distance along the roads, in metres: from 1 to 100000. |

</details>

**Output types:**

<details>

<summary>GisReachableAreaResult</summary>

The reachable area of one input.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `area` | [GisReachableArea](#gisreachablearea) | The area. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the area was not looked up. Set only when `status` is REFUSED. |

</details>

---

### stopOrders

The order in which to visit the stops of each input, with the route through them in that
  order, in the order of `orders`. At most 1 order; send more orders in more calls.

  Stops further apart than 25 km in a straight line are refused as INVALID_INPUT. For more than
  four locations, a round trip's return to the first stop among them, the engine searches the
  order from a random start, so two calls with the same stops can get different orders, and an
  order is not always the shortest one.

```graphql
stopOrders(
    orders: [GisStopOrderInput!]!
  ): [GisStopOrderResult!]!
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `orders` | `[GisStopOrderInput!]!` | The orders to find. |

**Input types:**

<details>

<summary>GisStopOrderInput</summary>

One order of stops to find.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `stops` | [[GisPointInput](addresses.md#gispointinput)!]! | The stops, from 3 to 20. The first is visited first. |
| `profile` | [GisRouteProfile](#gisrouteprofile)! | How the tour travels: by car by default. |
| `end` | [GisTourEnd](#gistourend)! | Where the tour ends: at the last stop by default. |
| `departure` | [DateTime](../../core-api-reference/common.md#datetime) | When the tour departs. The answer then holds the arrival, the departure plus the duration. The duration does not depend on the time of day. Absent: the answer holds no arrival. |

</details>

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

<summary>GisStopOrderResult</summary>

The order of stops of one input.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `stopOrder` | [GisStopOrder](#gisstoporder) | The order and its route. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the order was not looked up. Set only when `status` is REFUSED. |

</details>

---

## Objects

<a id="gisroutematrix"></a>

### GisRouteMatrix

The legs of a matrix: a row per source, in the order of `sources`.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `rows` | [[GisRouteMatrixRow](#gisroutematrixrow)!]! |  |

---

<a id="gisroutematrixrow"></a>

### GisRouteMatrixRow

The legs from one source: one result per target, in the order of `targets`.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `legs` | [[GisRouteLegResult](#gisroutelegresult)!]! |  |

---

<a id="gisroutelegresult"></a>

### GisRouteLegResult

The leg between one source and one target of a matrix.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `leg` | [GisRouteLeg](#gisrouteleg) | The leg. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the pair was not looked up. Set only when `status` is REFUSED. |

---

<a id="gisrouteleg"></a>

### GisRouteLeg

The way from one point to the next that the engine found: from a source to a target of a matrix,
or from one waypoint of a route to the next. Show `attribution` wherever the leg is shown.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `duration` | [Duration](../../core-api-reference/common.md#duration)! |  |
| `distance` | `Int!` | The distance along the roads, in whole metres. |
| `source` | [GisSource](addresses.md#gissource)! | The data the leg comes from. More values may come. |
| `attribution` | [GisAttribution](addresses.md#gisattribution)! | The credit a display of the leg needs. More values may come. |
| `storage` | [GisStoragePolicy](addresses.md#gisstoragepolicy)! | How long the caller may store the leg. More values may come. |

---

<a id="gisrouteresult"></a>

### GisRouteResult

The route of one input.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `route` | [GisRoute](#gisroute) | The route. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the route was not looked up. Set only when `status` is REFUSED. |

---

<a id="gisroute"></a>

### GisRoute

A route through the waypoints of an input, or through the stops of an order in visiting order.
Show `attribution` wherever the route is shown.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `distance` | `Int!` | The whole distance along the roads, in whole metres, as the engine sums it. |
| `duration` | [Duration](../../core-api-reference/common.md#duration)! | The whole duration, as the engine sums it. |
| `legs` | [[GisRouteLeg](#gisrouteleg)!]! | One leg per pair of consecutive waypoints, in their order. For an order of stops the legs follow the visiting order, with one more back to the first stop on a round trip. |
| `line` | `String` | The route's line as an encoded polyline of precision 6: each point is its latitude and longitude less those of the point before, in millionths of a degree. Decode it with precision 6, not the usual default of 5. Sent only when the query selects it; null otherwise. |
| `arrival` | [DateTime](../../core-api-reference/common.md#datetime) | The departure plus the duration. Set only when the input names a departure. |
| `source` | [GisSource](addresses.md#gissource)! | The data the route comes from. More values may come. |
| `attribution` | [GisAttribution](addresses.md#gisattribution)! | The credit a display of the route needs. More values may come. |
| `storage` | [GisStoragePolicy](addresses.md#gisstoragepolicy)! | How long the caller may store the route. More values may come. |

---

<a id="gisreachablearearesult"></a>

### GisReachableAreaResult

The reachable area of one input.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `area` | [GisReachableArea](#gisreachablearea) | The area. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the area was not looked up. Set only when `status` is REFUSED. |

---

<a id="gisreachablearea"></a>

### GisReachableArea

An area reachable from an origin. Show `attribution` wherever the area is shown.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `contours` | [[GisReachContour](#gisreachcontour)!]! | One contour per limit, in the order of the input's `limits`. |
| `source` | [GisSource](addresses.md#gissource)! | The data the area comes from. More values may come. |
| `attribution` | [GisAttribution](addresses.md#gisattribution)! | The credit a display of the area needs. More values may come. |
| `storage` | [GisStoragePolicy](addresses.md#gisstoragepolicy)! | How long the caller may store the area. More values may come. |

---

<a id="gisreachcontour"></a>

### GisReachContour

What is reachable within one limit.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `polygons` | [[GisAreaPolygon](#gisareapolygon)!]! | The polygons the engine found for the limit; none when the limit is below the engine's grid. |
| `geoObjects` | [GeoObjectConnection](../../business-data-repository/api-reference/geo-objects.md#geoobjectconnection) | The geo objects of the caller's workspace that the contour reaches, among those the caller may read, listed as `bdr.geoObjects` lists them. A point is reached when it lies within one of the polygons or on its boundary, and not inside a hole; a line or an area when any part of it does. Edges are straight lines in longitude/latitude, as for `GeoObject.containsPoint`. A geometry collection, and a geometry that is not well formed, reach nothing. A contour without polygons reaches none. Each contour lists every geo object it reaches, also those a smaller limit of the same area reaches. A further page is a further call of `reachableAreas`, and its area counts against the daily cap again. Null, with PERMISSION_DENIED, when the caller may not read geo objects. |

**Arguments of `geoObjects`**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `filter` | [GeoObjectFilter](../../business-data-repository/api-reference/geo-objects.md#geoobjectfilter) | Filtering options for the returned geo objects. |
| `first` | `Int` | The first `n` elements from the [paginated list](../../pagination.md). |
| `after` | `String` | The elements that come after the specified [cursor](../../pagination.md). |
| `last` | `Int` | The last `n` elements from the [paginated list](../../pagination.md). |
| `before` | `String` | The elements that come before the specified [cursor](../../pagination.md). |
| `orderBy` | [GeoObjectOrder](../../business-data-repository/api-reference/geo-objects.md#geoobjectorder) | The ordering options for the returned geo objects. Default: `{ field: TITLE, direction: ASC }`. |

---

<a id="gisareapolygon"></a>

### GisAreaPolygon

A part of a contour. Each ring is a closed encoded polyline of precision 6, in the format of
`GisRoute.line`: at least four points, the last one equal to the first.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `outer` | `String!` | The outer ring. |
| `holes` | `[String!]!` | The holes in the polygon: the places within it that the limit does not reach. |

---

<a id="gisstoporderresult"></a>

### GisStopOrderResult

The order of stops of one input.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](addresses.md#gislookupstatus)! |  |
| `stopOrder` | [GisStopOrder](#gisstoporder) | The order and its route. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](addresses.md#gisrefusalreason) | Why the order was not looked up. Set only when `status` is REFUSED. |

---

<a id="gisstoporder"></a>

### GisStopOrder

The order in which to visit the stops of an input, and the route through them in that order.
Show `attribution` wherever the order is shown.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `visitOrder` | `[Int!]!` | The positions of the input's stops in visiting order, from 0: each once, 0 first, and with LAST_STOP the last one last. A round trip's return to the first stop is not repeated. |
| `route` | [GisRoute](#gisroute)! | The route through the stops in that order, with one more leg back to the first stop on a round trip. |
| `attribution` | [GisAttribution](addresses.md#gisattribution)! | The credit a display of the order needs, the same as its route's. More values may come. |

---

## Inputs

<a id="gisrouteinput"></a>

### GisRouteInput

One route to find.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `waypoints` | [[GisPointInput](addresses.md#gispointinput)!]! | The stops in order, from 2 to 20: a leg ends at each stop after the first, and the next begins. |
| `profile` | [GisRouteProfile](#gisrouteprofile)! | How the route travels: by car by default. |
| `departure` | [DateTime](../../core-api-reference/common.md#datetime) | When the route departs. The answer then holds the arrival, the departure plus the duration. The duration does not depend on the time of day. Absent: the answer holds no arrival. |

---

<a id="gisreachableareainput"></a>

### GisReachableAreaInput

One area to find.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `origin` | [GisPointInput](addresses.md#gispointinput)! | Where the area starts. The engine starts from the road nearest this point, which may lie far from it. |
| `profile` | [GisRouteProfile](#gisrouteprofile)! | How the area is travelled: by car by default. |
| `limits` | [[GisReachLimitInput](#gisreachlimitinput)!]! | How far the area reaches: from 1 to 4 limits, no two equal, each answered with a contour in this order. Time and distance limits may be mixed. The shape of each contour depends on the largest limit, which sets the engine's grid. |

---

<a id="gisreachlimitinput"></a>

### GisReachLimitInput

How far an area reaches: exactly one of `time` and `distance`.

*This input type uses `@oneOf` - exactly one field must be provided.*

| Field | Type | Description |
| ----- | ---- | ----------- |
| `time` | [Duration](../../core-api-reference/common.md#duration) | Within this time: whole seconds, from `PT1S` to `PT1H`. |
| `distance` | `Int` | Within this distance along the roads, in metres: from 1 to 100000. |

---

<a id="gisstoporderinput"></a>

### GisStopOrderInput

One order of stops to find.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `stops` | [[GisPointInput](addresses.md#gispointinput)!]! | The stops, from 3 to 20. The first is visited first. |
| `profile` | [GisRouteProfile](#gisrouteprofile)! | How the tour travels: by car by default. |
| `end` | [GisTourEnd](#gistourend)! | Where the tour ends: at the last stop by default. |
| `departure` | [DateTime](../../core-api-reference/common.md#datetime) | When the tour departs. The answer then holds the arrival, the departure plus the duration. The duration does not depend on the time of day. Absent: the answer holds no arrival. |

---

## Enums

<a id="gisrouteprofile"></a>

### GisRouteProfile

How a route, a leg or a reachable area travels: the roads a vehicle or a person may use.

| Value | Description |
| ----- | ----------- |
| `AUTO` | By car. |
| `TRUCK` | By truck, of the engine's default size and weight. |
| `PEDESTRIAN` | On foot. |
| `BICYCLE` | By bicycle, of the engine's default type. |

---

<a id="gistourend"></a>

### GisTourEnd

Where a tour of stops ends. The first stop is always visited first.

| Value | Description |
| ----- | ----------- |
| `LAST_STOP` | The last stop of the input is visited last. |
| `FIRST_STOP` | The tour returns to the first stop after the others. |

---

## See also

* [Pagination](../../pagination.md)
* [Filtering and sorting](../../filtering-and-sorting/README.md)
* [Error handling](../../error-handling.md)
* [Optimistic locking](../../optimistic-locking.md)
* [Limits](../../limits.md)
