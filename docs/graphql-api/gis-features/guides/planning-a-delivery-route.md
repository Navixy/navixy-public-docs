---
description: >-
  Plan a route with Navixy GraphQL API: request a route through several stops,
  read its distance and arrival time, draw its line, and order the stops.
tags:
  - guide
  - beta
---

# Planning a delivery route

Plan the route of a delivery truck through several stops: its distance, its duration, the arrival time, and the line to draw on a map. This guide follows the requests that a route planner makes, from the first route to the order of the stops.

This guide uses GIS Features, a product served by Navixy GraphQL API. It also shows how to compare travel times from several vehicles to one place. The last section finds the places that a vehicle can reach in a given time.

## Prerequisites

You need an access token for the workspace you work in. See [Authentication](../../authentication/README.md) to learn how to get a token and how to send it with a request.

The role of your API key needs the `geo.route` feature. The list of geo objects in a reachable area also needs the `read` action on geo objects. See [Which access the queries need](../how-gis-search-works.md#which-access-the-queries-need).

You also need the coordinates of every stop. To get coordinates from an address, see [Finding addresses and places](finding-addresses-and-places.md). The examples use a fictional truck, HH-TL 2041, and 4 places in Hamburg.

## How a route is returned

`routes` accepts one route in a request and returns one result for it. The result has a `status`, and a `FOUND` result has the route. See [How GIS search works](../how-gis-search-works.md#how-results-match-inputs) to learn the statuses and the refusal reasons.

| Part of a route planner | API data | What the API provides |
| --- | --- | --- |
| Stop list | `waypoints` | The stops that you send, from 2 to 20, in the order of the visit. |
| Totals | `distance` and `duration` | The road distance in meters, and the travel time as an ISO 8601 duration. |
| Distance and time between stops | `legs` | One leg for each pair of neighboring stops, with its own distance and duration. |
| Arrival time | `arrival` | The departure time plus the duration. The response has it only when the request has `departure`. |
| Route on the map | `line` | The route as an encoded polyline. The response has it only when the query selects it. |

A route's duration doesn't depend on the time of day. `departure` changes only `arrival`.

## Example scenario: Planning a route through 3 deliveries

A dispatcher plans the morning of truck HH-TL 2041 for September 14, 2026. The truck leaves the depot at 08:00 local time and makes 3 deliveries in Hamburg. The dispatcher needs the total distance, the arrival time at the last stop, and the route on the map.

To build the route planner, follow these steps:

{% stepper %}
{% step %}

### Choose the stops, the profile, and the departure time

The example sends the following values. They are choices for the scenario, not defaults:

| Parameter | Example value | Purpose |
| --- | --- | --- |
| `waypoints` | 4 points | The depot first, then the 3 deliveries in the order of the visit. |
| `profile` | `TRUCK` | Use the roads that a truck may use. The default is `AUTO`, for a car. |
| `departure` | `2026-09-14T06:00:00Z` | 08:00 in Hamburg, as a UTC timestamp. With it, the response has the arrival time. |

`profile` also accepts `PEDESTRIAN` and `BICYCLE`. `TRUCK` uses one default truck size and weight, so the route doesn't follow the limits of a specific vehicle.
{% endstep %}

{% step %}

### Request the route

Send the route in `routes`. Select `line` only when you draw the route: the response has the line only when the query selects it.

```graphql
query PlanDeliveryRoute {
  geo {
    routes(
      routes: [
        {
          waypoints: [
            { lat: 53.5201, lng: 10.0448 }
            { lat: 53.5503, lng: 9.9920 }
            { lat: 53.5527, lng: 10.0066 }
            { lat: 53.5753, lng: 10.0153 }
          ]
          profile: TRUCK
          departure: "2026-09-14T06:00:00Z"
        }
      ]
    ) {
      status
      refusalReason
      route {
        distance
        duration
        arrival
        legs { distance duration }
        line
        attribution
      }
    }
  }
}
```

Response, with `line` shortened:

```json
{
  "data": {
    "geo": {
      "routes": [
        {
          "status": "FOUND",
          "refusalReason": null,
          "route": {
            "distance": 11391,
            "duration": "PT16M38.884S",
            "arrival": "2026-09-14T06:16:38.884Z",
            "legs": [
              {
                "distance": 6457,
                "duration": "PT9M20.012S"
              },
              {
                "distance": 1736,
                "duration": "PT2M54.032S"
              },
              {
                "distance": 3197,
                "duration": "PT4M24.839S"
              }
            ],
            "line": "czsaeBg{bdRyBmBkC}B{@pDwUrdAwAnGwErSqB|I...",
            "attribution": "OPEN_STREET_MAP"
          }
        }
      ]
    }
  }
}
```

{% endstep %}

{% step %}

### Read the totals and the legs

The route has the values that the planner shows:

* `distance`: The whole road distance in meters. The example route is 11,391 meters long.
* `duration`: The whole travel time, as an ISO 8601 duration that can have fractions of a second. The request has no field for the time at a stop, so add your own time for each delivery.
* `legs`: One leg for each pair of neighboring stops, in the order of `waypoints`. 4 waypoints return 3 legs. Show a leg's values between its 2 stops in the list. The totals can differ slightly from the sum of the legs: here the legs add up to 11,390 meters.
* `arrival`: The departure time plus `duration`. Here it's 06:16 UTC, which is 08:16 in Hamburg. Convert it to the time zone of the last stop before you show it.
{% endstep %}

{% step %}

### Draw the route on the map

`line` is an encoded polyline with a precision of 6. Decode it with a polyline library, and set the precision to 6. Most libraries use a precision of 5 by default. With that precision, every coordinate is 10 times too large. See [How to draw route lines and area borders](../how-gis-search-works.md#how-to-draw-route-lines-and-area-borders).

Show the credit that `attribution` names. For `OPEN_STREET_MAP`, show "© OpenStreetMap contributors" next to the map.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
The planner shows the truck's route on the map, with the distance and the time between the stops. It also shows the arrival time at the last stop.
{% endhint %}

## Ordering the stops of a route

`routes` visits the stops in the order that you send. To let the API choose the order, use `stopOrders`. It accepts 3 to 20 stops, visits the first stop first, and returns the order of the other stops with the route in that order.

The following request orders the same 4 places. `end: FIRST_STOP` returns the truck to the depot after the last delivery.

```graphql
query OrderDeliveryStops {
  geo {
    stopOrders(
      orders: [
        {
          stops: [
            { lat: 53.5201, lng: 10.0448 }
            { lat: 53.5753, lng: 10.0153 }
            { lat: 53.5503, lng: 9.9920 }
            { lat: 53.5527, lng: 10.0066 }
          ]
          profile: TRUCK
          end: FIRST_STOP
        }
      ]
    ) {
      status
      refusalReason
      stopOrder {
        visitOrder
        route {
          distance
          duration
          legs { distance duration }
        }
        attribution
      }
    }
  }
}
```

Response:

```json
{
  "data": {
    "geo": {
      "stopOrders": [
        {
          "status": "FOUND",
          "refusalReason": null,
          "stopOrder": {
            "visitOrder": [
              0,
              2,
              3,
              1
            ],
            "route": {
              "distance": 23905,
              "duration": "PT30M34.835S",
              "legs": [
                {
                  "distance": 6457,
                  "duration": "PT9M20.012S"
                },
                {
                  "distance": 1736,
                  "duration": "PT2M54.032S"
                },
                {
                  "distance": 3197,
                  "duration": "PT4M24.839S"
                },
                {
                  "distance": 12513,
                  "duration": "PT13M55.95S"
                }
              ]
            },
            "attribution": "OPEN_STREET_MAP"
          }
        }
      ]
    }
  }
}
```

`visitOrder` lists the positions of your stops in the order of the visit, counted from 0. Here the truck visits stop 0, then stops 2, 3, and 1. The route has one leg for each part of the trip. With `FIRST_STOP`, the last leg returns to the first stop, and `visitOrder` doesn't repeat that stop.

`stopOrders` has these rules:

* `end` is `LAST_STOP` by default: the truck visits the last stop that you send last. Only the stops between the first and the last change places.
* The stops must be within 25 km of each other in a straight line. Otherwise, the order is refused with `INVALID_INPUT`.
* With more than 4 places to visit, 2 requests with the same stops can return different orders, and an order isn't always the shortest. The return to the first stop counts as a place.

## Comparing travel times to many points

To find which vehicle reaches a place first, compare road travel times, not straight distances. `routeMatrix` returns the duration and the road distance from each source point to each target point in one request.

The following request compares 3 vehicles with one delivery address:

```graphql
query NearestVehicleByRoad {
  geo {
    routeMatrix(
      sources: [
        { lat: 53.5201, lng: 10.0448 }
        { lat: 53.5527, lng: 10.0066 }
        { lat: 53.5753, lng: 10.0153 }
      ]
      targets: [{ lat: 53.5503, lng: 9.9920 }]
      profile: AUTO
    ) {
      rows {
        legs {
          status
          refusalReason
          leg { duration distance }
        }
      }
    }
  }
}
```

Response:

```json
{
  "data": {
    "geo": {
      "routeMatrix": {
        "rows": [
          {
            "legs": [
              {
                "status": "FOUND",
                "refusalReason": null,
                "leg": {
                  "duration": "PT9M2S",
                  "distance": 6508
                }
              }
            ]
          },
          {
            "legs": [
              {
                "status": "FOUND",
                "refusalReason": null,
                "leg": {
                  "duration": "PT3M52S",
                  "distance": 2223
                }
              }
            ]
          },
          {
            "legs": [
              {
                "status": "FOUND",
                "refusalReason": null,
                "leg": {
                  "duration": "PT7M54S",
                  "distance": 5186
                }
              }
            ]
          }
        ]
      }
    }
  }
}
```

The response has one row for each source, in the order of `sources`. Each row has one leg result for each target, in the order of `targets`. Here the second vehicle reaches the address first. A request accepts up to 2,500 sources, 2,500 targets, and 2,500 pairs, so split a larger comparison by sources.

Each pair has its own `status`. One point with no road nearby can make every pair of the request `INVALID_INPUT`. A request without that point can return the other pairs.

## Finding what a vehicle can reach

`reachableAreas` returns the area that a vehicle or a person can reach from a point within a time or a road distance. It can also list the geo objects of your workspace in that area, for example, the customer sites within 10 minutes of a vehicle.

The following request asks for 2 limits from the depot: 10 minutes by car, and 5,000 meters by road.

```graphql
query ReachFromDepot {
  geo {
    reachableAreas(
      areas: [
        {
          origin: { lat: 53.5201, lng: 10.0448 }
          profile: AUTO
          limits: [{ time: "PT10M" }, { distance: 5000 }]
        }
      ]
    ) {
      status
      refusalReason
      area {
        contours {
          polygons { outer holes }
          geoObjects(first: 10) {
            nodes { id title }
          }
        }
        attribution
      }
    }
  }
}
```

Response, with each `outer` border shortened:

```json
{
  "data": {
    "geo": {
      "reachableAreas": [
        {
          "status": "FOUND",
          "refusalReason": null,
          "area": {
            "contours": [
              {
                "polygons": [
                  {
                    "outer": "q|feeB_m{aRbhBxAdyBa~@n}...",
                    "holes": []
                  }
                ],
                "geoObjects": {
                  "nodes": []
                }
              },
              {
                "polygons": [
                  {
                    "outer": "enxceB_r~bR|jEnbBduAnuCv...",
                    "holes": []
                  }
                ],
                "geoObjects": {
                  "nodes": []
                }
              }
            ],
            "attribution": "OPEN_STREET_MAP"
          }
        }
      ]
    }
  }
}
```

The response has one contour for each limit, in the order of `limits`. In this example, no geo object of the workspace is inside either contour, so both `nodes` lists are empty. A contour that reaches geo objects returns the `id` and the `title` of each one.

A reachable area has these rules:

* An area accepts 1 to 4 limits, and no 2 limits are equal. Each limit has exactly one of `time` and `distance`. A time is from `PT1S` to `PT1H`, and a distance is from 1 to 100,000 meters.
* The area starts from the road nearest to `origin`, which can be far from the point.
* A contour can have several polygons, and a polygon can have holes. A contour can have no polygons when its limit is much smaller than the largest limit of the same area.
* `geoObjects` lists the geo objects that the contour reaches: a point inside a polygon, or a line or an area with any part inside. A contour lists every geo object that it reaches, including the geo objects that a smaller limit of the same area also reaches.
* `geoObjects` accepts the same filter, order, and paging arguments as the `geoObjects` query of Business Data Repository. Each further page is a new `reachableAreas` request, and the area counts toward the daily limit again.

## Error handling

A route query reports most problems in the result, not as an error. Read `status` before you read the route:

| Outcome | What it means |
| --- | --- |
| `status` is `NOT_FOUND` | Navixy ran the search for the points, and the map data has no route, area, or order for them. |
| `status` is `REFUSED` with `INVALID_INPUT` | The points can't be used. For example, no road connects them, a point has no road nearby, or 2 stops of an order are more than 25 km apart. |
| `status` is `REFUSED` with `DAILY_LIMIT_EXCEEDED` | The workspace used its daily limit for this kind of search. In a matrix, the first sources can still have results. |
| A contour with no polygons | The limit is too small next to the largest limit of the same area. The contour reaches no geo objects. |
| `geoObjects` is null, with a `PERMISSION_DENIED` error | The role can't read geo objects. The response still has the area. |

Some mistakes fail the whole query. These errors use the shared format, which [Error handling](../../error-handling.md) describes.

| Code | When it occurs | How to resolve |
| --- | --- | --- |
| `VALIDATION_ERROR` | A request has more than one route, area, or order. | Send each one in its own request. |
| `VALIDATION_ERROR` | A route has fewer than 2 or more than 20 waypoints, or an order has fewer than 3 or more than 20 stops. | Correct the list that `extensions.field` names. |
| `VALIDATION_ERROR` | A matrix has more than 2,500 sources, targets, or pairs. | Split the matrix by sources. |
| `VALIDATION_ERROR` | A reach limit has both `time` and `distance`, or neither. | Send exactly one of the 2 fields in each limit. |
| `PERMISSION_DENIED` | The role doesn't have the `geo.route` feature. | Ask your organization's administrator for a role with the feature. |

A reach limit with both `time` and `distance` returns this error. The example leaves out the tracing fields:

```json
{
  "errors": [
    {
      "message": "Validation error (WrongType@[geo/reachableAreas]) : Exactly one key must be specified for OneOf type 'GisReachLimitInput'.",
      "path": ["geo", "reachableAreas"],
      "extensions": {
        "type": "https://api.navixy.com/errors/validation",
        "title": "Validation Error",
        "status": 400,
        "code": "VALIDATION_ERROR"
      }
    }
  ]
}
```

### How to handle a reach limit with 2 values

Send 2 limits instead of one: `[{ time: "PT10M" }, { distance: 5000 }]`. Each limit returns its own contour, so you get one contour for the time and one contour for the distance.

### How to handle a refused route

Read `refusalReason`. For `INVALID_INPUT`, check the points: move a point that is far from any road, or remove it. For `PROVIDER_UNAVAILABLE`, `IN_FLIGHT_LIMIT_EXCEEDED`, and `SERVICE_UNAVAILABLE`, wait before you retry, and wait longer after each refusal. See [Why an input is refused](../how-gis-search-works.md#why-an-input-is-refused).

## See also

* [Routes and reachable areas](../api-reference/routes.md): Learn about the route queries, their inputs, and their result types.
* [How GIS search works](../how-gis-search-works.md): Learn how results match inputs, and how daily limits count searches.
* [Finding addresses and places](finding-addresses-and-places.md): Get the coordinates of a stop from its address.
* [Creating geofences, POIs, and routes](../../business-data-repository/guides/creating-geofences-pois-and-routes.md): Store customer sites as geo objects, so that a reachable area can list them.
* [Reading a vehicle trip history](../../tracking/guides/reading-a-vehicle-trip-history.md): Compare a planned route with the trips that the vehicle made.
