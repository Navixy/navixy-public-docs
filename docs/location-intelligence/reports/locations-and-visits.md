---
description: >-
  Locations and visits in Reports: which stays in a geo object count as
  visits, how the minimum visit filters them, and what the tiles, who's
  inside now, the geo objects not visited, the visit log, and the visit
  panel show.
tags:
  - reference
  - beta
---

# Locations and visits

**Locations and visits** shows when your assets entered and left your [geo objects](../bdr/geo-objects/), such as depots, customer sites, or delivery zones, and how long they stayed. Use it to check which sites a vehicle visited in a day, how long vehicles wait at a customer, or which assets were at a depot overnight.

This page describes what the report shows and which stays count as visits. To run the report, see [Manage reports](manage-reports.md#run-a-report).

{% hint style="info" %}
**Access**

**Locations and visits** is in your Reports menu when your role gives access to it. See [Access to Reports](README.md#access-to-reports).
{% endhint %}

## What the report shows

<figure><img src="../.gitbook/assets/reports-locations-and-visits.png" alt="The Locations and visits report next to the Reports menu, where Locations and visits has no lock. At the top of the report are the buttons All assets, All geo objects, the period button for yesterday, Minimum visit duration: 2 minutes, and Run. Under them are the time zone of the report and the line Data up to. Four tiles show the totals: Total visits, Geo objects visited, Assets with visits, and Average duration. Assets within geo objects now has Expand all and Collapse all, the line with the time of the latest data, and an expanded group for the Belgrade city geo object, with 8 assets and how long each has been inside. Under it, Geo objects not visited is collapsed, with 7/8 next to the heading. The Visit log lists visits to the Central depot geo object with the asset, the entry, the exit, and the duration. The Ask AI button is at the top of the page."><figcaption><p>Locations and visits: the totals in the tiles, the assets inside a geo object now, and the visit log</p></figcaption></figure>

Here's what you can do in the report:

* Choose the assets, the geo objects, the minimum visit, and the period at the top of the report, and click **Run**.
* Read the totals for the period in the four tiles: **Total visits**, **Geo objects visited**, **Assets with visits**, and **Average duration**.
* See which assets are inside each geo object now, and where the other assets were last, in **Assets within geo objects now**.
* Find the geo objects that no asset visited in the period, in **Geo objects not visited**.
* See every visit in the **Visit log**, with its entry, exit, and duration.
* Sort the **Visit log** by any column.
* Open a visit from the log to see its track and the geo object on a map.
* Hide columns of the **Visit log** and download it as a file. See [Show and hide columns](manage-reports.md#show-and-hide-columns) and [Download a table](manage-reports.md#download-a-table).

The report opens for all assets, all geo objects, and **Yesterday**, and runs immediately.

## What counts as a visit

A visit starts when a GPS device of the asset sends the first position inside a geo object. It ends with the first position outside the geo object. Navixy uses the same reliable positions as for trips. See [How a trip is detected](trips-and-stops.md#how-a-trip-is-detected).

The rules are the same for every workspace:

* A stay must last at least 2 minutes to count as a visit. A shorter stay, such as driving through a geo object, isn't a visit.
* When the asset leaves the geo object and comes back within 2 minutes, both stays count as one visit.
* A circle or a polygon gets visits inside its area, and a position inside a hole of a polygon is outside it. A point or a line without a radius gets visits within 50 m of it. Visits from before this rule was added aren't calculated again.
* When an asset is inside 2 geo objects that overlap, the report shows a visit to each of them.
* Each GPS device of an asset records its own visits. When 2 GPS devices of one asset are in a geo object at the same time, the log shows a visit for each of them.

A visit that hasn't ended is open: the last position that Navixy has from the GPS device is inside the geo object.

## Geo objects and minimum visit

Besides the assets and the period, the report has two more buttons at the top:

* **Geo objects**: Choose **All geo objects**, or choose up to 100 geo objects one by one. To find a geo object, search by its name or ID. When you choose none, the button shows **Select geo objects**, and the report doesn't run.
* **Minimum visit duration**: Choose 2, 5, 10, 15, or 30 minutes. The report leaves out the completed visits that are shorter than this. A visit that hasn't ended always counts. The default, 2 minutes, keeps every visit.

As with the assets and the period, your choice applies when you click **Run**. **Reset** takes it back, and the page address keeps it, so a link opens the same report.

## Tiles

The tiles show the totals for the period:

| Tile | What it shows |
| --- | --- |
| **Total visits** | The number of visits, with how many are completed and how many are still inside. |
| **Geo objects visited** | How many of the chosen geo objects have at least one visit, out of all the chosen geo objects. |
| **Assets with visits** | How many of the chosen assets have at least one visit, out of all the chosen assets. |
| **Average duration** | The average duration of the completed visits. When no visit has ended, the tile says "No completed visits". |

The tiles count a visit in the period that it starts in. A visit that crosses midnight counts once, on the day that it starts. **Average duration** uses the whole duration of each completed visit, also when the visit ends after the period. It leaves out the visits that haven't ended, because their duration grows until they end.

## Assets within geo objects now

**Assets within geo objects now** shows which assets are inside each chosen geo object at the time of the latest data. The line under the heading names this time, for example "Based on the latest data, from Oct 7, 10:00 AM."

The section doesn't depend on the period. A report for last month also shows who is inside now. So the section can show a visit that the **Visit log** of the period doesn't list. Every visit that the log shows as **Inside** is also in this section.

The section has a group for each geo object with an asset inside. The group heading shows the name of the geo object and the number of assets inside. The groups with more assets come first. In a group, the asset that entered first comes first. Each row shows the asset and how long it has been inside. A row also names the GPS device when more than one GPS device of the asset is inside.

The groups are collapsed when the report opens. To expand a group, click its heading. With more than one group, **Expand all** and **Collapse all** expand or collapse every group. When you click **Run** again, the expanded groups stay expanded.

When a GPS device inside a geo object has sent no data for more than 1 hour before the latest data, its row shows how long, for example "No data for 2 h 05 min".

The last group lists the assets that aren't inside any of the chosen geo objects. Its name is **Not in any geo object**, or **Not in the selected geo objects** when you choose geo objects one by one. An asset in this group can be inside a geo object that you didn't choose. Each row shows the geo object that the asset left last and when, for example "Exited Oct 7, 9:40 AM". When the asset has no recent visit, the row shows **No recent visits**.

When the section has no asset to list, it says "No asset is in a geo object." The section scrolls when its rows don't fit. A row of this section doesn't open. To see a visit on a map, open it from the **Visit log**.

When none of the period's data is loaded yet, for example for today before the first data arrives, a notice replaces the tiles, **Geo objects not visited**, and the **Visit log**. **Assets within geo objects now** still shows under the notice.

## Geo objects not visited

**Geo objects not visited** lists the chosen geo objects that have no visit that started in the period. The count next to the heading shows how many of the chosen geo objects had no visit, for example 2/5. To show the list, click the heading.

When every chosen geo object had a visit, the section says "Every geo object was visited."

## Visit log

The **Visit log** lists every visit that overlaps the period, the latest entry first. To sort the log, click a column heading.

The log has these columns:

| Column | What it shows |
| --- | --- |
| **Asset** | The asset that made the visit. |
| **Device** | The GPS device that recorded the visit. The column appears when an asset's visits come from more than one GPS device. |
| **Geo object** | The geo object that the asset visited, by its name. |
| **Entry** | The date and time when the visit started. |
| **Exit** | The time when the visit ended, with the date when it ended on a later day. A visit that hasn't ended shows **Inside**. |
| **Duration** | How long the visit lasted. |

The log can list more visits than **Total visits** shows. The log includes a visit that started before the period, with its real entry time. An asterisk (\*) after the entry then says "This visit started before this period." The tiles don't count this visit. For a visit that hasn't ended, an asterisk after the duration says "This visit didn't end yet. Its duration is counted up to the latest data."

To hide columns of the log, click <picture><source srcset="../.gitbook/assets/icons/reports-view_column-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/reports-view_column.svg" alt="Columns" data-size="line"></picture> next to it. To download the log as a CSV file or an Excel file, click <picture><source srcset="../.gitbook/assets/icons/reports-download-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/reports-download.svg" alt="Download" data-size="line"></picture>. The file gives durations in minutes. See [Download a table](manage-reports.md#download-a-table).

Times are in your browser's time zone. See [Which time zone a report uses](how-report-data-works.md#which-time-zone-a-report-uses).

## Visit panel

Click a visit in the log to open its panel at the side of the page. The panel title has the asset and the geo object, with the GPS device under it. The panel shows the following:

* The figures: **Entry**, **Exit**, and **Duration**. **Entry** and **Exit** have the date and the time. A visit that hasn't ended shows **Inside** in place of the exit.
* **Last message**: For a visit that hasn't ended, when the GPS device sent its last position inside the geo object. When this is more than 1 hour before the latest data, the panel also shows how long the device has sent no data, for example "No data for 2 h 05 min".
* A map with the geo object and the track of the visit: the positions that the GPS device sent from the entry to the end of the visit.

<figure><img src="../.gitbook/assets/reports-visit-panel.png" alt="The panel of a visit by BG-06 Van (FMC125) to the Central depot geo object, with the GPS device under the title. The panel shows the entry and the exit on Dec 21, 2026, at 11:47 PM and 11:54 PM, and the duration, 0 h 07 min. The map shows the geo object as a shaded area and the track of the visit as a line from the letter E, at the edge of the geo object, to the letter X. A line under the map says what E and X mark."><figcaption><p>A visit panel: the figures, and the geo object and the track on the map</p></figcaption></figure>

Letters on the map mark the ends of the visit:

* **E** marks the entry, the first position inside the geo object.
* **X** marks the exit, the first position outside the geo object.
* **L** marks the last position of a visit that hasn't ended.

A line under the map says what each letter on the map marks. When the GPS device's history has no position at the time of the entry or the exit, the map has no letter for it.

The track has gaps where the GPS device sent no position for more than 5 minutes. A visit older than 3 months has no track. When the map has no track, a line under the map says why.

The map shows the geo object as it is now, also when it changed after the visit. A point or a line shows as a point or a line, without the area around it. When the geo object was deleted, or your role can't see geo objects, the map has no geo object, and a line in its place says why.

To close the panel, click the cross at its top right, or go back in your browser. The page address includes the open visit, so a link to the report opens the same panel.

## See also

* [How report data is prepared](how-report-data-works.md): Learn when new visits appear in a report and how far back they go.
* [Manage reports](manage-reports.md): Run the report and share it by its link.
* [Geo objects](../bdr/geo-objects/): Create the depots, sites, and zones that the report shows visits to.
