---
description: >-
  Add IoT Query Premium to Grafana as a data source and build dashboards on
  its tables.
tags:
  - guide
  - beta
---

# Connect Grafana

Grafana connects to IoT Query Premium through the ClickHouse data source plugin for Grafana. In this guide, you install the plugin and add IoT Query Premium as a data source. Then you build a panel that shows the hourly board voltage of one asset. This guide is for developers and operations teams who monitor GPS device data in Grafana. Before you start, test your connection details as described in [Connection setup](../connection-setup.md#test-the-connection).

{% hint style="info" %}
Grafana Labs develops Grafana and its ClickHouse plugin. A new version can rename a setting or change a step of this guide. If your version looks different, follow the [ClickHouse data source documentation](https://grafana.com/docs/plugins/grafana-clickhouse-datasource/latest/) of Grafana Labs. The connection details of IoT Query Premium stay the same.
{% endhint %}

## Prerequisites

Before you connect, make sure that you have the following:

* Grafana Cloud, or a Grafana server that you run.
* A Grafana user with the Admin role, to install plugins and add data sources.
* The host, user name, and password of IoT Query Premium. See [Connection setup](../connection-setup.md#connection-details).

## Add IoT Query Premium to Grafana

To install the plugin and add the data source, follow these steps:

{% stepper %}
{% step %}
### Install the ClickHouse plugin

1. In Grafana, go to **Connections**, then **Add new connection**.
2. Search for `ClickHouse`.
3. Select the data source named **ClickHouse**, not **Altinity plugin for ClickHouse**, and click **Install**.

On a Grafana server without access to the plugin catalog, install the plugin from the command line and restart Grafana:

```bash
grafana cli plugins install grafana-clickhouse-datasource
```
{% endstep %}

{% step %}
### Add the data source

On the page of the ClickHouse plugin, click **Add new data source**. To name the data source, click the pencil icon next to its name at the top of the page, and enter a name, such as `IoT Query Premium`.
{% endstep %}

{% step %}
### Enter the connection details

Fill in the settings of the data source:

| Setting | Value |
| --- | --- |
| **Server address** | `<HOST>` |
| **Secure Connection** | Selected |
| **Protocol** | **HTTPS** |
| **Server port** | `8443` |
| **Username** | `<USER>` |
| **Password** | `<PASSWORD>` |
| **Default database** | `report` |

**Secure Connection** turns on TLS, which IoT Query Premium connections use. When you select it, the **HTTP** option of **Protocol** changes to **HTTPS**. Select **HTTPS**, not **Native**: `8443` is the HTTPS port of the ClickHouse HTTP interface. **Default database** is under **Additional settings**. It sets which database the query builder opens first. Queries can still read `core_bdr` and `telemetry`.

<figure><img src="../../.gitbook/assets/iqp-grafana-data-source.png" alt="The ClickHouse data source settings in Grafana. Server address is HOST, Protocol is HTTPS, Server port is 8443, Secure Connection is selected, and Username is USER."><figcaption><p>The connection settings of the data source</p></figcaption></figure>

Leave the other settings at their default values.
{% endstep %}

{% step %}
### Test and save the data source

Click **Save & test**. Grafana shows **Data source is working**.
{% endstep %}
{% endstepper %}

## Show a sensor value over time

A Grafana panel that shows a time series needs a query that returns a time column named `time` and one or more value columns. The following query returns the average board voltage per hour of the asset `Truck 12`, in volts, for the time range that the dashboard shows:

```sql
SELECT
    toStartOfHour(bucket_time) AS time,
    round(sum(val_sum) / sum(sample_count) / 1000, 2) AS board_voltage_v
FROM agg.sensor_readings_5m FINAL
WHERE raw_key = 'board_voltage_mv'
  AND asset_id IN
  (
      SELECT toString(id)
      FROM core_bdr.asset FINAL
      WHERE title = 'Truck 12' AND deleted_at IS NULL
  )
  AND $__timeFilter(bucket_time)
GROUP BY time
ORDER BY time
```

The parts of the query that are specific to Grafana and IoT Query Premium are:

* `$__timeFilter(bucket_time)` is a macro of the plugin. Grafana replaces it with a filter for the time range of the dashboard.
* `agg.sensor_readings_5m` has the values of each signal per 5 minutes. `toStartOfHour` and `GROUP BY` add the 5-minute periods up to hours. For a range of several weeks, use `toStartOfDay` for one point per day.
* `board_voltage_mv` stores the voltage of the vehicle power supply in millivolts, so the query divides the average by 1,000.
* `toString(id)` converts the `UUID` of `core_bdr` to text, because the `agg` tables store `asset_id` as text.

For a range of 3 hours, the result is:

| time | board_voltage_v |
| --- | --- |
| 2026-12-09 09:00:00 | 13.98 |
| 2026-12-09 10:00:00 | 14 |
| 2026-12-09 11:00:00 | 13.94 |

To chart another signal, replace `board_voltage_mv` with its name, and remove the division if the signal isn't in millivolts. See [telemetry database](../data-schema/raw-data-layer/telemetry.md#how-sensor-values-are-stored) to find a query that lists the signal names.

To build the panel, follow these steps:

1. Go to **Dashboards**, click **New**, then **New dashboard**.
2. In the **Add** pane, click **Panel**, then **Configure visualization**.
3. Under **Data source**, select `IoT Query Premium`.
4. Set **Editor Type** to **SQL Editor**.
5. Set **Query Type** to **Time Series**.
6. Paste the query and click **Run Query**.
7. Under **Suggestions**, select **Time series**.
8. Click **Save**, enter a title for the dashboard, and click **Save** again.

The panel shows one line with the board voltage of `Truck 12` per hour. When you change the time range of the dashboard, Grafana runs the query again for the new range.

<figure><img src="../../.gitbook/assets/iqp-grafana-board-voltage-panel.png" alt="A Grafana time series panel named Board voltage, V. One line shows the hourly board voltage of an asset over 24 hours, between 13.93 and 14 volts."><figcaption><p>The hourly board voltage of one asset over the last 24 hours</p></figcaption></figure>

Navixy updates `agg.sensor_readings_5m` every 4 hours, so the line can end up to 4 hours before the current time.

## Fix common connection errors

The following table lists the most common errors when Grafana connects to IoT Query Premium:

| Error | Cause | What to do |
| --- | --- | --- |
| ClickHouse isn't in the list of data sources | The plugin isn't installed | Install the plugin as described in [Add IoT Query Premium to Grafana](#add-iot-query-premium-to-grafana) |
| `Authentication failed` | The user name or password is wrong | Enter both again from your connection details. Check that no space was added before or after the password |
| Connection timed out or refused | The host or port is wrong, or a firewall blocks the port from the Grafana server | Check the host and port. Run the test query in [Connection setup](../connection-setup.md#test-the-connection) from the Grafana server |
| SSL error, or the connection waits until it times out | **Secure Connection** isn't selected, or **Protocol** is **Native** | Select **Secure Connection** and set **Protocol** to **HTTPS** |
| The panel shows no data | The time range has no data, or your devices don't send the signal name in the query | Widen the time range. List the signal names of your devices, and check the asset name |
| The panel shows a table, not a line | The query has no column named `time`, or **Query Type** is **Table** | Name the time column `time` and set **Query Type** to **Time Series** |
| `UNKNOWN_TABLE` | The table name has no database | Write the table with its database, for example `agg.sensor_readings_5m` |

## See also

* [report database](../data-schema/transformation-layer/report.md) and [agg database](../data-schema/transformation-layer/agg.md): Find the columns of trips and stops, fuel data, sensor values, and positions in geo objects.
* [telemetry database](../data-schema/raw-data-layer/telemetry.md): Find the signal names that your GPS devices send.
* [Use third-party BI tools](./): Compare Grafana with the other BI tools that connect to IoT Query Premium.
