---
description: >-
  How to plan a route through several points, find the assets nearest to a
  place, and check which assets can reach it in time.
tags:
  - how-to
  - beta
---

# Plan routes and find nearby assets

Plan a route on the Tracking map, find the vehicle nearest to a customer by road, or see where an asset can get in 30 minutes.

{% hint style="info" %}
**Access**

You see only the assets and geo objects that your role lets you see. To save a reachable area as a geo object, your role must also let you create geo objects. See [Access to Tracking](README.md#access-to-tracking).
{% endhint %}

## Plan a route through several points

The **Plan route** panel builds a route by road through the points that you add, in the order you add them. A point can be an address, a geo object, coordinates, or any place on the map. A route has up to 20 points.

To plan a route, follow these steps:

1. Click **Tracking** on the sidebar.
2. On the map toolbar, click <picture><source srcset="../.gitbook/assets/icons/directions-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions.svg" alt="Plan route" data-size="line"></picture> to open the **Plan route** panel.
3. In the empty field, enter the address or the geo object's name of the first point.
4. Select the point in the list of results. You can also click the place on the map instead.
5. Add the other points in the same way, in the order that you want to visit them.
6. Optional: To end the route where it started, check **Return to the start**.
7. Select the travel mode: <picture><source srcset="../.gitbook/assets/icons/directions_car-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_car.svg" alt="Car" data-size="line"></picture>, <picture><source srcset="../.gitbook/assets/icons/local_shipping-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/local_shipping.svg" alt="Truck" data-size="line"></picture>, <picture><source srcset="../.gitbook/assets/icons/directions_walk-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_walk.svg" alt="On foot" data-size="line"></picture>, or <picture><source srcset="../.gitbook/assets/icons/directions_bike-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_bike.svg" alt="Bicycle" data-size="line"></picture>.
8. Optional: To see the arrival time for a later start, click **Later** and set the **Departure time**.

The map shows the route, and the panel shows its distance, travel time, and arrival time. To change the order of the points, move the cursor to a point and drag <picture><source srcset="../.gitbook/assets/icons/drag_indicator-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/drag_indicator.svg" alt="Drag to reorder" data-size="line"></picture> that appears next to it. To move a point, drag its marker on the map.

If no road leads to a point, the panel says so. Move the point closer to a road or remove it.

To start a route from a place on the map, right-click the place and click **Route from here**. **Route to here** makes the place the last point. Closing the panel removes the route.

You can't save, print, or send a route.

### Optimize the order of points

**Optimize order** finds an order of the points that takes less time. The first point stays first, and the last stays last. If **Return to the start** is checked, the route ends at the first point. Every other point can move.

You need a route with at least 3 points, and every point must be within 25 km of the others in a straight line. With exactly 3 points, check **Return to the start** first.

To optimize the order, follow these steps:

1. Plan a route, as described in [Plan a route through several points](#plan-a-route-through-several-points).
2. Under the route's distance and travel time, click **Optimize order**.
3. Compare the **Current** and the **Optimized** distance and travel time. The map shows the points in the new order.
4. Click **Apply** to use the new order, or **Cancel** to keep the current one.

If a point is too far from the others, it's marked in the list and on the map. Remove it or move it, then try again. The same points can get a different order each time.

## Find the assets nearest to a place

The **Nearest assets** panel lists the assets that can get to a place first by car. Use it to find which vehicles are closest to a customer or an accident.

To find the nearest assets, follow these steps:

1. Click **Tracking** on the sidebar.
2. Right-click the place on the map. To find an address first, click <picture><source srcset="../.gitbook/assets/icons/search-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/search.svg" alt="Search addresses and geo objects" data-size="line"></picture> on the map toolbar, enter the address, and select it.
3. In the window with the place's details, click **Nearest assets**.
4. Optional: To list more or fewer assets, or only the moving ones, click <picture><source srcset="../.gitbook/assets/icons/tune-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/tune.svg" alt="Filter" data-size="line"></picture> and change the settings.
5. To see the route from an asset to the place, click <picture><source srcset="../.gitbook/assets/icons/route-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/route.svg" alt="Plan route" data-size="line"></picture> in its entry.

The panel lists the assets by their travel time to the place, the fastest first. By default, it lists 10 assets and only the assets that the map shows. To learn what the settings do, see [Nearest assets](routes-and-places.md#nearest-assets).

The list doesn't change as the assets move. To update it, right-click the place again and click **Nearest assets**.

## Check which assets can reach a place in time

A reachable area shows how far one can travel from a place by road in a set time. Its panel also lists the assets that can get to that place within each time. For example, you can check which vehicles can get to a site within 15 minutes. The place can be any place on the map or one of your geo objects.

To check which assets can reach a place, follow these steps:

1. Click **Tracking** on the sidebar.
2. Right-click the place on the map.
3. In the window with the place's details, click **Show reachable area**. To start from a geo object instead, click <picture><source srcset="../.gitbook/assets/icons/radar-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/radar.svg" alt="Show reachable area" data-size="line"></picture> in its entry in the **Geo objects** panel.
4. Select up to 4 travel times. To limit the distance instead, click **Distance by road** and select the distances.
5. Select the travel mode: <picture><source srcset="../.gitbook/assets/icons/directions_car-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_car.svg" alt="Car" data-size="line"></picture>, <picture><source srcset="../.gitbook/assets/icons/local_shipping-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/local_shipping.svg" alt="Truck" data-size="line"></picture>, <picture><source srcset="../.gitbook/assets/icons/directions_walk-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_walk.svg" alt="On foot" data-size="line"></picture>, or <picture><source srcset="../.gitbook/assets/icons/directions_bike-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_bike.svg" alt="Bicycle" data-size="line"></picture>.

The map draws one area for each limit. Under **Assets that reach the start**, the panel lists the assets that can get to the place, grouped by limit. Each asset is listed once, under the lowest limit that it meets. It checks the 50 assets nearest to the place in a straight line.

The list uses the assets' positions at the time it shows. To check again with their current positions, click **Refresh**.

## Show where an asset can get in a set time

An asset's reachable area shows how far the asset can travel by road from its current position. The panel also lists the geo objects inside the area, such as the customer sites that a van can reach in 20 minutes. The area moves with the asset.

The asset must have a position. To show its reachable area, follow these steps:

1. Click **Tracking** on the sidebar.
2. Click the asset's marker on the map.
3. In the small window next to the marker, click <picture><source srcset="../.gitbook/assets/icons/radar-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/radar.svg" alt="Show reachable area" data-size="line"></picture>.
4. Select up to 4 travel times. To limit the distance instead, click **Distance by road** and select the distances.
5. Select the travel mode.

The map draws one area for each limit. **Geo objects in the reachable area** lists the geo objects that the asset can reach, grouped by limit. Each geo object is listed once, under the lowest limit. While the panel is visible, the area is drawn again when the asset moves 300 m or more and at least 30 seconds have passed.

You can also click <picture><source srcset="../.gitbook/assets/icons/radar-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/radar.svg" alt="Show reachable area" data-size="line"></picture> in the header of the asset's details panel.

### Save a reachable area as a geo object

You can keep a reachable area as a geo object, for example, as the delivery zone of a depot. The area can start from a place, a geo object, or an asset. Then you can show it on the map later or use it in a notification rule. Your workspace needs at least one geo object type, and your role must let you create geo objects.

To save an area, follow these steps:

1. Show the reachable area, as described in [Check which assets can reach a place in time](#check-which-assets-can-reach-a-place-in-time).
2. In the legend, click <picture><source srcset="../.gitbook/assets/icons/add_location_alt-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/add_location_alt.svg" alt="Create geo object" data-size="line"></picture> next to the limit whose area you want.
3. If your workspace has several geo object types, select the type.
4. In the geo object form, check the name and change it if you need to.
5. Click **Create geo object**.

The new geo object appears in the **Geo objects** panel. To learn more about geo objects, see [Geo objects](../bdr/geo-objects/).
