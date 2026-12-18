---
description: >-
  The transformation layer of IoT Query Premium: tables that Navixy calculates
  from raw data, such as trips, fuel use, and sensor values in 5-minute periods,
  and when to query them.
tags:
  - fundamentals
  - beta
---

# Transformation layer

Navixy calculates the tables of the transformation layer for you from the [raw data layer](../raw-data-layer/). The tables cover trips and stops, fuel use, refuels, and drains, sensor values in 5-minute periods, digital inputs per minute, and the positions of devices in geo objects. This page lists the tables and explains when to query them instead of the raw data. It is for developers and analysts who choose which tables to query.

## Common transformations

Navixy calculates a set of tables for every workspace, in the `report` and `agg` databases. You don't configure them: they are ready as soon as your GPS devices send data.

| Table | One row is | Calculated from | Updated |
| --- | --- | --- | --- |
| `report.trips_stops` | A trip or a stop of an asset | Positions and speed in `telemetry` | Every 4 hours |
| `report.fuel_daily` | The fuel figures of an asset for one UTC day | Fuel, engine, and odometer values in `agg.sensor_readings_5m`, and trips in `report.trips_stops` | Every 4 hours, after the sensor values and the trips |
| `report.fuel_hourly` | The fuel figures of an asset for one UTC hour | The same as `report.fuel_daily` | Every 4 hours, after the sensor values and the trips |
| `report.fuel_events` | A refuel, a drain, or an anomaly of the fuel level | The same as `report.fuel_daily` | Every 4 hours, after the sensor values and the trips |
| `agg.sensor_readings_5m` | The values of one signal over 5 minutes | Sensor values in `telemetry` | Every 4 hours |
| `agg.digital_io_5m` | The state of one digital input or output over 1 minute | Digital inputs and outputs in `telemetry` | Every 5 minutes |
| `agg.device_geofence_status_hist` | A position of a device and a geo object that it is inside | Positions and the shapes of geo objects | Every 15 minutes |

Each run of the sensor table and of `report.trips_stops` reads the messages that Navixy received since the previous run. A trip or a stop is added after it ends and doesn't change after that, so its `id` is stable and you can store it in your own systems.

The fuel tables work differently. Each recalculation calculates whole days again and adds new rows, and the earlier rows stay. Read only the rows of the latest calculation, as [Read only the current rows](report.md#read-only-the-current-rows) shows.

Each table deletes its rows after a fixed period: the fuel tables after 24 months, `report.trips_stops` after 6 months, `agg.sensor_readings_5m` and `agg.digital_io_5m` after 3 months, and `agg.device_geofence_status_hist` after 1 month. [How long data is kept](../../#how-long-data-is-kept) explains when each period starts.

Each row already has `workspace_id` and `asset_id`, so you can filter and group by asset without a join. Join `core_bdr` only when you need names. See [report database](report.md) and [agg database](agg.md) to learn how Navixy calculates each table and which columns it has.

## When to use the transformation layer

Start from the common transformations and query the raw data only when they don't fit:

* **A common transformation answers the question.** Query `report` or `agg` directly. The tables are already calculated, so a query over months of data reads far fewer rows than the same query over `telemetry`.
* **A common transformation is close, but not exact.** Filter or group a `report` or `agg` table in your query. For example, count only the stops longer than one hour.
* **You need a different calculation rule.** Query `telemetry` and `core_bdr` in the [raw data layer](../raw-data-layer/) with your own rule. For example, filtering `report.trips_stops` can't produce trips that follow a different trip rule.

## Tables of the transformation layer

* [report database](report.md): Find the columns of trips, stops, and fuel data, and learn how Navixy calculates them.
* [agg database](agg.md): Find the columns of sensor values, digital inputs and outputs, and positions in geo objects.
