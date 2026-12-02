---
title: Addresses aren't geocoded (shown only as coordinates)
description: "System reaches geocoding limit (100k–500k daily calls); Basic plan allows 100k, Premium allows 500k geocoding requests per day"
tags:
  - legacy
---

# Addresses aren't geocoded (shown only as coordinates)

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

My addresses are showing as only coordinates, what’s going on?

## Answer

If your device locations and reports are showing coordinates only and not the associated address, the most likely culprit is that the system has reached the geocoding limit set on the system. This operation is taxing on the system, so a limit was put in place to prevent it from being overloaded.

Regarding the limits, Navixy's Basic GIS package allows for up to 100,000 geocoding calls a day per user and Premium GIS packages allow for up to 500,000 calls a day per user. This limit is reset at 00:00 UTC+0. If you wish to increase this limit, please reach out to your Customer Success Manager.

## Links

* [On-premise GIS](https://app.gitbook.com/s/kUnMmePH99SsdChtqqu7/on-premise/how-to-guide/configuration/maps-and-gis)
