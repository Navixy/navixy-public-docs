---
tags:
  - reference
  - beta
---

# Addresses

The address of a point and the places that match a search text, with the queries that return them. This page also has the types that every GIS Features query uses: points, lookup statuses, refusal reasons, data sources, and attribution. The queries belong to the `geo` field of the `Query` type: `query { geo { addresses { ... } } }`.

## Queries

### addresses

The address of each point, in the order of `points`. At most 100 points; split a longer list
  into several calls. Points very close to each other may share one answer, the address of a point
  near both.

```graphql
addresses(
    points: [GisPointInput!]!
    level: GisAddressLevel! = HOUSE
    language: Locale!
  ): [GisAddressResult!]!
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `points` | `[GisPointInput!]!` | The points to look up. |
| `level` | [GisAddressLevel](#gisaddresslevel)! | The detail of the address: a house's address by default. |
| `language` | [Locale](../../core-api-reference/common.md#locale)! | The language of the names in the answer, such as `de` or `pt-BR`. |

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

<summary>GisAddressResult</summary>

The address of one point.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](#gislookupstatus)! |  |
| `address` | [GisAddress](#gisaddress) | The address. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](#gisrefusalreason) | Why the point was not looked up. Set only when `status` is REFUSED. |

</details>

---

### addressSearch

The places that match each search, in the order of `searches`. At most 20 searches; split a
  longer list into several calls.

```graphql
addressSearch(
    searches: [GisAddressSearchInput!]!
    language: Locale!
  ): [GisAddressSearchResult!]!
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `searches` | `[GisAddressSearchInput!]!` | The searches to run. |
| `language` | [Locale](../../core-api-reference/common.md#locale)! | The language of the names in the answer, such as `de` or `pt-BR`. |

**Input types:**

<details>

<summary>GisAddressSearchInput</summary>

One text to look up.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `text` | `String!` | The text, such as a street and a city. Runs of whitespace count as one space; not blank, at most 255 characters. |
| `preferredBounds` | [GisBoundsInput](#gisboundsinput) | The box where matches are preferred. Matches outside it still count, ranked lower, unless `withinBoundsOnly` is true. Absent: no box is preferred. A box that crosses the 180th meridian ranks nothing, as if absent, since the engine cannot hold such a box. |
| `withinBoundsOnly` | `Boolean!` | True answers only the matches that lie in `preferredBounds`, and a search with none there is NOT_FOUND. A place, an address or a point of interest lies in the box when its centre does; an area such as a country or a postcode area when its bounding box reaches into the box, so "Deutschland" held to a box around Berlin answers Germany. True needs `preferredBounds` whose box does not cross the 180th meridian, since the engine would filter by the rest of the world; otherwise the field fails with VALIDATION_ERROR naming `withinBoundsOnly`. False by default: the box only ranks the matches. |
| `matchLimit` | `Int!` | The most matches the search answers, from 1 to 10. |
| `countryCodes` | [[CountryCode](../../core-api-reference/common.md#countrycode)!]! | The countries the matches lie in; every country when empty. |

</details>

<details>

<summary>GisBoundsInput</summary>

A box of the map between its north-west and south-east corners.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `northWest` | [GisPointInput](#gispointinput)! | The north-west corner. Its latitude is not below the south-east corner's. |
| `southEast` | [GisPointInput](#gispointinput)! | The south-east corner. Its longitude may be west of the north-west corner's: such a box crosses the 180th meridian. |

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

<summary>GisAddressSearchResult</summary>

The places that match one search.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](#gislookupstatus)! |  |
| `matches` | [[GisAddressMatch](#gisaddressmatch)!] | The matches, one or more. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](#gisrefusalreason) | Why the search was not run. Set only when `status` is REFUSED. |

</details>

---

### userAddressSearch

The places that match one search a person submitted, by Enter or a search button. Suggestions while a person types
  go to `addressSearch`, as do searches a client runs on its own. A commercial source may answer this field where the
  workspace's plan includes it; `source`, `attribution` and `storage` of each match's address then say so and what
  they require.

```graphql
userAddressSearch(
    search: GisAddressSearchInput!
    language: Locale!
  ): GisAddressSearchResult!
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `search` | `GisAddressSearchInput!` | The search the person submitted. |
| `language` | [Locale](../../core-api-reference/common.md#locale)! | The language of the names in the answer, such as `de` or `pt-BR`. |

**Input types:**

<details>

<summary>GisAddressSearchInput</summary>

One text to look up.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `text` | `String!` | The text, such as a street and a city. Runs of whitespace count as one space; not blank, at most 255 characters. |
| `preferredBounds` | [GisBoundsInput](#gisboundsinput) | The box where matches are preferred. Matches outside it still count, ranked lower, unless `withinBoundsOnly` is true. Absent: no box is preferred. A box that crosses the 180th meridian ranks nothing, as if absent, since the engine cannot hold such a box. |
| `withinBoundsOnly` | `Boolean!` | True answers only the matches that lie in `preferredBounds`, and a search with none there is NOT_FOUND. A place, an address or a point of interest lies in the box when its centre does; an area such as a country or a postcode area when its bounding box reaches into the box, so "Deutschland" held to a box around Berlin answers Germany. True needs `preferredBounds` whose box does not cross the 180th meridian, since the engine would filter by the rest of the world; otherwise the field fails with VALIDATION_ERROR naming `withinBoundsOnly`. False by default: the box only ranks the matches. |
| `matchLimit` | `Int!` | The most matches the search answers, from 1 to 10. |
| `countryCodes` | [[CountryCode](../../core-api-reference/common.md#countrycode)!]! | The countries the matches lie in; every country when empty. |

</details>

<details>

<summary>GisBoundsInput</summary>

A box of the map between its north-west and south-east corners.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `northWest` | [GisPointInput](#gispointinput)! | The north-west corner. Its latitude is not below the south-east corner's. |
| `southEast` | [GisPointInput](#gispointinput)! | The south-east corner. Its longitude may be west of the north-west corner's: such a box crosses the 180th meridian. |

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

<summary>GisAddressSearchResult</summary>

The places that match one search.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](#gislookupstatus)! |  |
| `matches` | [[GisAddressMatch](#gisaddressmatch)!] | The matches, one or more. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](#gisrefusalreason) | Why the search was not run. Set only when `status` is REFUSED. |

</details>

---

### userPointAddress

The address of one point a person clicked on the map. Lists of points, such as the positions of a track, go to
  `addresses`. A commercial source may answer this field where the workspace's plan includes it; `source`,
  `attribution` and `storage` of the address then say so and what they require.

```graphql
userPointAddress(
    point: GisPointInput!
    level: GisAddressLevel! = HOUSE
    language: Locale!
  ): GisAddressResult!
```

**Arguments**

| Name | Type | Description |
| ---- | ---- | ----------- |
| `point` | `GisPointInput!` | The point the person clicked. |
| `level` | [GisAddressLevel](#gisaddresslevel)! | The detail of the address: a house's address by default. |
| `language` | [Locale](../../core-api-reference/common.md#locale)! | The language of the names in the answer, such as `de` or `pt-BR`. |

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

<summary>GisAddressResult</summary>

The address of one point.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](#gislookupstatus)! |  |
| `address` | [GisAddress](#gisaddress) | The address. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](#gisrefusalreason) | Why the point was not looked up. Set only when `status` is REFUSED. |

</details>

---

## Objects

<a id="gisaddressresult"></a>

### GisAddressResult

The address of one point.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](#gislookupstatus)! |  |
| `address` | [GisAddress](#gisaddress) | The address. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](#gisrefusalreason) | Why the point was not looked up. Set only when `status` is REFUSED. |

---

<a id="gisaddresssearchresult"></a>

### GisAddressSearchResult

The places that match one search.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `status` | [GisLookupStatus](#gislookupstatus)! |  |
| `matches` | [[GisAddressMatch](#gisaddressmatch)!] | The matches, one or more. Set only when `status` is FOUND. |
| `refusalReason` | [GisRefusalReason](#gisrefusalreason) | Why the search was not run. Set only when `status` is REFUSED. |

---

<a id="gisaddress"></a>

### GisAddress

An address with its parts. A part the map does not name is null. Show `attribution` wherever the
address is shown.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `text` | `String` | The address on one line, in the order its country writes it. Null when no part reaches it. |
| `countryCode` | `String` | The country's code: two uppercase letters, an [ISO 3166](https://www.iso.org/standard/3166.html)-1 alpha-2 code or a user-assigned one the map uses, such as `XK` for Kosovo. |
| `country` | `String` | The country's name in the language asked for. |
| `province` | `String` | The first-level division, such as a state or a region. |
| `locality` | `String` | The city, town or village. |
| `street` | `String` |  |
| `house` | `String` | The house number or name. |
| `postcode` | `String` |  |
| `bounds` | [GisBounds](#gisbounds) | The box of the place the address names. |
| `source` | [GisSource](#gissource)! | The data the address comes from. More values may come. |
| `attribution` | [GisAttribution](#gisattribution)! | The credit a display of the address needs. More values may come. |
| `storage` | [GisStoragePolicy](#gisstoragepolicy)! | How long the caller may store the address. More values may come. |

---

<a id="gisaddressmatch"></a>

### GisAddressMatch

One place that matches a search. Show `attribution` wherever the match is shown.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `point` | [GisPoint](#gispoint)! | The place's point. |
| `displayName` | `String!` | The place's name as the map writes it, with the areas around it. |
| `address` | [GisAddress](#gisaddress)! | The place's address with its parts. |
| `attribution` | [GisAttribution](#gisattribution)! | The credit a display of the match needs, the same as its address's. More values may come. |

---

<a id="gispoint"></a>

### GisPoint

A point of the map.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `lat` | [Latitude](../../core-api-reference/common.md#latitude)! |  |
| `lng` | [Longitude](../../core-api-reference/common.md#longitude)! |  |

---

<a id="gisbounds"></a>

### GisBounds

A box of the map between its north-west and south-east corners.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `northWest` | [GisPoint](#gispoint)! |  |
| `southEast` | [GisPoint](#gispoint)! |  |

---

## Inputs

<a id="gispointinput"></a>

### GisPointInput

A point of the map.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `lat` | [Latitude](../../core-api-reference/common.md#latitude)! |  |
| `lng` | [Longitude](../../core-api-reference/common.md#longitude)! |  |

---

<a id="gisboundsinput"></a>

### GisBoundsInput

A box of the map between its north-west and south-east corners.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `northWest` | [GisPointInput](#gispointinput)! | The north-west corner. Its latitude is not below the south-east corner's. |
| `southEast` | [GisPointInput](#gispointinput)! | The south-east corner. Its longitude may be west of the north-west corner's: such a box crosses the 180th meridian. |

---

<a id="gisaddresssearchinput"></a>

### GisAddressSearchInput

One text to look up.

| Field | Type | Description |
| ----- | ---- | ----------- |
| `text` | `String!` | The text, such as a street and a city. Runs of whitespace count as one space; not blank, at most 255 characters. |
| `preferredBounds` | [GisBoundsInput](#gisboundsinput) | The box where matches are preferred. Matches outside it still count, ranked lower, unless `withinBoundsOnly` is true. Absent: no box is preferred. A box that crosses the 180th meridian ranks nothing, as if absent, since the engine cannot hold such a box. |
| `withinBoundsOnly` | `Boolean!` | True answers only the matches that lie in `preferredBounds`, and a search with none there is NOT_FOUND. A place, an address or a point of interest lies in the box when its centre does; an area such as a country or a postcode area when its bounding box reaches into the box, so "Deutschland" held to a box around Berlin answers Germany. True needs `preferredBounds` whose box does not cross the 180th meridian, since the engine would filter by the rest of the world; otherwise the field fails with VALIDATION_ERROR naming `withinBoundsOnly`. False by default: the box only ranks the matches. |
| `matchLimit` | `Int!` | The most matches the search answers, from 1 to 10. |
| `countryCodes` | [[CountryCode](../../core-api-reference/common.md#countrycode)!]! | The countries the matches lie in; every country when empty. |

---

## Enums

<a id="gisaddresslevel"></a>

### GisAddressLevel

The detail of the address of a point. The map is asked for the place at that detail, and the
address holds that place's parts and the parts of the areas around it.

| Value | Description |
| ----- | ----------- |
| `COUNTRY` | The country only. |
| `PROVINCE` | Answered as LOCALITY: down to the city, town or village, with the first-level division, such as a state or a region, in `province`. |
| `LOCALITY` | Down to the city, town or village. |
| `HOUSE` | Down to the house, where the map has one near the point. |

---

<a id="gislookupstatus"></a>

### GisLookupStatus

The outcome of one input.

| Value | Description |
| ----- | ----------- |
| `FOUND` | The input has a result. |
| `NOT_FOUND` | The input was looked up, and the map knows nothing for it. |
| `REFUSED` | The input was not looked up, or no answer came for it; `refusalReason` says why. |

---

<a id="gisrefusalreason"></a>

### GisRefusalReason

Why an input was refused. More values may come; a client treats one it does not know as a
refusal worth a later try.

| Value | Description |
| ----- | ----------- |
| `INVALID_INPUT` | The input cannot be looked up, such as a point at zero latitude or zero longitude, or the engine refused it for its points: points further apart than the engine's limit, points that no road connects, a point with no road nearby, or an area too large to answer. An order of stops is refused too when two of its stops lie further apart than 25 km in a straight line. A point of a track is refused too when the track has fewer than two points to send, or when the engine refused the track's request, as for a search radius over its bound. A retry of the same input gets the same answer. In a matrix the refusal can reach pairs whose own points are fine: `routeMatrix` says when, and how a smaller call may answer them. An order of stops is also refused when its route's line is too long to send. A retry may then find another tour, as `stopOrders` describes, with a shorter line. |
| `PROVIDER_UNAVAILABLE` | The engine is not configured, busy or failing, and a later try may be answered. Or the point lies in a time zone the service cannot name yet, and it is answered only after an update of the service. |
| `DAILY_LIMIT_EXCEEDED` | The workspace has used its daily allowance of lookups. The input was not looked up and is not counted; the allowance renews at 00:00 UTC. |
| `IN_FLIGHT_LIMIT_EXCEEDED` | The workspace has too many lookups running at the moment. The input was not looked up and is not counted; a later try, with fewer lookups running, may be answered. |
| `SERVICE_UNAVAILABLE` | The geo service could not be reached or did not answer in time. A later try may be answered. |

---

<a id="gissource"></a>

### GisSource

The data a result comes from: an address, a leg, a route, a reachable area, a road or a time zone.

| Value | Description |
| ----- | ----------- |
| `OPEN_STREET_MAP` | OpenStreetMap or data derived from it, such as the boundaries of time zones, under the Open Database License. |
| `GOOGLE` | Google Maps Platform, a commercial source under Google's terms. It answers only `userAddressSearch` and `userPointAddress`; `storage` says how the result may be kept. |

---

<a id="gisattribution"></a>

### GisAttribution

The credit a display of a result needs.

| Value | Description |
| ----- | ----------- |
| `OPEN_STREET_MAP` | Show \"© OpenStreetMap contributors\". |
| `GOOGLE` | Show the attribution Google's terms ask of a display of Google's content wherever the result is shown. |

---

<a id="gisstoragepolicy"></a>

### GisStoragePolicy

How long a caller may store a result.

| Value | Description |
| ----- | ----------- |
| `UNRESTRICTED` | The result may be cached and stored without a limit. |
| `WORKSPACE_ONLY` | The result may be stored only for the workspace that asked for it, to show it to that workspace. It must not take the place of a later call, and must not be shown to or stored for another workspace. |

---

## See also

* [Pagination](../../pagination.md)
* [Filtering and sorting](../../filtering-and-sorting/README.md)
* [Error handling](../../error-handling.md)
* [Optimistic locking](../../optimistic-locking.md)
* [Limits](../../limits.md)
