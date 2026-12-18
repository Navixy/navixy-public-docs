---
description: >-
  Query raw and calculated fleet data with SQL from your own tools: trips,
  stops, sensor values, geo objects, assets, and custom fields.
tags:
  - overview
  - fundamentals
  - beta
---

# Private Telematics Lakehouse

Private Telematics Lakehouse (PTL) gives technical teams direct SQL access to the telematics and business data of their workspace. It is the data part of IoT Query Premium. Reports and Dashboards in Location Intelligence show fixed views of this kind of data. PTL gives you the data itself, to query with your own tools, combine with other data, or build an application on.

## What you can do with PTL

**Query the data with your own tools.** When your company already has a data warehouse or a business intelligence (BI) tool, connect it to PTL, or connect a SQL client or your own application, and read the tables directly. BI tools, SQL clients, and your own applications read the same tables, so each of them calculates its results from the same data. See [Connection setup](connection-setup.md) and [Use third-party BI tools](third-party-bi-tools/).

**Use telematics and business data together.** For example, you can group trips by a custom field that your company keeps on each asset. The positions and sensor values of your GPS devices are in the same place as your assets, geo objects, and custom fields. One query can join them. [Data schema](data-schema/#how-tables-join) shows how the tables join.

**Start from tables that are ready for analysis.** Instead of building trips from positions yourself, start from the calculated tables. Navixy calculates tables of trips and stops, fuel use, refuels, and drains, sensor values in 5-minute periods, and the positions of devices in geo objects from the raw data, so you don't prepare these values yourself. The [report database](data-schema/transformation-layer/report.md) and the [agg database](data-schema/transformation-layer/agg.md) describe these tables.

## Who it is for

PTL is for the technical teams that use the data outside the platform's screens:

* Data engineers load the data into their data warehouses and combine it with other data, without collecting it through an API.
* Developers build applications and integrations on the tables.
* BI specialists connect the BI tools that their company already uses.
* Solution architects plan how the data fits into the company's other systems.

Analysts who write queries in a BI tool read the same tables, so the facts on this page apply to them too.

## Core concepts

* **Lakehouse:** PTL is a lakehouse in this sense: it keeps the raw data as it arrives and the tables calculated from that data, and you query both with SQL. PTL stores the data in ClickHouse, a database built for analytical queries over large tables.
* **Raw data layer:** The `core_bdr` and `telemetry` databases. They hold business data and telemetry as they arrive, and nothing in them is calculated from other rows.
* **Transformation layer:** The `report` and `agg` databases. They contain tables that Navixy calculates from the raw data: trips and stops, fuel use per day and per hour, refuels and drains, sensor values in 5-minute periods, digital inputs per minute, and the positions of devices in geo objects.

Query the transformation layer for common questions, such as how far an asset drove. Query the raw data layer when you need every data point or a value that no calculated table has. [Data schema](data-schema/) describes both layers table by table.

## Where the data comes from

PTL combines two sources:

* **Business data** comes from [Business Data Repository](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr): your workspace and its devices, assets, asset groups, geo objects, schedules, catalogs, and custom fields and their values. Navixy copies this data into PTL automatically.
* **Telemetry** comes from your GPS devices: positions, speed, ignition, sensor values, and the state of digital inputs and outputs. It arrives as the devices send it.

A query can combine both sources. For example, one query can read the trips of an asset from telemetry-based tables and the name of the asset from business data.

## Whose data you can see

PTL is private to your workspace. Each workspace of your organization has its own IoT Query Premium database and its own connection details. A query returns only the data of the workspace that the details belong to. To combine the data of several workspaces, connect to each workspace and combine the results in your own tool.

## How often the data is updated

Each kind of data is updated in its own way:

* **Business data** is copied automatically. Changes that you make in Business Data Repository are copied to PTL without any action from you. For example, a new asset or a renamed geo object appears in PTL.
* **Telemetry** is written as the GPS devices send it.
* **Transformation layer tables** are updated on a schedule: digital inputs every 5 minutes, positions in geo objects every 15 minutes, and sensor values, trips, and stops every 4 hours. Each update of sensor values, trips, and stops reads the messages that Navixy received since the previous update. A trip or a stop appears after it ends and doesn't change after that. After each update of sensor values and trips, Navixy recalculates whole days of fuel data: the days that changed, within the last 12 days.

For a query that must include the latest positions, read `telemetry`. For a query about completed trips, fuel use, sensor values per period, or time in geo objects, read the transformation layer.

## How long data is kept

Each table of the raw data and transformation layers deletes its rows after a fixed period. A query over a longer period returns only the rows that are still kept.

| Table | Rows are kept for | Counted from |
| --- | --- | --- |
| `telemetry.records` | 14 days | `received_time`, when Navixy received the message |
| `agg.sensor_readings_5m` | 3 months | `bucket_time`, the start of the 5-minute period |
| `agg.digital_io_5m` | 3 months | `bucket_time`, the start of the minute |
| `agg.device_geofence_status_hist` | 1 month | `inserted_at`, when Navixy added the row |
| `report.trips_stops` | 6 months | `start_time`, when the trip or stop started |
| `report.fuel_daily` | 24 months | `date`, the UTC day |
| `report.fuel_hourly` | 24 months | `date`, the UTC day of the hour |
| `report.fuel_events` | 24 months | `date`, the UTC day in which the event ended |

`core_bdr` has no time limit. Each copy replaces it with the current business data of your workspace.

For a period longer than 14 days, read the transformation layer instead of `telemetry`. To keep data longer than these periods, copy it to your own storage.

## Where to start

You need IoT Query Premium for your workspace and its connection details: [Getting started](../getting-started.md) explains how to get them. Then start with [Connection setup](connection-setup.md). It gives you the connection details and a first query. Then read [Data schema](data-schema/) and [Use third-party BI tools](third-party-bi-tools/), in that order.

## Section contents

* [Connection setup](connection-setup.md): Find your connection details and run a first query.
* [Data schema](data-schema/): Learn which tables each layer contains and how they join.
* [Use third-party BI tools](third-party-bi-tools/): Choose a BI tool and connect it to PTL.
