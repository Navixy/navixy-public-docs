---
description: >-
  The report database of IoT Query Premium: the trips and stops of your assets,
  their fuel use, refuels, and drains, how Navixy calculates them, and the
  columns of each table.
tags:
  - reference
  - beta
---

# report database

The `report` database has the trips and stops of your assets and their fuel data, which Navixy calculates from telemetry and business data. It belongs to the [transformation layer](./), together with the [agg database](agg.md). This page describes how Navixy calculates trips, stops, and fuel data, and lists the columns of each table. It ends with example queries. It is for developers and analysts who build reports and dashboards on trips and fuel.

## Trips and stops

`report.trips_stops` has one row for each trip and one row for each stop of an asset. `kind` has the value `trip` or `stop`.

### How trips and stops are detected

Navixy reads the positions of a device in time order and splits them into moving and standing periods:

* A position counts as moving when the speed is more than 3 km/h. `detection_method` is `speed` for a trip and empty for a stop.
* A standing period of at least 5 minutes is a stop. A shorter standing period stays part of the trip and counts as its parked time.
* A gap of more than 15 minutes between two positions ends the current trip or stop.
* A trip shorter than 100 m isn't recorded as a trip.

Trip counts in IoT Query Premium can differ slightly from [Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports) in Location Intelligence for the same asset.

If the device sends an odometer, the distance of a trip is the difference between the odometer values at the start and at the end of the trip. Otherwise, it is the sum of the straight-line distances between consecutive positions.

Navixy calculates trips and stops every 4 hours, from the positions that Navixy received since the previous run. A trip or a stop is added to `report.trips_stops` after it ends: when the next trip or stop has started, or 24 hours after it started. A row doesn't change after it is added, so a trip in progress isn't in the table. The `id` of a row is calculated from the asset, `kind`, and the start time, so you can store it in your own systems.

`report.trips_stops` doesn't need `FINAL`: Navixy adds each trip or stop once.

`report.trips_stops` keeps each row for 6 months, counted from `start_time`, and then deletes it.

### Columns of report.trips_stops

| Column | Type | What it contains |
| --- | --- | --- |
| `workspace_id` | `String` | The workspace of the asset |
| `asset_id` | `String` | The asset |
| `device_id` | `String` | The GPS device that the positions come from |
| `kind` | `String` | `trip` or `stop` |
| `id` | `String` | The ID of the trip or stop |
| `detection_method` | `String` | `speed` for a trip, empty for a stop |
| `date` | `Date` | The UTC date of `start_time` |
| `start_time`, `end_time` | `DateTime64(3, 'UTC')` | When the trip or stop started and ended |
| `duration_s` | `UInt32` | The duration, in seconds |
| `moving_s`, `parked_s` | `Nullable(UInt32)` | For a trip, the seconds spent moving and the seconds spent standing for less than 5 minutes |
| `distance_m` | `Nullable(UInt32)` | The distance of a trip, in meters |
| `avg_speed_kmh`, `max_speed_kmh` | `Nullable(Float32)` | The average and the highest speed of a trip, in km/h |
| `start_lat`, `start_lon` | `Nullable(Float64)` | Where a trip started |
| `end_lat`, `end_lon` | `Nullable(Float64)` | Where a trip ended |
| `latitude`, `longitude` | `Nullable(Float64)` | Where a stop took place |
| `points_count` | `Nullable(UInt32)` | The number of positions that the row was calculated from |
| `inserted_at` | `DateTime64(3, 'UTC')` | When Navixy added the row |
| `org_id` | `String` | Contains an empty string |
| `asset_group_id`, `driver_id`, `shift_id`, `schedule_id`, `start_geozone_id`, `end_geozone_id`, `geozone_id`, `prev_id`, `next_id`, `stop_after_s` | `Nullable` | These columns contain `NULL` |

