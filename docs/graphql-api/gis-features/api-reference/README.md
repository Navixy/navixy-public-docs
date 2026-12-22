---
description: >-
  How the GIS Features reference is organized: one page per concept for
  addresses, routes and reachable areas, roads and speed limits, and time zones.
tags:
  - reference
  - beta
---

# GIS Features API reference

The GIS Features API reference documents every query and type of GIS Features, grouped into one page per concept. Each page covers its queries, its object and input types, and its enums, with a field table for every type.

The reference states what each query and field is. To learn how to use them together, see the [GIS Features guides](../guides/README.md). To learn the rules that apply to every query, see [How GIS search works](../how-gis-search-works.md). For the GraphQL fundamentals behind the notation, see [GraphQL basics](../../graphql-basics/), including the [type syntax](../../graphql-basics/#type-syntax) that the field tables use.

## Where the operations live

All GIS Features queries are nested under the `geo` field of the `Query` type: `query { geo { addresses(...) { ... } } }`. GIS Features has no mutations and no subscriptions. The type names start with `Gis`, such as `GisAddress` and `GisRoute`.

One field returns records of another product. `GisReachContour.geoObjects` lists geo objects, which [Business Data Repository](../../business-data-repository/README.md) owns, with the same filter, order, and paging as its `geoObjects` query.

## Pages

<table><thead><tr><th width="240">Page</th><th>Covers</th></tr></thead><tbody><tr><td><a href="addresses.md">Addresses</a></td><td>The queries <code>addresses</code>, <code>addressSearch</code>, <code>userAddressSearch</code>, and <code>userPointAddress</code>, the address with its parts (<code>GisAddress</code>), and the types that every GIS Features query uses: points, result statuses, refusal reasons, sources, and attribution.</td></tr><tr><td><a href="routes.md">Routes and reachable areas</a></td><td>The queries <code>routes</code>, <code>routeMatrix</code>, <code>reachableAreas</code>, and <code>stopOrders</code>, with the route and its legs (<code>GisRoute</code>), the contours of a reachable area, and the travel profiles.</td></tr><tr><td><a href="roads.md">Roads and speed limits</a></td><td>The queries <code>nearestRoads</code> and <code>roadsAlongTrack</code>, with the road, its speed limit, and the intervals where a track was over the limit.</td></tr><tr><td><a href="time-zones.md">Time zones</a></td><td>The query <code>timeZones</code> and the time zone that it returns for a point.</td></tr></tbody></table>

## Shared types

The scalars that GIS Features shares with the other products, such as `Latitude`, `Longitude`, `Locale`, and `Duration`, are on the [Common resources](../../core-api-reference/common.md) page. The [Core API reference](../../core-api-reference/README.md) indexes the reference pages of every product.

## How the reference pages are structured

Every page follows the same order: queries, then the page's objects, inputs, and enums. Field tables use the GraphQL type notation, where `!` marks a value that is never null and `[...]` marks a list: see [Type syntax](../../graphql-basics/#type-syntax).

## Other ways to explore the API

* [Public GraphQL schema](../../developer-resources/public-graphql-schema.md): The full type system split into several files.
* [Introspection](../../graphql-basics/#introspection): Explore the schema from your own GraphQL client.

## See also

* [GIS Features overview](../README.md): Learn what GIS Features covers and how its concepts fit together.
* [GIS Features guides](../guides/README.md): Build an address search and a delivery route from these queries.
* [How GIS search works](../how-gis-search-works.md): Learn how results match inputs, and how daily limits count searches.
* [Error handling](../../error-handling.md): Learn the error structure, the codes, and the common error scenarios.
