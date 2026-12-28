---
description: Configure inbound and outbound firewall rules for Navixy on-premise. Includes port requirements and estimated bandwidth for deployments with 2,000 active GPS devices.
tags:
  - legacy
---

# Network

{% include "../../../.gitbook/includes/legacy-note.md" %}

## Network ports

The following **inbound** ports must be opened on the server:

* 80 TCP - HTTP communication
* 443 TCP - HTTPS communication. If you don't plan to use HTTPS this is not necessary
* 4779, 6994, 7669, 7677, 7685, 7761 and ranges 46982-47000 and 47650-47780 TCP/UDP - for tracker communications

List of network ports used for devices can be shortened to only allow [ports actually used by your devices](https://www.navixy.com/devices/).

{% hint style="warning" %}
Don't open port 8383 to the internet. It's an internal port for Air Console, and only Nginx connects to it. Your browser reaches Air Console through Nginx, which passes `/console` requests to port 8383. If Nginx runs on a separate server, open port 8383 on the Navixy server to the Nginx server only.

Before build 2026.07, the Navixy Admin Panel could connect to port 8383 directly. If you use an earlier build, check that Air Console still works after you close the port.
{% endhint %}

Additionally, the following **outbound** ports needs to be open:

* Ports 443 and 32233 to the `auth.navixy.com` and `httpauth.navixy.com` hosts - mandatory for license authorization and tracking service operation
* Port 443 to `sms.navixy.com` and `geocoder.navixy.com` - required for operation of application push service and geocoder service (if applicable according to tariff)
* Port 123 to public network, or to selected NTP server - For time synchronization (correct time is critical for platform functioning)

{% hint style="danger" %}
Connection to `auth.navixy.com` is crucial. Services will not work without proper authorization.
{% endhint %}

## Traffic

Navixy platform requires a constant exchange of data with GPS trackers, as well as downloading map tiles from map providers, resulting in a steady network traffic. However, the average network load is relatively small, and most standard ISP's unlimited plans should suffice. For 2000 GPS tracking devices, the approximate network load is as follows:

**Incoming:**

Average 200-400 kBit/s

With occasional peaks up to 800 kBit/s

**Outgoing:**

Average 300-800 kBit/s

With occasional peaks up to 6 MBit/s

It's important to note that these are estimates and may vary depending on the actual usage of the GPS devices and the number of map tiles being downloaded. Therefore, it's recommended to monitor the network traffic regularly and adjust the network bandwidth accordingly. Keep in mind that the number 2000 was taken as an example, but it should give a general idea of the network consumption. However, the actual traffic consumption will depend on the used trackers, so it's important to consider some overhead, especially if you plan to use more than 2000 trackers. Additionally, since outgoing traffic is prevalent, it may be advantageous to select an ISP plan that corresponds with your anticipated network usage.