`workspace_id`, `asset_id`, and `device_id` store the `UUID` IDs of `core_bdr` as text. To join them, convert them with `toUUID`, as shown in [Data schema](../#how-tables-join). All time columns are in UTC.

## Fuel

Use the fuel tables to find out which assets used the most fuel, how much of it while idling, and when an asset was refueled or drained. Three tables have the fuel data of your assets:

| Table | One row is |
| --- | --- |
| `report.fuel_daily` | The fuel figures of one asset for one UTC day |
| `report.fuel_hourly` | The fuel figures of one asset for one UTC hour |
| `report.fuel_events` | A refuel, a drain, or an anomaly of the fuel level of one asset |

Not every asset has fuel data: it depends on the fuel signals that its GPS devices send. Start with the query [Which assets have fuel data](#which-assets-have-fuel-data).

### Read only the current rows

Navixy recalculates the fuel data of recent days several times a day, as [When fuel data is updated](#when-fuel-data-is-updated) explains. Each recalculation adds new rows with a new `computed_at` and keeps the earlier rows. So a plain `SELECT` can return several rows for the same asset and day, or for the same asset and hour. Read only the current rows:

* **`report.fuel_daily`:** the row with the latest `computed_at` for each `asset_id` and `date`. Sort by `computed_at` in descending order and keep the first row with `LIMIT 1 BY asset_id, date`.
* **`report.fuel_hourly`:** the same, with `LIMIT 1 BY asset_id, hour`.
* **`report.fuel_events`:** only the rows whose `asset_id`, `date`, and `computed_at` match the current row of `report.fuel_daily`. Join the current rows of `report.fuel_daily`, as [Refuels and drains of the last 7 days](#refuels-and-drains-of-the-last-7-days) shows. Don't take the latest `computed_at` of `report.fuel_events` itself. A recalculation that finds no refuel, drain, or anomaly adds no row to `report.fuel_events`, so its latest rows can be outdated.

`FINAL` doesn't remove the earlier rows of `report.fuel_events`, so use the methods above for all three tables.

When an asset no longer has fuel data for a day, a recalculation adds a row with `NULL` figures for it. That way, the earlier figures of the asset aren't read as current.

The views `report.fuel_daily_all`, `report.fuel_hourly_all`, and `report.fuel_events_all` return the same rows as the tables.

### How fuel data is calculated

Navixy calculates the fuel data of an asset from the sensor values in `agg.sensor_readings_5m` and the trips in `report.trips_stops`. Navixy uses the fuel level and the fuel used:

* **Fuel level.** A fuel level sensor reports liters or percent. Navixy converts percent to liters when it has the tank capacity of the asset. When an asset has several tanks with a sensor in liters, Navixy adds up their levels. `level_source` says which kind of level the row uses.
* **Fuel used.** Navixy takes it from the first signal that the asset has, in this order: the total fuel used from the CAN bus, the current fuel rate, and the fall of the fuel level. `consumed_source` says which signal the row uses.

Refuels, drains, and anomalies come from the fuel level:

* A refuel is a rise of the level by at least 10 liters while the asset stands, with at least 10 liters within 30 minutes.
* A drain is a fall of the level by at least 15 liters while the asset stands with the engine off, with at least 15 liters within 15 minutes. A drain means that the level fell more than fuel use explains. It isn't proof of theft.
* An anomaly is a period when the level can't be trusted, such as a short spike or a sensor that doesn't change while the engine runs. `reason` in `report.fuel_events` names the kind of anomaly.

Refuels and drains need the level in liters. With `level_source` `percent_only` or `none`, `refilled_l` and `drain_l` are `NULL`. When the fuel used comes from the fuel level, it doesn't include drains or the periods of anomalies.

The distance comes from the odometer of the device when the odometer rises at a possible speed and gives at least 80% of the trip distance. Otherwise, it is the distance of the trips. The engine hours come from the engine hours counter when its values agree with the time that the engine ran. Otherwise, they are the time that the engine ran, which Navixy reads from the engine speed, the engine-running signal, or the ignition.

A value that Navixy can't calculate is `NULL`, not `0`. For example, an asset without a fuel level sensor has `NULL` in `refilled_l` and `drain_l`, because its refuels and drains are unknown rather than zero.

Days and hours are in UTC. A refuel, a drain, or an anomaly belongs to the day and the hour in which it ends. To add up the figures by local days, use `report.fuel_hourly`, as [Fuel used per local day](#fuel-used-per-local-day) shows.

### When fuel data is updated

Navixy recalculates the fuel data about every 4 hours, after it updates the sensor values and the trips. Each time, it calculates whole UTC days again: the days with new data, and the day before and the day after each. So the figures of today and yesterday can change during the day. Only the last 12 days, today included, are recalculated. Data that arrives later for an older day doesn't change its figures.

A recalculation is split into runs, 15 minutes apart, and the rows of each run get their own `computed_at`. So the current rows of different assets can have different `computed_at`.

Each fuel table keeps a row for 24 months, counted from `date`, and then deletes it.

### Columns of report.fuel_daily

| Column | Type | What it contains |
| --- | --- | --- |
| `workspace_id` | `String` | The workspace of the asset |
| `asset_id` | `String` | The asset |
| `date` | `Date` | The UTC day |
| `level_source` | `String` | Where the fuel level comes from: `volume` (a sensor in liters), `percent_capacity` (a sensor in percent, converted with the tank capacity), `percent_only` (a sensor in percent that Navixy can't convert to liters), or `none` |
| `consumed_source` | `String` | Where the fuel used comes from: `can_counter` (the total fuel used from the CAN bus), `fuel_rate` (the current fuel rate), `level` (the fall of the fuel level), or `none` |
| `start_level_l`, `end_level_l` | `Nullable(Float64)` | The fuel level at the start and at the end of the day, in liters |
| `end_level_pct` | `Nullable(Float64)` | The fuel level at the end of the day, in percent. For `percent_only`, Navixy reads it from the sensor. Otherwise, it calculates it from `end_level_l` and the tank capacity. `NULL` when neither is possible |
| `consumed_l` | `Nullable(Float64)` | The fuel used, in liters |
| `idle_fuel_l` | `Nullable(Float64)` | The fuel used while the engine ran and the asset didn't move, in liters |
| `refilled_l` | `Nullable(Float64)` | The volume of all refuels, in liters |
| `refuel_count` | `Nullable(UInt32)` | The number of refuels |
| `drain_l` | `Nullable(Float64)` | The volume of all drains, in liters |
| `drain_count` | `Nullable(UInt32)` | The number of drains |
| `anomaly_count` | `Nullable(UInt32)` | The number of anomalies |
| `engine_on_s` | `Nullable(UInt32)` | The time that the engine ran, in seconds |
| `engine_h` | `Nullable(Float64)` | The engine hours of the day |
| `engine_hours_source` | `String` | Where the engine hours come from: `counter` (the engine hours counter), `engine_on` (the time that the engine ran), or `none` |
| `idle_h` | `Nullable(Float64)` | The hours that the engine ran while the asset didn't move |
| `distance_km` | `Nullable(Float64)` | The distance, in kilometers |
| `distance_source` | `String` | Where the distance comes from: `odometer`, `trips`, or `none` |
| `tank_capacity_l` | `Nullable(Float64)` | The tank capacity of the asset, in liters. Navixy uses it to convert percent to liters and to check the level values. `NULL` when Navixy has no tank capacity for the asset |
| `norm_l_100km` | `Nullable(Float64)` | The expected fuel use of the asset, in liters per 100 km. `NULL` when Navixy has no expected fuel use for the asset |
| `rule_version` | `String` | The version of the calculation rules, for example `2026-11-26.1` |
| `computed_at` | `DateTime64(3, 'UTC')` | When Navixy calculated the row |
| `org_id` | `String` | Contains an empty string |

### Columns of report.fuel_hourly

`report.fuel_hourly` has the columns of `report.fuel_daily`, with one more column, `hour`:

| Column | Type | What it contains |
| --- | --- | --- |
| `hour` | `DateTime('UTC')` | The start of the UTC hour |
| `date` | `Date` | The UTC day of `hour` |
| `start_level_l`, `end_level_l` | `Nullable(Float64)` | The fuel level at the start and at the end of the hour, in liters |

Each run writes all 24 hours of a day, with the same `computed_at` as the row of the day in `report.fuel_daily`. For each column that counts an amount, such as `consumed_l`, `refuel_count`, or `distance_km`, the 24 hours add up to the value of the day. A column that is `NULL` for the day is `NULL` in every hour.

### Columns of report.fuel_events

| Column | Type | What it contains |
| --- | --- | --- |
| `workspace_id` | `String` | The workspace of the asset |
| `asset_id` | `String` | The asset |
| `device_id` | `UUID` | The GPS device of the fuel level sensor |
| `date` | `Date` | The UTC day in which the event ended |
| `raw_key` | `String` | The name of the fuel level signal as the device sends it, for example `lls_level_0` |
| `kind` | `String` | `refuel`, `drain`, or `anomaly` |
| `reason` | `String` | Empty for a refuel or a drain. For an anomaly, the kind of anomaly. See the table below |
| `start_time`, `end_time` | `DateTime64(3, 'UTC')` | When the event started and ended |
| `level_before_l`, `level_after_l` | `Nullable(Float64)` | The fuel level before and after the event, in liters |
| `volume_l` | `Nullable(Float64)` | The volume of a refuel or a drain, in liters |
| `rule_version` | `String` | The version of the calculation rules |
| `computed_at` | `DateTime64(3, 'UTC')` | When Navixy calculated the row. It matches `computed_at` of the current row of the day in `report.fuel_daily` |
| `org_id` | `String` | Contains an empty string |

`reason` has one of these values for an anomaly:

| Value | What happened |
| --- | --- |
| `jump` | The level changed suddenly in a way that isn't a refuel or a drain, for example a short spike |
| `out_of_range` | The sensor sent values outside the range that the sensor or the tank allows, or a code that means that the sensor has no value |
| `stuck` | The level didn't change for at least 2 hours while the engine ran |
| `counter_mismatch` | The total fuel used from the CAN bus and the fall of the fuel level differ by more than 10 liters, or by more than 8% of the tank capacity when that is more |
| `floor_unresolved` | The sensor showed zero, and the period at zero started or ended outside the data that Navixy read. The fuel level, refuels, and drains of the whole day are `NULL` |

`asset_id` and `workspace_id` store the `UUID` IDs of `core_bdr` as text, and `device_id` is a `UUID`. All time columns are in UTC.

## Example queries

### Distance and driving time per asset and day

The following query sums the trips of each asset for each of the last 7 days:

```sql
SELECT
    asset_id,
    date,
    count() AS trips,
    round(sum(distance_m) / 1000, 1) AS distance_km,
    round(sum(moving_s) / 3600, 1) AS moving_hours
FROM report.trips_stops
WHERE kind = 'trip'
  AND date > today() - 7
GROUP BY asset_id, date
ORDER BY asset_id, date
```

The result has one row per asset and day:

| asset_id | date | trips | distance_km | moving_hours |
| --- | --- | --- | --- | --- |
| 1c7a0e52-3b9d-4f18-a6e2-7d40c95b1f83 | 2026-09-26 | 6 | 212.4 | 4.1 |
| 1c7a0e52-3b9d-4f18-a6e2-7d40c95b1f83 | 2026-09-27 | 4 | 158.9 | 3.2 |

`date` is a UTC date. For local days, group by `toDate(toTimeZone(start_time, 'Europe/Madrid'))` instead.

### Which assets have fuel data

The following query shows how many assets have each kind of fuel data in the last 7 days. It reads the current row of each asset and day:

```sql
SELECT
    level_source,
    consumed_source,
    uniq(asset_id) AS assets,
    count() AS asset_days
FROM
(
    SELECT asset_id, date, level_source, consumed_source
    FROM report.fuel_daily
    WHERE date > today() - 7
    ORDER BY computed_at DESC
    LIMIT 1 BY asset_id, date
)
GROUP BY level_source, consumed_source
ORDER BY assets DESC
```

The result has one row per combination of sources:

| level_source | consumed_source | assets | asset_days |
| --- | --- | --- | --- |
| none | none | 24 | 143 |
| volume | level | 1 | 6 |
| percent_only | none | 1 | 6 |

Read the result this way:

* **`none` and `none`:** the GPS devices of these assets send no fuel signal that Navixy uses. Their distance and engine hours are still calculated.
* **`percent_only`:** the asset has a fuel level sensor in percent, and Navixy has no tank capacity for it. The level is in `end_level_pct` only, and fuel used, refuels, and drains are `NULL`.
* **`volume` or `percent_capacity`:** the fuel level is in liters, so refuels and drains are calculated.
* **`can_counter` or `fuel_rate` in `consumed_source`:** fuel used comes from the CAN bus or from the fuel rate, even when the asset has no fuel level sensor.

### Fuel used per asset over a period

The following query ranks the assets by the fuel that they used in the last 30 days, with the names of the assets from `core_bdr`:

```sql
SELECT
    a.title AS asset,
    countIf(f.consumed_l IS NOT NULL) AS days_with_data,
    round(sum(f.consumed_l), 1) AS used_l,
    round(sum(f.idle_fuel_l), 1) AS idle_l,
    round(sum(f.refilled_l), 1) AS refueled_l,
    sum(f.drain_count) AS drains,
    round(sumIf(f.distance_km, f.consumed_l IS NOT NULL), 1) AS km,
    round(100 * sum(f.consumed_l) / nullIf(sumIf(f.distance_km, f.consumed_l IS NOT NULL), 0), 1) AS l_per_100km
FROM
(
    SELECT *
    FROM report.fuel_daily
    WHERE date > today() - 30
    ORDER BY computed_at DESC
    LIMIT 1 BY asset_id, date
) AS f
LEFT JOIN
(
    SELECT id, title
    FROM core_bdr.asset FINAL
) AS a ON a.id = toUUID(f.asset_id)
GROUP BY f.asset_id, a.title
HAVING days_with_data > 0
ORDER BY used_l DESC
```

The result has one row per asset with fuel data:

| asset | days_with_data | used_l | idle_l | refueled_l | drains | km | l_per_100km |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Truck 12 | 30 | 2914.6 | 312.4 | 2850 | 0 | 9105.3 | 32 |
| Van 7 | 28 | 896.2 | 154.8 | 820.5 | 1 | 7468.1 | 12 |

`days_with_data` counts only the days that have a value: a day with `NULL` is a day without a fuel signal, not a day without fuel use. `km` and `l_per_100km` use only the same days, so the ratio doesn't mix days with fuel data and days without. To calculate the fuel cost, multiply `used_l` by your price per liter.

### Fuel used per local day

`report.fuel_daily` adds up UTC days. To add up the days of your time zone, add up the hours of `report.fuel_hourly` instead. The hourly table also answers questions about the time of day, such as how much fuel an asset used at night. The following query adds up the fuel used per day in the `America/Chicago` time zone, for the last 7 local days:

```sql
SELECT
    asset_id,
    toDate(toTimeZone(hour, 'America/Chicago')) AS local_date,
    round(sum(consumed_l), 1) AS used_l,
    round(sum(idle_fuel_l), 1) AS idle_l,
    sum(refuel_count) AS refuels
FROM
(
    SELECT *
    FROM report.fuel_hourly
    WHERE date > today() - 9
    ORDER BY computed_at DESC
    LIMIT 1 BY asset_id, hour
)
GROUP BY asset_id, local_date
HAVING countIf(consumed_l IS NOT NULL) > 0
   AND local_date > toDate(now(), 'America/Chicago') - 7
ORDER BY asset_id, local_date
```

The result has one row per asset and local day:

| asset_id | local_date | used_l | idle_l | refuels |
| --- | --- | --- | --- | --- |
| 1c7a0e52-3b9d-4f18-a6e2-7d40c95b1f83 | 2026-12-15 | 98.4 | 11.2 | 1 |
| 1c7a0e52-3b9d-4f18-a6e2-7d40c95b1f83 | 2026-12-16 | 104.7 | 9.8 | 0 |

The subquery reads two more UTC days than the result shows, so that the first local day is complete. Add up only the columns that count an amount, such as `consumed_l` or `refuel_count`. The fuel level columns don't add up: for the level at the end of a local day, take `end_level_l` of its last hour.

### Refuels and drains of the last 7 days

The following query lists the refuels and drains of the last 7 days. The `current` subquery finds the current row of each asset and day in `report.fuel_daily`, and the join keeps only the events of that row:

```sql
WITH current AS
(
    SELECT asset_id, date, computed_at
    FROM report.fuel_daily
    WHERE date > today() - 7
    ORDER BY computed_at DESC
    LIMIT 1 BY asset_id, date
)
SELECT
    e.asset_id,
    e.kind,
    e.start_time,
    e.end_time,
    round(e.level_before_l, 1) AS level_before_l,
    round(e.level_after_l, 1) AS level_after_l,
    round(e.volume_l, 1) AS volume_l
FROM report.fuel_events AS e
INNER JOIN current AS c
    ON c.asset_id = e.asset_id AND c.date = e.date AND c.computed_at = e.computed_at
WHERE e.date > today() - 7
  AND e.kind IN ('refuel', 'drain')
ORDER BY e.asset_id, e.start_time
```

The result has one row per refuel or drain:

| asset_id | kind | start_time | end_time | level_before_l | level_after_l | volume_l |
| --- | --- | --- | --- | --- | --- | --- |
| 1c7a0e52-3b9d-4f18-a6e2-7d40c95b1f83 | refuel | 2026-12-16 06:40:00.000 | 2026-12-16 06:55:00.000 | 112.4 | 378.9 | 266.5 |
| 1c7a0e52-3b9d-4f18-a6e2-7d40c95b1f83 | drain | 2026-12-17 01:10:00.000 | 2026-12-17 01:20:00.000 | 351 | 289.5 | 61.5 |

To list the anomalies too, remove the condition on `kind` and add `e.reason` to the selected columns.

To check a drain, find the stop of the asset that includes its `start_time` in `report.trips_stops`. The stop has the place in `latitude` and `longitude`, so you can see whether the drain happened at your depot or somewhere else.

## See also

* [agg database](agg.md): Find the sensor values, the digital inputs and outputs, and the positions in geo objects.
* [core_bdr database](../raw-data-layer/core-bdr.md): Find the names of the assets and devices that `report` rows refer to.
* [telemetry database](../raw-data-layer/telemetry.md): Find the messages that trips, stops, and fuel data are calculated from.
