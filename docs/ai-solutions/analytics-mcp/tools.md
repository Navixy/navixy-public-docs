---
description: >-
  Look up the parameters, limits, and errors of the Analytics MCP tools, to
  find out why a tool call failed or to build your own AI agent.
tags:
  - reference
  - beta
---

# Analytics MCP tools

Analytics MCP gives your AI client tools: operations that read data from Reports and Dashboards. The client chooses the tools itself, so you don't need this page to ask questions. The page is for developers who build an AI agent that uses Analytics MCP. It's also for anyone who wants to know why a tool call failed.

This page describes the `context` tool, the Reports tools, and the Dashboards tool `read_dashboard`. It also describes the rules that apply to every tool: the parameters, the limits, and the errors. To connect your AI client, see [Connect Analytics MCP](connect-analytics-mcp.md).

## Parameters that every tool has

Every Analytics MCP tool has these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | Yes, except in `context` | The ID of the workspace to read, as `context` lists it. The key's role must cover the workspace. |
| `timeZone` | Yes | The user's time zone in the IANA format, such as `Europe/Madrid`. Reports counts days and periods in this time zone, and Dashboards writes times in it. |

No AI client sends the user's time zone on its own. When the client doesn't know your time zone, the client asks you for it. Reports counts a week from Monday.

## The context tool

The AI client calls `context` first. The tool returns the workspaces that the key can read and what each product offers in one of them.

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | No | The workspace to describe. Without it, the tool lists the workspaces. |
| `timeZone` | Yes | The user's time zone in the IANA format. |

### Call without a workspace ID

The tool returns the organization ID and up to 50 workspaces that the key's role covers:

* When the role covers several workspaces, each workspace has its ID and name. The AI client asks you which workspace to read.
* When the role covers one workspace, the tool returns only its ID. The client works in that workspace and tells you so.

### Call with a workspace ID

The tool returns the organization ID, the workspace ID, and a part for each product:

* `reports`: Today's date and the preset periods, such as yesterday and last week, in your time zone. The part also lists the report types and the data topics that the key can use, and the number of assets that the client can read. When the workspace has at most 200 assets, it lists their names too.
* `dashboards`: The current time in your time zone, and the dashboards that the client can read, with each dashboard's periods. A dashboard period counts back from the current time, such as the last 7 days. A report period is a set of calendar days, so "last week" in Reports is Monday to Sunday.

The tool requests data from both products at once. When one product returns an error, its part contains the error, and the other product's part still contains the data. For example, a role without Dashboards gets the Reports part and an error in the Dashboards part. See [Errors](#errors).

## Product tools

The other tools read one product's data. Each tool calls the product with the key's role, and the product decides what the client can read. The AI client gets the list of tools and their parameters from the server when it connects. The sections that follow describe the tools of each product and its part of the `context` response.

## Reports tools

