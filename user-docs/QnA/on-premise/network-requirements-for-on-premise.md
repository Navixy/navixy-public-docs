---
title: Network requirements for On-premise
description: "Inbound ports: 80, 443, and device ports. Outbound: 443 and 32233 for the license, 123 for NTP, 443 for push and geocoding"
tags:
  - legacy
---

# Network requirements for On-premise

{% include "../.gitbook/includes/legacy-note.md" %}

## What are the network requirements for On-Premise platform?

The main network requirements are server availability from client PCs, server availability for tracking devices and outbound access to the authentication server. For more information, check the instructions on the Navixy website.

## Which ports must be open?

Open these **inbound** ports on the server:

* 80 and 443 - for HTTP/HTTPS connections, e.g. for client access or API operation
* 4779, 6994, 7669, 7677, 7685, 7761 and ranges 46982-47000 and 47650-47780 - for tracking devices connection.

Allow these **outbound** connections from the server. You don't need to open ports 32233 and 123 to incoming connections:

* 443 and 32233 to `auth.navixy.com` and `httpauth.navixy.com` - for checking the platform license
* 443 to `sms.navixy.com` and `geocoder.navixy.com` - for push notifications and geocoding (if applicable according to tariff)
* 123 to a public or selected NTP server, for time synchronization

{% hint style="info" %}
You do not need to open the entire pool of ports to connect devices. You can reduce the list of ports to only the necessary ones - check which ports your devices use on our website: [https://www.navixy.com/devices/](https://www.navixy.com/devices/)
{% endhint %}

Don't open port 8383 to the internet. It's an internal port for Air Console, and your browser reaches Air Console through Nginx. If Nginx runs on a separate server, open port 8383 on the Navixy server to the Nginx server only.

## What external resources does the platform use?

During its operation, the platform accesses the following external network resources:

* auth.navixy.com and httpauth.navixy.com - licensing server;
* sms.navixy.com - push notification server;
* geocoder.navixy.com - geocoding server (converting coordinates to addresses);
* {a,b,c}-tiles.x-gpsmail.com, tiles.x-gpsmail.com - OSM map data server (map tiles);
* maps.googleapis.com - Google Maps, only applicable if you are using the Premium GIS package.
* Any third-party optional mapping and geocoding resources, if applied.
* SMS and email message gateways, if applied.
* Third-party user applications and iframe web-pages, if applied.

## Links

* [Network](https://app.gitbook.com/s/kUnMmePH99SsdChtqqu7/on-premise/how-to-guide/requirements/network)
