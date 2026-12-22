---
description: >-
  GIS Features searches for addresses, routes, reachable areas, roads with their
  speed limits, and time zones for the points and search texts that you send.
tags:
  - overview
  - beta
---

# GIS Features overview

**GIS Features** is the product that searches for addresses, routes, roads, and time zones for the points and the search texts that you send. It's one of the products served by [Navixy GraphQL API](../). [Tracking](../tracking/README.md) returns where your assets are, and GIS Features tell you what is at a position and how to travel between positions.

All GIS Features queries are nested under the `geo` field of the `Query` type. GIS Features have no mutations and no subscriptions. Format, [authentication](../authentication/README.md), and [error handling](../error-handling.md) are covered with the rest of the GraphQL API. For the endpoint and the request headers, see [Getting started](../getting-started.md).

A GIS Features query needs a role with the matching feature, and each workspace has daily limits for the searches. See [Which access the queries need](how-gis-search-works.md#which-access-the-queries-need) and [Daily limits](how-gis-search-works.md#daily-limits).

## Purpose and capabilities

GIS Features allows you to:

- Find the address of a point, and the places that match a search text
- Find the time zone of a point
- Plan a route through several stops, with its distance, duration, arrival time, and line
- Order the stops of a route, and compare travel times between many points
- Find the area that a vehicle or a person can reach from a point, and the geo objects in that area
- Find the road nearest to a point, with its speed limit
- Find the roads along a track, and the intervals where the speed was over the limit

GIS Features has 11 queries. [What each query returns](how-gis-search-works.md#what-each-query-returns) lists them with the inputs that one request accepts, and the [GIS Features API reference](api-reference/README.md) documents each query and its types.

## Key concepts

<table><thead><tr><th width="170">Term</th><th>Definition</th></tr></thead><tbody><tr><td><strong>Search</strong></td><td>The work that Navixy does for one input of a query, such as one point, one search text, or one route. A request with 10 points is 10 searches.</td></tr><tr><td><strong>Result status</strong></td><td>The outcome of one search: <code>FOUND</code>, <code>NOT_FOUND</code>, or <code>REFUSED</code>. Every input gets its own status, so one request can return results and refusals together.</td></tr><tr><td><strong>Refusal reason</strong></td><td>Why Navixy didn't run the search for an input, such as a point that no road connects or a daily limit that is used up. The reason says whether a retry can help.</td></tr><tr><td><strong>Daily limit</strong></td><td>The number of searches of one kind that a workspace can make in a day. Everyone in the workspace uses the same limits, and they renew at 00:00 UTC.</td></tr><tr><td><strong>Attribution</strong></td><td>The credit that you show wherever you show a result. Most data comes from OpenStreetMap, and each result names the credit that it needs.</td></tr><tr><td><strong>Travel profile</strong></td><td>The kind of traveler that a route is for: a car, a truck, a pedestrian, or a bicycle. The profile decides which roads the route uses.</td></tr><tr><td><strong>Reachable area</strong></td><td>The area that a vehicle or a person can reach from a point within a time or a road distance.</td></tr><tr><td><strong>Track</strong></td><td>The points that a vehicle passed, in order, with their times and speeds. GIS Features matches a track to roads and compares its speeds with the speed limits.</td></tr></tbody></table>

## Navigation

The GIS Features documentation has the page How GIS search works, 2 guides, and an API reference with one page per concept.

[How GIS search works](how-gis-search-works.md) explains how the queries return a result for each input and why an input is refused. It also explains how the daily limits count searches, and how to credit and draw the results.

The guides cover 2 views that a fleet application builds from GIS Features:

- [Finding addresses and places](guides/finding-addresses-and-places.md) searches for a place by text and reads the address of each vehicle position. It also shows what to do with a position that has no address.
- [Planning a delivery route](guides/planning-a-delivery-route.md) requests a route through several stops, with its distance, arrival time, and line. It then orders the stops, compares travel times, and finds the area that a vehicle can reach.

The [GIS Features API reference](api-reference/README.md) documents the queries and types, one page per concept:

- [Addresses](api-reference/addresses.md) documents the queries for addresses and address search, and the types that every GIS Features query uses.
- [Routes and reachable areas](api-reference/routes.md) documents the queries for routes, travel times between many points, reachable areas, and the order of stops.
- [Roads and speed limits](api-reference/roads.md) documents the queries for the road nearest to a point and the roads along a track.
- [Time zones](api-reference/time-zones.md) documents the query for the time zone of a point.

For the types that GIS Features shares with the other products, and for an index of the whole API, see the [Core API reference](../core-api-reference/README.md).

{% hint style="warning" %}
The API supports [GraphQL introspection](../graphql-basics/#introspection) for authenticated users. You can also check the public [GraphQL schema](../developer-resources/public-graphql-schema.md).
{% endhint %}