Reports has 14 tools and its part of the `context` response. 11 tools read data by topic. The tools call a topic a domain: `fuel`, `places`, `driver`, `trips`, and `sensors`. `situation_list` and `situation_get` read what the rules of the workspace detected: see [The situation tools](#the-situation-tools). `propose_report` returns a link to a report. To learn which questions the tools answer, see [Reports in Analytics MCP](reports.md).

| Domain | Tools | Report template that the role needs |
| ------ | ----- | ----------------------------------- |
| `fuel` | `get_fuel_metrics`, `list_fuel_events` | Fuel |
| `places` | `get_place_metrics`, `list_place_visits` | Locations and visits |
| `driver` | `get_driver_metrics`, `list_driving_events` | Driver behavior |
| `trips` | `get_trip_metrics`, `list_trips`, `get_trip_track` | Trips and stops |
| `sensors` | `get_sensor_metrics`, `get_sensor_series` | Sensor readings |

Each domain needs its **Report template** with **View** and **execute** in the key's role. The role also needs the **View** action in Business Data Repository for the assets and devices, and for geo objects in these cases:

* The `places` tools read only the geo objects that the role allows. Without geo objects, they return no visits.
* The `driver` tools read a violation that names a geo object, such as a zone exit, only when the role allows that geo object. A zone exit that names no geo object needs the **View** action for all geo objects.

The `fuel` metrics need the **View** action for all devices. When the role allows only some devices, every fuel metric and `dataFrom` are `null`, and the response has a `note` that says why. Otherwise, in `fuel`, `dataFrom` is the first day with fuel data, as its midnight in UTC.

The AI client starts with a domain's metrics, the `get_..._metrics` tool. It calls the list, track, and series tools, which return single items, only when a question needs them, because each call counts toward the [limit of calls that read data](#limits).

### What context returns for Reports

With a workspace ID, the `reports` part of the `context` response has these fields:

| Field | Description |
| ----- | ----------- |
| `today` | Today's date in the time zone of the call, such as `2026-12-07`. A period can't end after it. |
| `timeZone` | The time zone of the call. |
| `periods` | The preset periods of the report page: `today`, `yesterday`, `this_week`, `last_week`, `this_month`, and `last_month`. Each has `from` and `to`, its first and last day. A week starts on Monday. This week and this month end today. |
| `templates` | The report types that the key's role lets the client run. Each has its `code`, its `name`, and a `description`. The description says what the report page shows, which tools read the same data, and the report's view options in `propose_report`. |
| `domains` | The domains that the key's role lets the client read. Each has its `code`, such as `fuel`, and a `description` of its tools, metrics, and limits. The description also names the metrics that are always `null`, and why. |
| `assets` | The assets that the client can read, each with its `id` and `title`. It's in the response only when there are at most 200 assets. |
| `assetCount` | The number of assets that the client can read. It's 0 when the role allows no report template. |

The report types in `templates`:

| Code | Name | Domain | View options in propose\_report |
| ---- | ---- | ------ | -------------------------------- |
| `trips_and_stops` | Trips and stops | `trips` | `tab`, `kind` |
| `sensor_readings` | Sensor readings | `sensors` | `step` |
| `driver_performance` | Driver behavior | `driver` | None |
| `locations_and_visits` | Locations and visits | `places` | None |

The **Fuel** report template is never in `templates`: it has no report page. It only gives access to the `fuel` domain.

When the role includes the **Standard reporting** feature but no report template, `templates` and `domains` are empty lists. The `context` call reads no data, so it doesn't count toward the limit of calls that read data.

### Parameters of the domain tools

Every domain tool except `get_trip_track` has these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | Yes | The workspace, as `context` lists it. |
| `timeZone` | Yes | The user's time zone in the IANA format, such as `Europe/Madrid`. Reports starts each day of the period at midnight in this time zone. Reports refuses a fixed offset, such as `+01:00`, except UTC. |
| `from` | Yes | The period's first day, such as `2026-11-30`. |
| `to` | Yes | The period's last day, included. It's today at the latest. The period has at most 92 days in a metrics tool and at most 31 days in the other tools. |
| `asset_ids` | No | Up to 500 asset IDs, as `context` lists them: UUIDs in lowercase. By default, the tool reads every asset that the role allows. Reports refuses an empty list and an asset that the role doesn't allow. |

The metrics tools, `get_fuel_metrics`, `get_place_metrics`, `get_driver_metrics`, `get_trip_metrics`, and `get_sensor_metrics`, also have these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `group_by` | No | A list of the groups that the rows are split by: `asset`, `day`, and in some tools `place` or `code`. For example, `["asset", "day"]` returns a row for each asset on each day. By default, the tool returns one row for all the assets over the whole period. |
| `metrics` | No | A list of the metric codes that each row has. By default, a row has every metric of the domain. Reports refuses an empty list. |
| `sort` | No | The code of a metric to sort the rows by. It must be one of the metrics of the call. A `null` value comes last. |
| `order` | No | `"desc"`, the default, or `"asc"`. |
| `limit` | No | The number of rows to return, from 1 to 50. The default is 50. |

A day starts at midnight in the call's time zone.

The list tools, `list_fuel_events`, `list_place_visits`, `list_driving_events`, and `list_trips`, return 50 items at a time. When more items follow, the response has `next`. To read the next 50, the client calls the tool again with the same parameters and `after` set to the value of `next`.

Analytics MCP returns an error for a parameter that a domain tool doesn't have, before the call reaches Reports.

### What a domain response has

A metrics response has these fields:

* `rows`: Up to 50 rows. Each row has the fields of its groups, such as `asset_id`, `asset_title`, and `day`, and the metrics of the call. Each tool's section says which rows it returns when there's no data.
* `rowsOmitted`: The number of rows that the response doesn't have. When it isn't 0, the response doesn't have all the rows. A `group_by` with fewer groups, such as `["asset"]` instead of `["asset", "day"]`, returns fewer rows.
* `dataFrom`: The time when the data of the assets starts.
* `dataUntil`: The time up to which the data is loaded. It's `null` in the `fuel` and `driver` domains, and when Reports can't read it.

`dataFrom`, `dataUntil`, and every other time in a response are in the call's time zone, with the offset. When the whole period is outside the loaded data, before `dataFrom` or from `dataUntil` on, the response has only `dataFrom` and `dataUntil`, with no `rows`, `events`, `visits`, `lines`, or `series`. Inside the loaded data, a period with nothing in it still returns rows, with 0 or `null`.

A metric is a number, or an object for a ratio, such as liters per 100 km. The object has `value` and the 2 sums that the value is calculated from, `numerator` and `denominator`. To add up several rows, add up their numerators, add up their denominators, and divide. For a metric in percent or per 100 km, whose code ends in `_pct` or `_per_100km`, multiply the result by 100. A ratio's `value` is `null` when its denominator is 0.

A `null` metric means no data, never 0. Don't add up a metric such as the last fuel level across rows: it's correct only for the row as returned. To get it for a longer period or more assets, call the tool again with fewer groups in `group_by`.

### The fuel tools

`get_fuel_metrics` returns fuel figures. `group_by` accepts `asset` and `day`. A day has the hours that start on that date in the call's time zone. In a time zone with an offset of a half or a quarter hour, such as `Asia/Kolkata`, a day starts and ends up to 45 minutes after midnight. A row of an asset has `asset_id` and `title`. Every asset of the call and every day of the period has a row, also with no data. The metrics:

| Metric | Description |
| ------ | ----------- |
| `fuel_consumed_l` | Fuel used, in liters, without drains and anomalies |
| `fuel_refilled_l` | Fuel refueled, in liters |
| `refuel_count` | The number of refuels |
| `fuel_drain_l` | Fuel drained, in liters. A drain is a drop of the fuel level that isn't consumption. It doesn't prove theft. |
| `fuel_drain_count` | The number of drains |
| `fuel_anomaly_count` | The number of fuel level anomalies |
| `idle_fuel_l` | Fuel used while idling, in liters |
| `fuel_end_level_l` | The last fuel level of the period, in liters. You can add it up across assets, but not across days. |
| `fuel_end_level_pct` | Ratio: the last fuel level as a percentage of the tank capacity. A tank with an unknown capacity isn't included. Don't add it up across days, not even through its numerator and denominator: it depends on the last fuel level. |
| `fuel_per_100km` | Ratio: liters per 100 km |
| `fuel_per_engine_hour` | Ratio: liters per engine hour |
| `idle_fuel_share_pct` | Ratio: the share of the fuel used while idling, in percent |
| `fuel_days_cover` | Ratio: the number of days that the last fuel level lasts, at the average daily use of the 7 days up to the row's last day. Don't add it up across days, not even through its numerator and denominator: it depends on the last fuel level. |
| `fuel_cost`, `fill_variance_pct`, `fuel_cost_per_km` | Always `null`: Navixy has no fuel prices or receipts. |

`list_fuel_events` returns the refuels, drains, and anomalies that start in the period, in time order. Besides the [parameters of the domain tools](#parameters-of-the-domain-tools), it has these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `event_type` | No | `"refuel"`, `"drain"`, or `"anomaly"`. By default, all 3. |
| `min_volume_l` | No | Only the events of at least this many liters. |
| `after` | No | The `next` value of the previous page. |

The response has `events`. Each event has `asset_id`, `title`, `device_id`, `tank`, `event_type`, `reason`, `start`, `end`, `level_before_l`, `level_after_l`, and `volume_l`.

### The place tools

The place tools read visits to the geo objects that the role allows. A stay of at least 120 seconds is a visit, and a stay of 20 to 120 seconds is a pass. A shorter stay doesn't count. When the asset returns within 2 minutes, Navixy counts it as part of the previous visit.

`get_place_metrics` returns visit figures. `group_by` accepts `place`, `asset`, and `day`. When `group_by` includes `place`, every existing geo object that the role allows has a row, also a geo object with no visit. Besides the parameters of the metrics tools, it has these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `place_ids` | No | Up to 500 geo object IDs, as a row or a visit returns them in `place_id`: UUIDs in lowercase. By default, every geo object that the role allows. |
| `time_from` | With `time_to` | The start of a part of each day, as `HH:mm`, such as `18:00`. |
| `time_to` | With `time_from` | The end of the part, as `HH:mm` and not included, such as `08:00`. It can't be equal to `time_from`. When it's earlier than `time_from`, the part ends on the next day. Then each day keeps its own early hours and its own late hours, so a night from 18:00 to 08:00 counts on 2 days. |

With `time_from` and `time_to`, a row counts the visits that start in that part of each day, and the hours inside it. The metrics:

| Metric | Description |
| ------ | ----------- |
| `place_visit_count` | The number of visits, in the row of the time when the visit starts |
| `place_pass_count` | The number of passes |
| `place_dwell_h` | The hours of the visits inside the row's time |
| `place_avg_dwell_min` | Ratio: the minutes of visits inside the row's time over the number of visits that start in the row. Its `value` is `null` when the row has no visit. |
| `place_unique_count` | The number of geo objects with a visit |
| `place_asset_count` | The number of assets with a visit |

`list_place_visits` returns the visits and passes that start in the period. Besides the parameters of the domain tools, it has `place_ids`, `time_from`, `time_to`, and `after`, and these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `kind` | No | `"visit"` or `"pass"`. By default, both. |
| `min_stay_min` | No | Only the visits and passes of at least this many minutes. |
| `sort` | No | `"entry"`, the default, in the order of entry, or `"stay"`, the longest first. |

The response has `visits`. Each visit has `place_id`, `place_title`, `asset_id`, `asset_title`, `device_id`, `kind`, `entered_at`, `exited_at`, and `stay_min`, the whole stay in minutes. `exited_at` is `null` while the asset is still inside. A visit in progress counts up to `dataUntil`, or up to the asset's first position outside the geo object if that comes earlier. This applies to `stay_min`, `place_dwell_h`, and `min_stay_min`.

New visits appear as data arrives, so a later page can skip a visit added after the page before. With `sort` `"stay"`, a visit in progress also gets longer, so a later page can skip it or show it again.

### The driver tools

The driver tools read the violations of the trips and stops that start in the period. A violation counts on the day when its trip or stop starts. The data doesn't name drivers, so the figures are for each vehicle. A rule is the limit at which Navixy counts a violation, such as a speed.

Navixy checks the rules of the workspace. When the workspace has no rule that Navixy can check, Navixy uses its built-in rules, which don't check harsh turns. A count and a rate include only the trips and stops that Navixy has checked for that violation type. They're `null` when no trip or stop was checked, for example when the GPS device doesn't support the type.

`get_driver_metrics` returns driving figures. `group_by` accepts `asset`, `code`, and `day`. `code` splits the rows by violation type, such as `overspeed`. Where `group_by` names assets or days and no code, every asset of the call and every day of the period has a row. Where it names codes, a code has a row once Navixy has recorded it for a trip or a stop of the period. A code that no trip or stop was checked for, such as a type that the GPS device doesn't support, has every metric `null` except `driver_driving_h` and `driver_distance_km`. A row of a `code` counts that violation type only, and the metrics of the other types are `null` in it. Its `driver_driving_h` and `driver_distance_km` are the same as in the rows of the other codes, so don't add them up across codes. The metrics:

| Metric | Description |
| ------ | ----------- |
| `driver_driving_h` | The driving time of all trips, in hours, as Trips and stops counts it |
| `driver_distance_km` | The distance of all trips, in km |
| `driver_speeding_count` | The number of speeding violations, code `overspeed` |
| `driver_speeding_h` | The time over the speed limit, in hours |
| `driver_max_excess_kmh` | The largest excess over the speed limit, in km/h. Don't add it up across rows. |
| `driver_harsh_brake_count` | The number of harsh braking violations, code `harsh_brake` |
| `driver_harsh_accel_count` | The number of harsh acceleration violations, code `harsh_accel` |
| `driver_harsh_corner_count` | The number of harsh turn violations, code `harsh_turn` |
| `driver_event_count` | The number of dangerous events: speeding, harsh braking, harsh acceleration, and harsh turns. In a row of a code, the violations of that code. |
| `driver_events_per_100km` | Ratio: dangerous events per 100 km |
| `driver_brake_per_100km`, `driver_accel_per_100km`, `driver_corner_per_100km` | Ratio: harsh braking, acceleration, or turns per 100 km |
| `driver_speeding_share_pct` | Ratio: the share of the driving time over the speed limit, in percent |

The distance of a rate includes only the trips that Navixy has checked for the violation type, so it can be shorter than `driver_distance_km`. Navixy computes no risk score. An AI client can combine the rates, the share, and the largest excess into one.

`list_driving_events` returns single violations, in time order. Besides the parameters of the domain tools, it has these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `event_type` | No | A list of violation codes: `overspeed`, `harsh_accel`, `harsh_brake`, `harsh_turn`, `harsh_lane_change`, `excessive_idle`, `high_rpm`, `trip_duration`, `geofence_exit`, `seatbelt_unbuckled`, and `sos`. By default, every code. |
| `min_excess_kmh` | No | Only the speeding violations at least this many km/h over the limit. The response then has no other code. |
| `after` | No | The `next` value of the previous page. |

The response has `events`. Each event has `event_type`, the code, and `asset_id`, `asset_title`, and `device_id`. It has `trip_id` and `stop_id`, as `list_trips` returns them: one of them is `null`. It has `start` and `end`. It has `threshold` and `peak` with their `unit`, and `excess_kmh` for speeding. `lat` and `lon` give where the violation started, and `zone_id` and `zone_title` give the geo object that the violation names, such as the geo object of a zone exit.

### The trip tools

The trip tools read trips and stops as Trips and stops detects them. A trip is at least 100 m long, a stop lasts at least 300 seconds, and neither is longer than 24 hours. A trip or a stop counts in full on the day when it starts.

No row and no line counts a trip still in progress. The responses of `get_trip_metrics` and of the first page of `list_trips` list these trips separately, in `trips_in_progress`: at most 50 that overlap the period. `trips_in_progress_omitted` counts the others. When `trips_in_progress` is `null`, Reports can't tell which trips are in progress.

`get_trip_metrics` returns trip figures. `group_by` accepts `asset` and `day`. Every asset of the call and every day of the period has a row. A row with no trip and no stop has 0 when its days have data, but no top speed, and its ratios' `value` is `null`. It has `null` metrics when its days have no data. The metrics:

| Metric | Description |
| ------ | ----------- |
| `trip_count` | The number of trips |
| `trip_distance_km` | The distance of the trips, in km |
| `trip_moving_h` | The driving time of the trips, in hours |
| `trip_stop_count` | The number of stops |
| `trip_stop_h` | The time of the stops, in hours |
| `trip_max_speed_kmh` | The top speed of the trips, in km/h. Don't add it up across rows. |
| `trip_avg_speed_kmh` | Ratio: the distance over the driving time of the trips that have both, in km/h |
| `trip_stops_per_100km` | Ratio: stops per 100 km. Its `value` is `null` when a trip in the row has no distance. |
| `trip_ignition_h` | The hours that the engine ran during the trips and stops |
| `trip_idle_h` | The part of `trip_ignition_h` when the asset stood still |
| `trip_idle_ratio_pct`, `trip_active_asset_days`, `trip_utilization_pct` | Always `null`: Navixy doesn't calculate these figures. |
| `trip_after_hours_km`, `trip_route_adherence_pct`, `trip_distance_gap_pct` | Always `null`: Navixy has no work calendar, planned route, or second source of distance. |
| `trip_night_share_pct`, `trip_weekend_share_pct`, `trip_long_count`, `trip_short_count` | Always `null`: Navixy doesn't sort trips into these groups. |

`trip_ignition_h` and `trip_idle_h` need a GPS device that sends the ignition state or the engine hours. They leave out the trips and stops without this data, and the trips and stops from before December 8, 2026. They're `null` when no trip or stop of the row has this data.

`list_trips` returns single trips and stops, in time order. Besides the parameters of the domain tools, it has these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `kind` | No | `"trip"` or `"stop"`. By default, both. |
| `min_distance_km` | No | Only the trips at least this many km long, and no stops. It can't be used with `kind` `"stop"`. |
| `after` | No | The `next` value of the previous page. |

The response has `lines`. Each line has `kind`, `trip_id` or `stop_id`, `asset_id`, `asset_title`, `device_id`, `start`, `end`, and `duration_min`. A trip also has `moving_min`, `distance_km`, `avg_speed_kmh`, `max_speed_kmh`, and the coordinates where it started and ended, `start_lat`, `start_lon`, `end_lat`, and `end_lon`. A stop has `lat` and `lon`. A value that Navixy has no data for is `null`.

`get_trip_track` returns the track of one trip. It has only these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | Yes | The workspace, as `context` lists it. |
| `timeZone` | Yes | The time zone of the times in the response, in the IANA format. |
| `trip_id` | Yes | The trip's ID, as `list_trips` or `list_driving_events` returns it. A stop's ID returns an error. |

The response has `trip_id`, `asset_id`, `asset_title`, `start`, and `end`. `points` lists the positions in time order, each with `at`, `lat`, `lon`, and `speed_kmh`. A track has up to 200 points. A longer track keeps the first position of each time step and the last position. Then `step_seconds` gives the step, and `points_omitted` counts the positions left out. For a track with every position, `step_seconds` is `null`. The GPS device's history keeps positions for 3 months, so an older trip returns no points. The history keeps only the last position of each message from the GPS device, and no message that reached Navixy late. So `points` can have gaps or be empty, for example for a trip that the device sent after a time without a connection. The trip's figures in `list_trips` come from all its positions. `get_trip_track` needs the `trips` domain, also for a `trip_id` from `list_driving_events`.

### The sensor tools

The tools identify a sensor by its `sensor` code, its `unit`, and its `type`, and never mix the readings of 2 sensors. When several GPS devices of one asset send the same sensor, they count as one sensor of the asset. Both tools have the `sensors` parameter: up to 50 sensor codes, as a row returns them in `sensor`. By default, every sensor.

`get_sensor_metrics` returns a row for each sensor. `group_by` accepts `asset` and `day`. By default, a row stands for a sensor of all the assets over the whole period. A sensor has rows only when it has a reading in the period. Each row has `sensor`, `unit`, and `type`. The metrics:

| Metric | Description |
| ------ | ----------- |
| `sensor_reading_count` | The number of readings |
| `sensor_last_value` | The last reading. Don't add it up across rows. |
| `sensor_min_value`, `sensor_max_value` | The lowest and the highest reading |
| `sensor_avg_value` | Ratio: the sum of the readings over their number. For an on/off sensor, the share of readings that are on. |
| `sensor_coverage_pct` | Ratio: the percentage of the intervals with a reading, counted in hours. The value is rounded down to 0.1, so it's 100 only when every interval has a reading. |
| `sensor_pause_count` | The number of gaps. A gap is a break in the readings that lasts more than 2.5 times as long as the sensor's usual break between readings. It counts on the day when it starts. |
| `sensor_offline_h` | The hours of the gaps |
| `sensor_hours_above`, `sensor_hours_below`, `sensor_hours_critical`, `sensor_breach_count`, `sensor_compliance_pct` | Always `null`: Navixy has no sensor limits. |
| `sensor_anomaly_count` | Always `null`: Navixy has no valid range of a sensor. |
| `sensor_discrete_h` | The hours that an on/off sensor, such as the ignition, was on. It has the same value as **Time on** in the **Sensor readings** report. A reading of 1 counts as on until the next reading, for 6 minutes at most. The value is 0 when the sensor sent readings but was never on. It's `null` for every other sensor, and when the row includes days from before Navixy started to count this time. Then `note` gives the start time. |
| `sensor_discrete_count` | Always `null`: Navixy doesn't count the switches of an on/off sensor. |

The coverage and the gaps are counted in intervals, as the **Sensor readings** report counts them. The response gives the interval in `coverage_step_seconds`. A longer period has a longer interval, so the coverage of the same day can differ between a week and a quarter. When reading the period at this interval needs more data or more time than one call has, `sensor_coverage_pct`, `sensor_pause_count`, `sensor_offline_h`, and `coverage_step_seconds` are `null`. Every metric of a day with no reading is `null` too, and `note` says why. Name fewer assets or sensors, or a shorter period, or call again.

`get_sensor_series` returns the readings over time. Besides the parameters of the domain tools and `sensors`, it has this parameter:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `step` | No | The interval of a point, in seconds: `600`, `1800`, `3600`, `14400`, or `86400`. By default, the shortest interval that keeps a series within 150 points: 10 minutes for 1 day. |

The response has `step_seconds` and `series`. Each series is one sensor of one GPS device, with `asset_id`, `asset_title`, `device_id`, `sensor`, `unit`, `type`, and `points`. Each point is an interval with a reading: `at`, the start of the interval, and `average`, `min`, `max`, `first`, `last`, and `samples`, the number of readings. A point's `at` can be compared with a trip's `start` and `end`.

A response has whole series only: up to 50 series and 150 points in all. `series_omitted` counts the series left out. To read them, name fewer sensors or assets. Or, when the response has fewer than 50 series, choose a shorter period with `step` set to the response's `step_seconds`, or a longer `step` while `step_seconds` is under 86400. Reports returns an error for a `step` that gives a series more than 150 points, and the error names the shortest `step` that works.

### The situation tools

A situation is something that a rule of the workspace detected, such as speeding or a door that was open too long. A situation starts when the rule's condition has been true for as long as the rule requires. The situation tools read these situations. They don't list, create, or change rules.

The situation tools belong to no domain, so `context` doesn't list them, and they need no **Report template**. The key's role needs Reports with the **Standard reporting** feature. In Business Data Repository, it needs the **View** action for the asset and for the GPS device of the latest event. For a situation in a geo object, it also needs the **View** action for that geo object.

{% hint style="warning" %}
The events of a situation have the values that the rule read, such as a fuel level or the position of the asset. A key can read them here even when its role has no report template.
{% endhint %}

`situation_list` returns the situations that are open now and the situations that closed in the last 90 days, the latest opened first. It returns 50 situations at a time and has these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | Yes | The workspace, as `context` lists it. |
| `timeZone` | Yes | The user's time zone in the IANA format. The times in the response are in UTC all the same. |
| `open` | No | `true` for the open situations, or `false` for the closed ones. By default, both. |
| `rule` | No | The name of a rule, as a situation returns it in `rule.name`. |
| `subject` | No | The ID of an asset or a GPS device. |
| `severity` | No | `"info"`, `"warning"`, or `"critical"`. |
| `after` | No | The `next` value of the previous page. |

The tool has no parameter for a period. A `rule` or a `subject` that matches nothing returns an empty list, not an error. The list is also empty when the workspace has no rules, so an empty list doesn't prove that nothing happened.

The response has `items`, `next`, and `as_of`, the time when Reports read the situations. Each item has these fields:

| Field | Description |
| ----- | ----------- |
| `id` | The ID of the situation, for `situation_get`. |
| `rule` | The `name` and the `version` of the rule. |
| `subject` | The asset or the GPS device, with its `type`, `id`, and `label`. |
| `severity` | `info`, `warning`, or `critical`. |
| `began`, `opened` | When the condition became true, and when it had been true for as long as the rule requires. |
| `ended`, `closed` | When the condition stopped being true, and when the situation closed. Both are `null` while the situation is open. |
| `ongoing` | `true` while the situation is open. |
| `duration_s` | The seconds from `began` to `ended`, or to `as_of` while the situation is open. |
| `known` | When Navixy recorded the first event. It's `null` when Navixy no longer has this event or the role doesn't allow it. |
| `began_before_watch` | `true` when the condition was already true when the rule started to check it. The condition can have started earlier than `began`. |
| `certainty` | `unknown` when the data doesn't show whether an open situation continues. |

`situation_get` returns one situation with its events. Besides `workspace_id` and `timeZone`, it has the required parameter `situation`, the ID of the situation. The response has `situation`: the fields of the item and `events`, in time order. An event says what the rule read in `causes`, next to the limits in `thresholds`. The first event says why the situation opened. The last event of a closed situation has a `reason`, for example that the condition ended or that the rule was turned off.

A response has at most 50 events: the first one and the 49 latest. `events_omitted` counts the others. Events that the role doesn't allow aren't in the response, and `events_omitted` doesn't count them.

`list_driving_events` also returns speeding, but from the check of trips and stops. The same speeding can be in both tools, so don't add up their numbers.

### The propose\_report tool

`propose_report` checks a report as the report page would open it, and returns a link that opens it. The tool works for every report type in `templates`. It has these parameters:

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | Yes | The workspace, as `context` lists it. |
| `timeZone` | Yes | The user's time zone in the IANA format, such as `Europe/Madrid`. |
| `report` | Yes | The report type's code, as `context` lists it in `templates`, such as `trips_and_stops`. |
| `from` | Yes | The period's first day, such as `2026-11-30`. |
| `to` | Yes | The period's last day, included. The period has at most 31 days and ends today at the latest. |
| `assets` | Yes | `"all"`, or a list of up to 200 asset IDs, as `context` lists them. |
| `view` | No | The view options of the report type, as the table below lists them. |

| Field of view | Report type | Description |
| --------------- | ----------- | ----------- |
| `tab` | Trips and stops | `"days"` opens the **Days** tab, and an asset ID opens the asset's tab. By default, the report opens on the **Summary** tab. |
| `kind` | Trips and stops | `"trip"` or `"stop"` keeps only trips or only stops in the log. By default, the log has both. |
| `step` | Sensor readings | The interval in seconds: `300`, `600`, `1800`, `3600`, `14400`, or `86400`. By default, the report uses its default interval for the period. |

Analytics MCP ignores a parameter that `propose_report` doesn't have, and Reports doesn't receive it. Reports refuses a view option that the report type doesn't have, such as `step` for Trips and stops.

The response has the checked report in `report`, `from`, `to`, `assets`, and `view`, and the link in `link`. When the `step` is too short for the period, Reports uses the shortest interval that the period allows. Then `adjusted` names the changed field and the reason. Reports refuses every other mistake with the error `invalid_tool_call`.

The link opens the report in Reports, in the call's workspace. A link to `locations_and_visits` opens the report for all geo objects, with a **Minimum visit duration** of 2 minutes. The link has no time zone: the report page uses the browser's time zone. When the period ends after today in the browser's time zone, the report opens with its default period.

`propose_report` reads no data, so it doesn't count toward the limit of calls that read data.

### Reports errors

Each call of a domain tool counts toward the limit of calls that read data: each metrics call, each page of a list, each track, each series, and each situation. This includes the situation tools. A call that Reports refuses before it reads, such as a call with a wrong period, doesn't count. A call refused for `size` counts, because Reports refuses it after it starts to read. A `get_trip_track` call that Reports refuses under `trip_id`, or for a track too large to read, counts for the same reason.

Besides the [errors from the products](#errors-from-the-products), the Reports tools return these errors:

| Status | Code | Cause | What to do |
| ------ | ---- | ----- | ---------- |
| 400 | `invalid_tool_call` | The details name `size`: the call needs more data than one call can read. | Ask for a shorter period, fewer assets, fewer geo objects or sensors, or a longer `step`. |
| 400 | `invalid_tool_call` | The details name `sort`: the metric isn't one of the metrics of the call. | Add the metric to `metrics`, or sort by another metric. |
| 400 | `invalid_tool_call` | The details name `after`: the value isn't a `next` that this tool returned, or in `list_place_visits` it's a `next` of the other `sort`. Reports doesn't check the other parameters, so keep them the same on every page. | Read the list again from the first page. |
| 400 | `invalid_tool_call` | The details name `place_ids`: the role doesn't allow the geo object. | Use the IDs that `get_place_metrics` returns. |
| 400 | `invalid_tool_call` | The details name `trip_id`: no trip of this ID, or the role doesn't allow its asset. A stop's ID returns this error too. | Use a `trip_id` that `list_trips` returns. |
| 400 | `invalid_tool_call` | The details name `situation`: no situation of this ID, or the role doesn't allow it. | Use an `id` that `situation_list` returns. |
| 403 | `insufficient_rights` | The role doesn't allow the domain's report template with **execute**. | Use a key whose role allows the report template. |
| 503 | `report_source_unavailable` | Reports can't read the data at the moment, or a track is too large to read, or the workspace has more assets or geo objects than Reports can list. | Try again later. When the workspace is too large, trying again doesn't help. |

## Dashboards tools

Dashboards has one tool, `read_dashboard`, and its part of the `context` response. To learn which questions the tool answers, see [Dashboards in Analytics MCP](dashboards.md).

### What context returns for Dashboards

With a workspace ID, the `dashboards` part of the `context` response has these fields:

| Field | Description |
| ----- | ----------- |
| `now` | The current time in the time zone of the call, with its offset, such as `2026-12-07T16:07:52+01:00`. |
| `timeZone` | The time zone of the call. |
| `dashboards` | The dashboards that the key's role allows, in the order of the tabs in Dashboards. Each has its `code`, such as `trips`, its `name`, such as `Trips`, and `ranges`, the IDs of its periods. |

The dashboards and their periods:

| Code | Name | Periods |
| ---- | ---- | ------------------ |
| `live_status` | Live status | None (`ranges` is `[]`) |
| `trips` | Trips | `1h`, `6h`, `12h`, `24h`, `7d`, `14d`, `31d` |
| `conditions` | Fleet health | `1h`, `6h`, `12h`, `24h`, `7d`, `14d`, `31d` |

When the role includes the **Standard dashboards** feature but no dashboard, `dashboards` is an empty list. The `context` call reads no panel, so it doesn't count toward the limit of dashboard reads.

### The read\_dashboard tool

`read_dashboard` reads all the panels of one dashboard for one period, as the dashboard page shows them.

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `workspace_id` | Yes | The workspace, as `context` lists it. |
| `timeZone` | Yes | The time zone of the times in the response, in the IANA format, such as `Europe/Madrid`. Dashboards refuses a fixed offset, such as `+01:00`, except UTC. |
| `dashboard` | Yes | The dashboard's code, as `context` lists it, such as `trips`. |
| `range` | For Trips and Fleet health | The period's ID, as `context` lists it, such as `7d`. The period ends at the current time. Live status has no periods and accepts no `range`. |
| `previous` | No | `true` reads the period of the same length just before the period in `range`, to compare the 2 periods. `false`, the default, reads the period that ends now. Live status accepts neither `range` nor `previous`. |

The response has the dashboard's code in `dashboard`, its `name`, `range`, and `previous`. The period's start and end are in `from` and `to`, in the call's time zone. For Live status, `range`, `from`, and `to` are `null`. Then `panels` lists every panel of the dashboard, each with its `id`, `type`, and `title`. A panel with data also has these fields:

* `description`: The help text of the panel on the dashboard page.
* `fields`: Each value's `key`, its `label`, and its `unit`, such as `km`. A count and a plain number have no unit.
* `rows`: The rows of a tile, a pie or bar chart, or a table. A panel returns up to 50 rows, and `rowsLeftOut` counts the remaining rows.
* `series`: The lines of a chart over time, in place of `rows`. Each line has `points`, its number of points, and `times`, the times of up to 48 points. For each value, it has `first`, `last`, `min`, `max`, and `mean`, and the values of the points in `values`. For every period except 1 hour, each point is the average of a part of the period, at the start of the part.

A panel without data has `unavailable` in place of these fields, with the reason. For example, the tool doesn't read the panel, or Dashboards has no data source for it yet. A panel whose data is too large for one read also has no data. The other panels of the response still have their data.

The **Asset positions**, **Geo objects**, and **Asset trip details** panels always have `unavailable`, and so do the **SOS events** and **Seatbelt violations** panels of Fleet health. The **Address** and **Current geo object** columns of **Fleet details** aren't in the response. A distance is in km, a duration in decimal hours, a speed in km/h, and a voltage in V. Coordinates are in degrees, to 5 decimal places.

Each `read_dashboard` call counts toward the limit of dashboard reads, also when a panel in it fails or the read takes too long. A call that Dashboards refuses before it reads, such as a call with a wrong `range`, doesn't count.

## Limits

Navixy sets these limits on its servers and can change them.

| Limit | Value |
| ----- | ----- |
| Workspaces that `context` lists | Up to 50 |
| Calls that read data | 250 in 24 hours for one key in one workspace, separately in Reports and in Dashboards. In Reports, each page of a list counts as one call. Calls of `context` and of the tool that prepares a report link don't count. |
| Key checks | Analytics MCP checks the key with Navixy and keeps the result for up to 5 minutes. It accepts 100 failed key checks per minute from one network address, and 100 key checks per minute for one key. An AI client that uses its own key stays far below these limits. |
| Time for one tool call | Up to 60 seconds: up to 5 seconds to check the key, and up to 55 seconds for the product's response. Reading a dashboard takes the longest. |
| Deleted key | Keeps working for up to 5 minutes after it's deleted. An expired key stops at its expiration time. |

## Errors

A tool that fails returns an error to the AI client, and the client tells you what went wrong. Ask the client what the tool returned when the answer isn't clear.

### Errors from the products

When a product refuses a call, the tool returns the product's HTTP status, code, and message. For a wrong parameter, the error also has details that name the parameter. For example:

```json
{
  "error": {
    "status": 403,
    "code": "product_not_enabled",
    "message": "The Reports product is not enabled."
  }
}
```

| Status | Code | Cause | What to do |
| ------ | ---- | ----- | ---------- |
| 400 | `invalid_tool_call` | A parameter is wrong, such as a period that is too long or an unknown asset. The details name the parameter. | The AI client corrects the call and tries again. |
| 403 | `product_not_enabled` | The key's role doesn't include the product in this workspace, or the workspace doesn't include the product. | Use a key whose role includes the product. |
| 403 | `insufficient_rights` | The role includes the product but not this data: the **Standard reporting** or **Standard dashboards** feature is missing, or the role doesn't allow the report template with **execute**, or the dashboard. | Use a key whose role allows the data. |
| 429 | `tool_rate_limited` | The key made 250 calls that read data in this workspace in the last 24 hours. | Try again later: the limit counts the calls of the last 24 hours. |
| 503 | `tool_unavailable` | The product is busy, or a dashboard didn't load in time. | Try again later or ask for a shorter period. |

When the product doesn't respond at all, the error has a reason instead, such as `no answer: timeout`. Try again later.

### Errors from the key check

Analytics MCP checks the key for the workspace of each call. IAM is the Navixy service that does the check. When the check fails, the tool returns one of these messages:

| Message | Cause | What to do |
| ------- | ----- | ---------- |
| "IAM refused the workspace (...). Call context with no workspace_id to list yours." | The key's role doesn't cover the workspace, or the workspace ID is wrong. The text in parentheses says which. It can also say that the key needs a second sign-in step, which a key can't give. | The AI client calls `context` and picks a workspace from the list. For a second sign-in step, contact Navixy. |
| "Your key's role reaches no workspace (...)." | The role covers no workspace. | Use a key whose role covers a workspace. |
| "IAM could not sign your key in: it is unavailable. Try again." | Navixy couldn't check the key for a moment. | Try again in a few seconds. |
| "IAM could not sign your key in." | IAM returned an unexpected response when it checked the key. | Try again later. Contact Navixy if the error repeats. |
| "Send this call with its workspace_id in a request of its own, not in a batch." | The AI client sent several calls in one request. | The AI client sends each call in a request of its own. |

When IAM rejects the key itself, for example because the key is deleted, Analytics MCP rejects the connection and runs no tool. See [The AI client shows an HTTP status from Analytics MCP](troubleshooting.md#the-ai-client-shows-an-http-status-from-analytics-mcp).

## See also

* [Analytics MCP](README.md): Learn what Analytics MCP is and which data the key gives access to.
* [Connect Analytics MCP](connect-analytics-mcp.md): Create an API key and add the server to your AI client.
* [Troubleshooting Analytics MCP](troubleshooting.md): Fix an AI client that can't connect or gets no data.
