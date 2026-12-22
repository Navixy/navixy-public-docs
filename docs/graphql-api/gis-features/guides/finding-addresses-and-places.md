---
description: >-
  Find addresses with Navixy GraphQL API: search for a place by text, read the
  address of each vehicle position, and handle the inputs that get no result.
tags:
  - guide
  - beta
---

# Finding addresses and places

Find the place that matches an address that a dispatcher enters, and show an address for each vehicle position on a map. This guide follows the 2 requests that a dispatch view makes: a search by text, and a search for the addresses of several points.

This guide uses GIS Features, a product served by Navixy GraphQL API. It also shows what the API returns for an input that it can't search for. Your app can then say why an address is missing.

## Prerequisites

You need an access token for the workspace you work in. See [Authentication](../../authentication/README.md) to learn how to get a token and how to send it with a request.

The role of your API key needs the `geo.read` feature. See [Which access the queries need](../how-gis-search-works.md#which-access-the-queries-need).

The examples use a fictional delivery in Hamburg and the positions of 3 fictional vehicles.

## How address searches return results

Both address queries accept a list of inputs and return one result for each input, in the same order. Each result has a `status`: `FOUND`, `NOT_FOUND`, or `REFUSED`. A request with 10 points, one of them at latitude 0, returns 9 addresses and one refusal, not an error. See [How GIS search works](../how-gis-search-works.md#how-results-match-inputs) to learn the statuses and the refusal reasons.

| Part of a dispatch view | API data | What the API provides |
| --- | --- | --- |
| Address search field | `addressSearch` | The places that match a text, each with a point, a name, and an address in parts. |
| Addresses in a vehicle list | `addresses` | The address of each point, as one line and in parts. |
| Credit line under the map | `attribution` | The credit that you show with every address. |

## Example scenario: Showing a delivery address and vehicle addresses

A dispatcher enters the address of a delivery in Hamburg. The dispatch view puts the place on the map and shows the current address of each vehicle next to its name.

To build the view, follow these steps:

{% stepper %}
{% step %}

### Search for the delivery address

In `addressSearch`, send the text that the dispatcher entered. The query accepts up to 20 searches in one request, and this example sends one search. When the dispatcher submits the search with Enter or a search button, you can send it to `userAddressSearch` instead. It accepts one search with the same fields and returns one result. See [Which address query to use](../how-gis-search-works.md#which-address-query-to-use).

```graphql
query FindDeliveryAddress {
  geo {
    addressSearch(
      searches: [
        {
          text: "Rathausmarkt 1, Hamburg"
          preferredBounds: {
            northWest: { lat: 53.75, lng: 9.70 }
            southEast: { lat: 53.39, lng: 10.33 }
          }
          countryCodes: ["DE"]
          matchLimit: 3
        }
      ]
      language: "en"
    ) {
      status
      refusalReason
      matches {
        displayName
        point { lat lng }
        address { text street house postcode locality countryCode }
        attribution
      }
    }
  }
}
```

Parameters:

* `text`: The text to search for, such as a street and a city. It has at most 255 characters and can't be blank.
* `preferredBounds`: The map area that the dispatcher looks at, as its north-west and south-east corners. Matches inside the area come first. Matches outside it are still returned, lower in the list.
* `countryCodes`: The countries to search in, as 2-letter codes. The example searches only in Germany. An empty list searches in every country.
* `matchLimit`: The largest number of matches to return, from 1 to 10. The default is 10. The example asks for 3, because the view shows a short list.
* `language`: The language of the names in the response, as a language tag such as `en` or `pt-BR`. The argument is required. With `en`, the response below has the English name of the street.

Response:

```json
{
  "data": {
    "geo": {
      "addressSearch": [
        {
          "status": "FOUND",
          "refusalReason": null,
          "matches": [
            {
              "displayName": "Rathaus, 1, City Hall Marketplace, Altstadt, Hamburg-Mitte, Hamburg, 20095, Germany",
              "point": {
                "lat": 53.5503287,
                "lng": 9.9925658
              },
              "address": {
                "text": "Rathaus, City Hall Marketplace, 1, Hamburg-Mitte, Hamburg, Germany, 20095",
                "street": "City Hall Marketplace",
                "house": "1",
                "postcode": "20095",
                "locality": "Hamburg",
                "countryCode": "DE"
              },
              "attribution": "OPEN_STREET_MAP"
            },
            {
              "displayName": "Deutsche Post, 1, City Hall Marketplace, Altstadt, Hamburg-Mitte, Hamburg, 20095, Germany",
              "point": {
                "lat": 53.5504942,
                "lng": 9.9926529
              },
              "address": {
                "text": "Deutsche Post, City Hall Marketplace, 1, Hamburg-Mitte, Hamburg, Germany, 20095",
                "street": "City Hall Marketplace",
                "house": "1",
                "postcode": "20095",
                "locality": "Hamburg",
                "countryCode": "DE"
              },
              "attribution": "OPEN_STREET_MAP"
            },
            {
              "displayName": "Polizeikommissariat 14, Rathauswache, 1, City Hall Marketplace, Altstadt, Hamburg-Mitte, Hamburg, 20095, Germany",
              "point": {
                "lat": 53.5499384,
                "lng": 9.9922557
              },
              "address": {
                "text": "Polizeikommissariat 14, Rathauswache, City Hall Marketplace, 1, Hamburg-Mitte, Hamburg, Germany, 20095",
                "street": "City Hall Marketplace",
                "house": "1",
                "postcode": "20095",
                "locality": "Hamburg",
                "countryCode": "DE"
              },
              "attribution": "OPEN_STREET_MAP"
            }
          ]
        }
      ]
    }
  }
}
```

The response has one result, because the request has one search. A `FOUND` result has at least one match. Here the 3 matches are 3 places at the same address.
{% endstep %}

{% step %}

### Put the match on the map

Each match has the values that the view needs:

* `point`: The place's coordinates. Put the marker here.
* `displayName`: The place's name as the map data has it, with the areas around it.
* `address.text`: The address on one line. Show this line in the search results.
* `address.street`, `house`, `postcode`, `locality`, and the other parts: The same address in parts, for a form with separate fields. A part that the map data doesn't name is null.
* `attribution`: The credit to show with the match. See [How to credit and store results](../how-gis-search-works.md#how-to-credit-and-store-results).

When the search returns several matches, show them as a list and let the dispatcher choose. The matches inside the preferred area come before the matches outside it.
{% endstep %}

{% step %}

### Search for the address of each vehicle position

Send the vehicles' positions in `addresses`. The query accepts up to 100 points in one request. The third point in this example has a latitude and a longitude of 0, to show a refusal.

```graphql
query VehicleAddresses {
  geo {
    addresses(
      points: [
        { lat: 53.5201, lng: 10.0448 }
        { lat: 53.5527, lng: 10.0066 }
        { lat: 0, lng: 0 }
      ]
      language: "en"
    ) {
      status
      refusalReason
      address {
        text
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
      "addresses": [
        {
          "status": "FOUND",
          "refusalReason": null,
          "address": {
            "text": "Peutestraße, 42, Hamburg-Mitte, Hamburg, Germany, 20539",
            "attribution": "OPEN_STREET_MAP"
          }
        },
        {
          "status": "FOUND",
          "refusalReason": null,
          "address": {
            "text": "Hamburg Hauptbahnhof, Nordsteg, Hamburg-Mitte, Hamburg, Germany, 20099",
            "attribution": "OPEN_STREET_MAP"
          }
        },
        {
          "status": "REFUSED",
          "refusalReason": "INVALID_INPUT",
          "address": null
        }
      ]
    }
  }
}
```

The results are in the order of `points`, so the first result belongs to the first vehicle. The query has no `level` argument here, so each address goes down to the house. The address has a house only where the map data has a house near the point.
{% endstep %}

{% step %}

### Show each result by its status

Read `status` before you read `address`, because `address` is null for 2 of the 3 statuses:

| Value of status | What the view shows |
| --- | --- |
| `FOUND` | `address.text`, with the credit that `attribution` names. |
| `NOT_FOUND` | The coordinates. The map data has no address for the point. |
| `REFUSED` | The coordinates. `refusalReason` says whether a retry can help. `INVALID_INPUT` never changes on a retry. |

Show "© OpenStreetMap contributors" wherever the view shows an address with the `OPEN_STREET_MAP` attribution.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
The view finds a place by its address and shows an address for each vehicle. A position that has no address shows its coordinates, and the view credits the source of the addresses.
{% endhint %}

## Requesting a shorter address

The `level` argument of `addresses` sets how detailed the address is. The default is `HOUSE`.

| Value of level | The address goes down to |
| --- | --- |
| `COUNTRY` | The country only. |
| `PROVINCE` | The city, town, or village, the same as `LOCALITY`. The `province` part has the first-level division, such as a state or a region. |
| `LOCALITY` | The city, town, or village. |
| `HOUSE` | The house, where the map data has a house near the point. |

Use `LOCALITY` for a list that shows only the city of each vehicle. One `level` applies to every point of the request.

## Keeping the matches inside an area

By default, `preferredBounds` only orders the matches. To return only the matches inside the area, add `withinBoundsOnly: true` to the search.

* A place, an address, or a point of interest is inside the area when its center is inside.
* A larger place, such as a country or a postcode area, is inside when the rectangle around the place overlaps the area. A search for a country's name within a city's area returns the country.
* A search with no match inside the area returns `NOT_FOUND`.
* `withinBoundsOnly: true` needs `preferredBounds`. Without it, the query fails with a `VALIDATION_ERROR` that names `withinBoundsOnly`.

An area that crosses the 180th meridian has a south-east corner west of its north-west corner. Such an area doesn't order the matches, and `withinBoundsOnly: true` fails with the same `VALIDATION_ERROR`.

## Finding the time zone of a place

A delivery time is local to the delivery address. `timeZones` returns the time zone of each point, for up to 100 points in one request.

```graphql
query DeliveryTimeZone {
  geo {
    timeZones(points: [{ lat: 53.5503, lng: 9.9920 }]) {
      status
      refusalReason
      timeZone {
        zone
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
      "timeZones": [
        {
          "status": "FOUND",
          "refusalReason": null,
          "timeZone": {
            "zone": "Europe/Berlin",
            "attribution": "OPEN_STREET_MAP"
          }
        }
      ]
    }
  }
}
```

`zone` is an ID from the [IANA time zone database](https://www.iana.org/time-zones). The response has no offset. Calculate the offset for the delivery time with a time zone library. A point at sea returns a nautical zone such as `Etc/GMT+3`, which is 3 hours behind UTC.

## Reading the address of a device or a trip

Tracking returns addresses for the positions that it already knows, so you don't send the points yourself:

* [deviceAddress](../../tracking/api-reference/state/README.md#deviceaddress) returns the address of a device's last known position.
* `startAddress` and `endAddress` of a trip return the addresses where the trip started and ended. See [Trips and stops](../../tracking/api-reference/trips.md).

These fields return one line of text, at the house level. A `deviceAddress` request counts toward the workspace's daily limits.

## Error handling

A GIS Features query reports most problems in the result of one input, not as an error. Several outcomes look alike if you read only `address` or `matches`:

| Outcome | What it means |
| --- | --- |
| `status` is `NOT_FOUND` | The map data has no address for the point, or no place for the text. It isn't a failure of the request. |
| `status` is `REFUSED` with `INVALID_INPUT` | Navixy can't run the search for the input, for example, a point with a latitude or a longitude of 0. |
| `status` is `REFUSED` with `DAILY_LIMIT_EXCEEDED` | The workspace used its daily limit for this kind of search. The first inputs of the list can still have results. |
| A null address part | The map data doesn't name this part. The other parts and `text` can still have values. |

Some mistakes fail the whole query. These errors use the shared format, which [Error handling](../../error-handling.md) describes.

| Code | When it occurs | How to resolve |
| --- | --- | --- |
| `VALIDATION_ERROR` | `points` has more than 100 points, or `searches` has more than 20 searches. | Split the list into several requests. |
| `VALIDATION_ERROR` | A search has a blank `text`, a `text` over 255 characters, or a `matchLimit` outside 1 to 10. The error names the input in `extensions.field`. | Correct the value that the error names. |
| `VALIDATION_ERROR` | A latitude is outside -90 to 90, or a longitude is outside -180 to 180. The error has no `extensions.field`. | Read the argument name in the error message, and correct the coordinate. |
| `PERMISSION_DENIED` | The role doesn't have the `geo.read` feature. | Ask your organization's administrator for a role with the feature. |

A latitude of 95 in `timeZones` returns this error. The example leaves out the tracing fields:

```json
{
  "errors": [
    {
      "message": "Validation error (WrongType@[geo/timeZones]) : argument 'points[0].lat' with value 'IntValue{value=95}' is not a valid 'Latitude' - Latitude must be between -90.0 and 90.0, got: 95.0",
      "path": ["geo", "timeZones"],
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

### How to handle a coordinate out of range

Check each coordinate before you send it: a latitude from -90 to 90, and a longitude from -180 to 180. One wrong coordinate fails the whole request, so the other points get no results either. The message names the wrong value by its position in the list, here `points[0].lat`.

### How to handle a refused input

Read `refusalReason`. Correct an `INVALID_INPUT` before you send the input again. For `PROVIDER_UNAVAILABLE`, `IN_FLIGHT_LIMIT_EXCEEDED`, and `SERVICE_UNAVAILABLE`, wait before you retry, and wait longer after each refusal. For `DAILY_LIMIT_EXCEEDED`, retry after 00:00 UTC. See [Why an input is refused](../how-gis-search-works.md#why-an-input-is-refused).

## See also

* [Addresses](../api-reference/addresses.md): Learn about the address queries, their inputs, and the types that every GIS Features query uses.
* [Time zones](../api-reference/time-zones.md): Learn about the `timeZones` query and its result.
* [How GIS search works](../how-gis-search-works.md): Learn how results match inputs, and how daily limits count searches.
* [Planning a delivery route](planning-a-delivery-route.md): Request a route between the places that you found.
* [Building a live fleet map](../../tracking/guides/building-a-live-fleet-map.md): Read the vehicle positions whose addresses this guide searches for.
