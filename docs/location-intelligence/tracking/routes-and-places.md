---
description: >-
  Find an address on the Tracking map, plan a route through several points, and
  see which assets can get to a place first.
tags:
  - reference
  - beta
---

# Routes and places

The Tracking map can find an address, plan a route through several points, and show which assets can get to a place first. For example, a dispatcher can find the vehicle nearest to a customer, plan a courier's route, or check which depots a truck can reach in 30 minutes.

These tools work with places on the map: addresses, coordinates, and your geo objects. Each workspace has daily limits on them. See [Daily limits](#daily-limits).

This page describes the tools and their settings. To learn how to use them, see [Plan routes and find nearby assets](plan-routes.md).

<figure><img src="../.gitbook/assets/tracking-plan-route.png" alt="The Tracking page with the Plan route panel open in the place of the Geo objects panel. The panel shows the travel mode icons for car, truck, on foot, and bicycle, then the Points list with 4 numbered points. Each point shows its address and a remove icon, and the distance and travel time to the next point are under it. An empty search field under the points adds a point. Under the list are the Return to the start checkbox, the Now and Later buttons, the route&#x27;s distance, travel time, and arrival time, and the Optimize order button. On the map, a line shows the route by road through 4 numbered markers. The Assets panel is open on the other side of the map. A toolbar at the bottom of the map has a search icon, a route icon, the zoom buttons, a 2D button, and a layers icon."><figcaption><p>The Plan route panel with a route through 4 points</p></figcaption></figure>

Here's what you can do:

* Learn about a place: Right-click any place on the map to see its address, the speed limit of the nearest road, and the geo objects that it's inside.
* Find an address or a geo object: Click <picture><source srcset="../.gitbook/assets/icons/search-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/search.svg" alt="Search addresses and geo objects" data-size="line"></picture> on the map toolbar and enter an address, a geo object's name, or coordinates.
* Plan a route: Click <picture><source srcset="../.gitbook/assets/icons/directions-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions.svg" alt="Plan route" data-size="line"></picture> on the map toolbar to build a route across up to 20 points and see its distance, travel time, and arrival time.
* Find the nearest assets: See which assets will be the first to get to a place by road.
* Show a reachable area: See how far an asset can travel in a set time or which assets can reach a place in that time.

The **Nearest assets** and **Reachable area** panels and the **Plan route** panel open in the place of the **Geo objects** panel. When several of them are open, the last one that you opened is on top. Nearest assets and reachable areas work with assets, so they aren't available when the **Assets** panel is switched to showing GPS devices.

## Place details

Right-clicking any place on the map marks it with a pin and opens a small window with the place's details. Another right-click moves the pin and the window to the new place. Selecting a result of the address search opens the same window.

The window shows the place's coordinates at the top. You can click <picture><source srcset="../.gitbook/assets/icons/content_copy-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/content_copy.svg" alt="Copy" data-size="line"></picture> to copy them. Below, it has the following rows:

<table><thead><tr><th width="160">Row</th><th>What it shows</th></tr></thead><tbody><tr><td><strong>Geo objects</strong></td><td>The geo objects containing the place and their types, up to 100. Click a geo object's name to check it in the <strong>Geo objects</strong> panel and show it on the map. <picture><source srcset="../.gitbook/assets/icons/radar-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/radar.svg" alt="Show reachable area" data-size="line"></picture> next to it shows the geo object's reachable area.</td></tr><tr><td><strong>Address</strong></td><td>The street address of the place. Click <picture><source srcset="../.gitbook/assets/icons/content_copy-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/content_copy.svg" alt="Copy" data-size="line"></picture> to copy it. A dash means that the address is unknown.</td></tr><tr><td><strong>Speed limit</strong></td><td>The speed limit of the road nearest to the place, with the road's name under it. <strong>No limit</strong> means that a sign lifts the speed limit on this road. A dash means that the limit is unknown. At the moment, the speed limits come from <a href="https://www.openstreetmap.org/">OpenStreetMap</a>. More sources will be added later.</td></tr></tbody></table>

4 actions are available in the window:

* **Route from here:** Makes the place the first point of the route in the **Plan route** panel.
* **Route to here:** Makes the place the last point of the route.
* **Nearest assets:** Lists the assets that can get to the place first. See [Nearest assets](#nearest-assets).
* **Show reachable area:** Shows how far one can travel from the place. See [Reachable area](#reachable-area).

If an address or a speed limit is unavailable, the row shows the reason. The other rows still work.

## Address search

<picture><source srcset="../.gitbook/assets/icons/search-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/search.svg" alt="Search addresses and geo objects" data-size="line"></picture> on the map toolbar opens a search field. It finds addresses, geo objects (by name), and coordinates. Results start appearing after you enter 3 characters.

The list shows up to 5 addresses and up to 3 geo objects. Geo objects are listed above addresses. Addresses in the visible part of the map rank higher, so moving the map to the right city helps to find a street.

Coordinates are latitude, then longitude in decimal degrees, for example, 50.0755, 14.4378. A decimal comma works too when a space separates the 2 numbers: 50,0755 14,4378. The search doesn't accept degrees and minutes or the letters N, S, E, and W.

Selecting a result moves the map to the place and opens its details. See [Place details](#place-details). A geo object that you find this way isn't drawn on the map. Clicking its name in the place details draws it. Pressing Enter or clicking <picture><source srcset="../.gitbook/assets/icons/arrow_forward-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/arrow_forward.svg" alt="Search addresses" data-size="line"></picture> opens the first address that matches your text, even if the list shows a geo object above it. To open a geo object, select it in the list.

## Plan route

The **Plan route** panel builds a route by road through the points that you add in the order you add them. It shows the route on the map with its distance, travel time, and arrival time. To open the panel, click <picture><source srcset="../.gitbook/assets/icons/directions-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions.svg" alt="Plan route" data-size="line"></picture> on the map toolbar. You can also open it from **Route from here** and **Route to here** in the place details or <picture><source srcset="../.gitbook/assets/icons/route-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/route.svg" alt="Plan route" data-size="line"></picture> in the **Nearest assets** panel. To learn how to plan a route, see [Plan a route through several points](plan-routes.md#plan-a-route-through-several-points).

### Points

A route can have up to 20 points. Each point can be an address, a geo object, coordinates, or any place on the map. Click the empty field in the list to find addresses, geo objects' names, and coordinates. The result that you select becomes a point. Clicking an empty part of the map adds the place as a point.

You can replace any point with another place. Dragging a point's marker on the map moves the point, and <picture><source srcset="../.gitbook/assets/icons/drag_indicator-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/drag_indicator.svg" alt="Drag to reorder" data-size="line"></picture> changes a point's place in the order. It appears when you move the cursor to a list entry in a route with 2 or more points.

**Return to the start** ends the route at its first point. The return counts as one of the 20 points, so it isn't available when the route already has 20.

**Route from here** replaces the first point with the place. **Route to here** adds the place after a single point or replaces the last point when the route has 2 or more.

Closing the panel removes all the points. While the panel is open, the points stay after you reload the page in the same browser.

### Travel mode and departure

The travel mode decides which roads the route uses. Its options are <picture><source srcset="../.gitbook/assets/icons/directions_car-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_car.svg" alt="Car" data-size="line"></picture>, <picture><source srcset="../.gitbook/assets/icons/local_shipping-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/local_shipping.svg" alt="Truck" data-size="line"></picture>, <picture><source srcset="../.gitbook/assets/icons/directions_walk-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_walk.svg" alt="On foot" data-size="line"></picture>, and <picture><source srcset="../.gitbook/assets/icons/directions_bike-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_bike.svg" alt="Bicycle" data-size="line"></picture>. The default is **Car**.

**Departure** is **Now** by default. **Later** adds a **Departure time** field with a date and a time. The departure changes only the arrival time: travel time doesn't depend on the time of day, as the route doesn't take traffic into account.

### Route summary

Under the points, the panel shows the route's **Distance**, **Travel time**, and **Arrival**. The arrival shows the date when it isn't today. Each point also shows the distance and travel time of its part of the route. The route is rebuilt after each change of its points or settings.

If no road leads to a point, the panel says so. In a route with 3 or more points, it also marks that point in the list and on the map.

You can't save, print, or share a route.

### Point order

**Optimize order** under the route summary finds an order of the points that takes less time. The first and last points keep their places, unless **Return to the start** is checked. Then the route ends at the first point. Every other point can move.

Optimization requires a built route with at least 3 points. With exactly 3 points, it needs **Return to the start**, because the first and the last points don't move. Every point must be within 25 km of every other point in a straight line. A point that is too far is marked in the list and on the map.

The panel compares the **Current** and the **Optimized** distance and travel time, and the map shows the points in the new order. Nothing changes until you click **Apply**. The same points can get a different order each time you optimize them, and the order found isn't always the shortest. To learn how to optimize a route, see [Optimize the order of points](plan-routes.md#optimize-the-order-of-points).

## Nearest assets

The **Nearest assets** panel lists the assets that can get to a place first, by car. For example, you can find the vehicle that can reach a customer before the others. To open this panel, right-click a place on the map and click **Nearest assets**.

The panel identifies the assets closest to the place in a straight line and sorts them by the travel time by road from each asset to the place. An asset that is farther away in a straight line but closer by road can therefore be left out. The travel mode is always **Car**.

Each entry shows the asset's name, travel time, status, the distance by road, and the time the asset's position was received. An asset that has no road to the place is marked as unreachable. Clicking an entry opens the asset. Clicking <picture><source srcset="../.gitbook/assets/icons/route-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/route.svg" alt="Plan route" data-size="line"></picture> in an entry opens the **Plan route** panel with a route from the asset to the place.

<picture><source srcset="../.gitbook/assets/icons/tune-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/tune.svg" alt="Filter" data-size="line"></picture> in the panel header sets which assets the panel checks:

<table><thead><tr><th width="220">Setting</th><th>What it does</th><th>Default</th></tr></thead><tbody><tr><td><strong>Number of assets</strong></td><td>How many assets the panel lists: 5, 10, or 20.</td><td>10</td></tr><tr><td><strong>By status</strong></td><td><strong>Moving</strong> lists only moving assets. <strong>Stopped, idling, or parked</strong> lists only the assets that stand still and are online.</td><td><strong>All</strong></td></tr><tr><td><strong>Hide offline assets</strong></td><td>Leaves out the offline assets.</td><td>Off</td></tr><tr><td><strong>Only assets on the map</strong></td><td>Leaves out the assets that the map doesn't show, for example, because of the search or the status filter of the <strong>Assets</strong> panel.</td><td>On</td></tr></tbody></table>

Navixy remembers these settings in your browser. The list uses the assets' positions at the moment it opened and doesn't change as the assets move. It's updated when you change a setting or open the panel for another place.

If travel times aren't available to you, the panel displays a message and lists the assets by their distance in a straight line.

To learn how to use the panel, see [Find the assets nearest to a place](plan-routes.md#find-the-assets-nearest-to-a-place).

## Reachable area

A reachable area shows how far one can travel from a start in a set time or distance by road. For example, you can see which customers a van can reach in 30 minutes or which vehicles can get to a site within 15 minutes. The map draws one area for each limit that you select.

The start can be a place, a geo object, or an asset. <picture><source srcset="../.gitbook/assets/icons/radar-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/radar.svg" alt="Show reachable area" data-size="line"></picture> opens the **Reachable area** panel from the following locations:

* A place: **Show reachable area** in the place details.
* A geo object: The geo object's entry in the **Geo objects** panel or its row in the place details.
* An asset: The small window next to the asset's marker or the header of the asset's details panel. It's unavailable while the asset has no position.

A geo object's area starts from one point of the geo object. For a single-point geo object, it's that point. For a line, it's the line's first point. For an area, it's the point where the map shows the area's name.

To learn how to show the area of a place, see [Check which assets can reach a place in time](plan-routes.md#check-which-assets-can-reach-a-place-in-time). For an asset's area, see [Show where an asset can get in a set time](plan-routes.md#show-where-an-asset-can-get-in-a-set-time).

### Limits and travel mode

The panel's settings decide what the areas show:

* **Travel time** or **Distance by road:** What the limits measure. The default is **Travel time**.
* Limits: 5, 10, 15, 20, 30, 45, or 60 minutes, or 1, 2, 5, 10, 20, 50, or 100 km. If your units are miles, the distances are 1 to 50 miles. You can select up to 4 limits at once. The defaults are 10, 20, and 30 minutes, or 5, 10, and 20 km.
* Travel mode: <picture><source srcset="../.gitbook/assets/icons/directions_car-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_car.svg" alt="Car" data-size="line"></picture>, <picture><source srcset="../.gitbook/assets/icons/local_shipping-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/local_shipping.svg" alt="Truck" data-size="line"></picture>, <picture><source srcset="../.gitbook/assets/icons/directions_walk-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_walk.svg" alt="On foot" data-size="line"></picture>, or <picture><source srcset="../.gitbook/assets/icons/directions_bike-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/directions_bike.svg" alt="Bicycle" data-size="line"></picture>. The default is **Car**.

Navixy remembers these settings in your browser. The legend lists one row for each limit, in the color of its area. The area of the lowest limit is the darkest. If an area is too small to draw, its row says so. If no road is near the start, or a limit is too large, the panel says that no area was found.

### Asset's area

An asset's area follows the asset as it moves. The map draws it again when the asset is 300 m or more from where the last area started and at least 30 seconds have passed. The area follows the asset only while the panel is visible.

For an asset, the panel lists the geo objects that the asset can reach, grouped by limit. Each geo object is listed once, under the lowest limit. For example, with limits of 10, 20, and 30 minutes, a geo object that the asset reaches in 12 minutes is listed under 20 minutes. A geo object is listed when the area covers any part of it. Each limit lists up to 100 geo objects.

### Assets that reach a place or a geo object

For a place or a geo object, the panel lists the assets that can get to it, grouped by limit in the same way. The panel measures the time or distance from each asset to the start, in the travel mode that you selected. The way back can differ, for example, on one-way streets. The panel checks only the 50 assets nearest to the start in a straight line and informs you when there are more.

The list uses the assets' positions at the shown time. It doesn't change as the assets move. **Refresh** rechecks the current positions. Lines under the list count the assets that need more time or distance than the highest limit, and the assets that can't reach the start by road.

### Geo objects from areas

<picture><source srcset="../.gitbook/assets/icons/add_location_alt-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/add_location_alt.svg" alt="Create geo object" data-size="line"></picture> next to a limit in the legend creates a geo object with the area's shape. It opens the geo object form with the area's shape and a name, for example, "Main Street 5: reachable within 10 min." You can change both before you save. If your workspace has several geo object types, you select the type first. Without any geo object types, the icon is unavailable. Saving requires a role that lets you create geo objects.

To learn about geo objects and their types, see [Geo objects](../bdr/geo-objects/). To learn how to save an area, see [Save a reachable area as a geo object](plan-routes.md#save-a-reachable-area-as-a-geo-object).

## Daily limits

Each workspace has a daily limit for each kind of lookup, such as address searches, routes, reachable areas, or speed limits. When the workspace reaches a limit, the tool says so. Most tools also show when you can try again. The limit renews every day at 00:00 UTC. Everyone in the workspace uses the same limit, so one person's lookups count for everyone.
