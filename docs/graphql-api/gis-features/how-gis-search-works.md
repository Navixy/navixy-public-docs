---
description: >-
  How the GIS Features queries of Navixy GraphQL API return a result for each
  input, why an input is refused, and how daily limits count searches.
tags:
  - fundamentals
  - beta
---

# How GIS search works

A GIS Features query searches for addresses, routes, roads, or time zones for the points or the search texts that you send. This page explains how the 11 GIS Features queries return results and why an input gets no result. It also explains how the daily limits count your requests, and how to credit, store, and draw the results. It's for developers who add address search, routing, or speeding checks to an app. For the requests themselves, see [Finding addresses and places](guides/finding-addresses-and-places.md) and [Planning a delivery route](guides/planning-a-delivery-route.md).

## What each query returns

All GIS Features queries are nested under the `geo` field of the `Query` type: `query { geo { addresses(...) { ... } } }`. Most queries accept a list of inputs, such as points or search texts, and return one result for each input.

| Query | Returns | Inputs in one request |
| --- | --- | --- |
| [addresses](api-reference/addresses.md#addresses) | The address of each point | Up to 100 points |
| [addressSearch](api-reference/addresses.md#addresssearch) | The places that match each search text | Up to 20 searches |
| [userAddressSearch](api-reference/addresses.md#useraddresssearch) | The places that match one search text that a person submitted in your app | 1 search |
| [userPointAddress](api-reference/addresses.md#userpointaddress) | The address of one point that a person clicked on the map | 1 point |
| [routes](api-reference/routes.md#routes) | The route through a list of waypoints, with its distance, duration, and line | 1 route with 2 to 20 waypoints |
| [routeMatrix](api-reference/routes.md#routematrix) | The travel time and the road distance from each source point to each target point | Up to 2,500 sources, 2,500 targets, and 2,500 pairs |
| [reachableAreas](api-reference/routes.md#reachableareas) | The area that a vehicle or a person can reach from a point within a time or a distance | 1 area with 1 to 4 limits |
| [stopOrders](api-reference/routes.md#stoporders) | The order in which to visit a list of stops, with the route in that order | 1 order with 3 to 20 stops |
| [nearestRoads](api-reference/roads.md#nearestroads) | The road nearest to each point, with its speed limit | Up to 100 points |
| [roadsAlongTrack](api-reference/roads.md#roadsalongtrack) | The road under each point of a track, and the intervals where the speed was over the limit | 1 track with up to 500 points |
| [timeZones](api-reference/time-zones.md#timezones) | The time zone of each point | Up to 100 points |

On this page, a search is the work that Navixy does for one input, such as one point, one search text, or one route.

## Which address query to use

Use the 2 `user` queries for one action of a person in your app, and the list queries for everything else:

* Send a search that a person submits, with Enter or a search button, to `userAddressSearch`. Send the suggestions while the person types, and the searches that your app sends by itself, to `addressSearch`.
* Send a point that a person clicks on the map to `userPointAddress`. Send lists of points, such as the positions of a track, to `addresses`.

Where the workspace's plan includes a commercial source, the `user` queries can return results from that source. The result then says so in its `source`, `attribution`, and `storage` fields. See [How to credit and store results](#how-to-credit-and-store-results). Without such a plan, the `user` queries return the same results as `addressSearch` and `addresses`.

## How results match inputs

A query returns one result for each input, in the order of the inputs. An empty list returns an empty list. To find the result of an input, use the input's position in the list. `userAddressSearch` and `userPointAddress` accept one input and return one result, not a list.

Each result has 3 fields. The following table shows them for `addresses`:

| Field | What it has |
| --- | --- |
| `status` | The outcome of the search: `FOUND`, `NOT_FOUND`, or `REFUSED`. |
| `address` | The address. It's null unless `status` is `FOUND`. |
| `refusalReason` | Why Navixy didn't run the search for the input. It's null unless `status` is `REFUSED`. |

The other queries name the second field after what they return: `matches`, `route`, `leg`, `area`, `stopOrder`, `road`, or `timeZone`.

`status` has one of 3 values:

<table><thead><tr><th width="136">Status value</th><th>Meaning</th></tr></thead><tbody><tr><td><code>FOUND</code></td><td>The input has a result.</td></tr><tr><td><code>NOT_FOUND</code></td><td>Navixy ran the search for the input, and the map data has nothing for it. For example, no place matches the search text.</td></tr><tr><td><code>REFUSED</code></td><td>Navixy didn't run the search for the input, or received no result for it. <code>refusalReason</code> says why. The other inputs of the request keep their results.</td></tr></tbody></table>

A refused input isn't a GraphQL error: the API returns it as a result. Read `status` in every result.

2 queries arrange their results in another way:

* `routeMatrix` returns `rows`, one row for each source, in the order of `sources`. Each row has `legs`, one leg result for each target, in the order of `targets`.
* `roadsAlongTrack` accepts one track and returns one result for each point after the context points. The context points are the first points of the track, up to 5. They help to match the next points to roads, and they get no result.

In `addresses` and `routeMatrix`, points that are very close to each other can get the same result. For example, for 2 such points, `addresses` can return the address of a point near both.

## Why an input is refused

`refusalReason` says why an input has no result and whether a retry can help.

| Value of refusalReason | When it occurs | What to do |
| --- | --- | --- |
| `INVALID_INPUT` | Navixy can't run the search for the input. For example, a point has a latitude or a longitude of 0, no road connects the points, or a point has no road nearby. | Correct the input. The same input gets the same refusal again. The exception is `stopOrders`: a retry can return another order. |
| `PROVIDER_UNAVAILABLE` | The service that searches the map data is busy or failing. In `timeZones`, the reason also means that the point is in a time zone that the service can't name yet. | Retry later. A point in such a time zone gets a result only after Navixy updates the service. |
| `DAILY_LIMIT_EXCEEDED` | The workspace used its daily limit for this kind of search. The input doesn't count toward the limit. | Wait until the limit renews at 00:00 UTC. |
| `IN_FLIGHT_LIMIT_EXCEEDED` | The workspace has too many searches in progress at the same moment. The input doesn't count toward the daily limit. | Send fewer requests at the same time, then retry. |
| `SERVICE_UNAVAILABLE` | The API couldn't reach GIS Features, or GIS Features didn't respond in time. | Retry later. |

Navixy can add reasons later. Handle a reason that your app doesn't know as a refusal that you can retry later.

2 queries refuse more than the input that has the mistake:

* In `routeMatrix`, one point with no road nearby can make every pair of the request `INVALID_INPUT`. A request without that point can return the other pairs.
* In `stopOrders`, 2 stops that are more than 25 km apart in a straight line make the whole order `INVALID_INPUT`.

## Which mistakes fail the whole query

Some mistakes return a `VALIDATION_ERROR` instead of results, and Navixy runs no search. The first 2 mistakes fail the query, and the third mistake fails the whole request, with its other queries:

* A list is longer than the query accepts, for example, 101 points in `addresses`. The error names the input in `extensions.field`.
* An input has a value that the query doesn't accept, for example, a `matchLimit` of 11. The error names the input in `extensions.field`, for example, `searches[3].matchLimit`.
* A coordinate is out of its range, for example, a latitude of 95. This error has no `extensions.field`.

See [Error handling](../error-handling.md) to learn the error format and the other error codes.

## Daily limits

Each workspace has a daily limit for each kind of search, such as addresses, address searches, routes, or reachable areas. Everyone in the workspace uses the same limits: your app, the other apps of the workspace, and the people who work in Location Intelligence. The limits renew every day at 00:00 UTC.

The following table lists the default daily limits. Your workspace can have different limits, as with the other [limits of the API](../limits.md).

| Query | Default daily limit |
| --- | --- |
| `addresses`, `addressSearch`, `nearestRoads`, `timeZones` | 1,000,000 searches for each query |
| `routes` | 1,000,000 routes |
| `routeMatrix` | 1,000,000 pairs of a source and a target |
| `reachableAreas` | 100,000 areas |
| `stopOrders` | 10,000 orders |
| `roadsAlongTrack` | 10,000,000 points |

Navixy counts the searches as follows:

* Each input counts as one search. `userAddressSearch` counts toward the limit of `addressSearch`, and `userPointAddress` counts toward the limit of `addresses`.
* In `addresses` and `addressSearch`, equal inputs of one request count once. Inputs are equal when all their values are equal, such as 2 points with the same latitude and longitude. 2 points that are close but not equal count twice.
* In `nearestRoads` and `timeZones`, each input counts, also a repeated one. Remove repeated points before you send a list.
* In `routeMatrix`, each pair of a source and a target counts as one search.
* In `roadsAlongTrack`, each point after the context points counts as one search.
* The geo objects that `reachableAreas` returns don't count. Each further page of geo objects is a new `reachableAreas` request, and its area counts again.
* The address fields and the `snapToRoad` option of [Tracking](../tracking/README.md) use the same searches, and they also count toward the workspace's daily limits. See [Trips and stops](../tracking/api-reference/trips.md).

When the limit has room for only a part of a list, the first inputs get results. The other inputs are refused with `DAILY_LIMIT_EXCEEDED`. In `addresses` and `addressSearch`, an input that equals an input with a result gets that result too. In `routeMatrix`, the first sources get all their legs, and every pair of a later source is refused.

## How to credit and store results

An address, a route, a leg, a reachable area, a road, and a time zone each have 3 fields. The fields say where the data comes from and what you may do with it:

| Field | What it says |
| --- | --- |
| `source` | The data that the result comes from. `OPEN_STREET_MAP` means OpenStreetMap or data built from it. `GOOGLE` means Google Maps Platform, under Google's terms. Only `userAddressSearch` and `userPointAddress` return `GOOGLE`. |
| `attribution` | The credit that you show wherever you show the result. For `OPEN_STREET_MAP`, show "© OpenStreetMap contributors" with the result. For `GOOGLE`, show the attribution that Google's terms require. |
| `storage` | How you may store the result. `UNRESTRICTED` means that you may cache and store it without a time limit. `WORKSPACE_ONLY` means that you may store the result only for the workspace that requested it, and show it only to that workspace. Don't use a stored `WORKSPACE_ONLY` result in place of a new request. |

A search match, an order of stops, and a speeding interval have only `attribution`. Read `source` and `storage` from the address or the route inside them.

Navixy can add values later, so give your code a default branch for a value that it doesn't know. Check the [Addresses](api-reference/addresses.md#gisattribution) reference before you show or store a result with such a value.

## How to draw route lines and area borders

A route's `line` and the borders of a reachable area are encoded polylines with a precision of 6. An encoded polyline is a string that stores a list of points in a compact form. The string stores each point as its difference from the previous point, in millionths of a degree.

Decode the string with a polyline library, and set the library's precision to 6. Most libraries use a precision of 5 by default. With a precision of 5, every decoded coordinate is 10 times too large.

The lines and the borders have these rules:

* The response has `line` only when your query selects it. Leave it out when you need only the distance and the duration.
* A reachable area has one contour for each limit, in the order of the limits. A contour has a list of polygons.
* Each polygon has an `outer` border and a list of `holes`. A hole is a place inside the polygon that the limit doesn't reach.
* Each border is closed: its last point equals its first point.

## Where the data comes from

GIS Features uses OpenStreetMap data, so a result is as complete as the map is at that place:

* An address has a house number only where the map has a house near the point. An address part that the map doesn't name is null.
* A speed limit comes from the road's sign, as the map records it. `speedLimit` is null when the map has no limit for the road.
* A speed limit is the same for both directions. The map's signs for one direction only aren't used, and a limit above 140 km/h is returned as 140.
* A route's duration doesn't depend on the time of day. `arrival` is the departure time plus the duration.
* A time zone is an ID from the [IANA time zone database](https://www.iana.org/time-zones), such as `Europe/Berlin`. The result has no offset, so calculate the offset for a moment with a time zone library.

In the route queries, `profile` chooses the roads that the result uses: `AUTO` for a car, `TRUCK`, `PEDESTRIAN`, or `BICYCLE`. The default is `AUTO`. `TRUCK` uses one default truck size and weight: the request has no field for them.

## Which access the queries need

A GIS Features query needs a role that has the matching feature. Without the feature, the query returns `PERMISSION_DENIED`.

| Feature | Queries |
| --- | --- |
| `geo.read` | `addresses`, `addressSearch`, `userAddressSearch`, `userPointAddress`, and `timeZones` |
| `geo.route` | `routes`, `routeMatrix`, `reachableAreas`, and `stopOrders` |
| `geo.telematics` | `nearestRoads` and `roadsAlongTrack` |

The `geoObjects` field of a reachable area also needs the `read` action on `bdr.geo-object`. Without the action, this field alone is null with a `PERMISSION_DENIED` error, and the response still has the area. See [Roles and products](../authentication/roles-and-products.md) to learn how roles decide what your app can do.

An administrator gives these features in Console: they add the GIS Features product to the role. The product gives all 3 features by default, and the role can narrow it to some of them. See [Configure what a role allows](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/users-and-roles/manage-roles#configure-what-a-role-allows).

## Limits

These limits apply to the inputs of one request. A request over a limit returns `VALIDATION_ERROR`, except where the table says otherwise.

| Query | Limit |
| --- | --- |
| `addresses`, `nearestRoads`, `timeZones` | 100 points |
| `addressSearch` | 20 searches. Each `text` has at most 255 characters, and `matchLimit` is from 1 to 10. |
| `userAddressSearch` | 1 search, with the same rules as a search of `addressSearch` |
| `userPointAddress` | 1 point |
| `routes` | 1 route with 2 to 20 waypoints |
| `routeMatrix` | 2,500 sources, 2,500 targets, and 2,500 pairs of a source and a target |
| `reachableAreas` | 1 area with 1 to 4 different limits. A time limit is from 1 second to 1 hour, and a distance limit is from 1 to 100,000 meters. |
| `stopOrders` | 1 order with 3 to 20 stops. Stops more than 25 km apart are refused with `INVALID_INPUT`. |
| `roadsAlongTrack` | 1 track with 500 points, context points included. The straight distances between its neighboring points add up to at most 100 km. |

The request limits of the whole API, such as query complexity and request rate, also apply. See [Limits](../limits.md).

## See also

* [Finding addresses and places](guides/finding-addresses-and-places.md): Search for an address, and show the address of each vehicle position.
* [Planning a delivery route](guides/planning-a-delivery-route.md): Request a route, order its stops, and compare travel times.
* [GIS Features API reference](api-reference/README.md): Learn about every query and its types.
* [Routes and places](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking/routes-and-places) in Location Intelligence: Learn how users see the same searches on the Tracking map.
