---
description: >-
  Query your telematics and business data with SQL, and connect BI tools and
  your own applications to the same tables.
tags:
  - overview
  - beta
---

# IoT Query Premium

IoT Query Premium answers the questions about your fleet that no ready-made view does, such as how long each asset group spends in each geo object per week. It gives you your fleet's data as SQL tables, which you read from your own BI tools and applications. Reports and Dashboards in Location Intelligence show fixed views of the same kind of data.

<figure><img src=".gitbook/assets/iot-query-premium-overview.webp" alt="Illustration of IoT Query Premium as a stack of three layers. The bottom layer shows vehicles on a road, the middle layer a map with location pins, and the top layer a bar chart. Above the stack, the text reads IoT Query, Multi-layered analytics stack, Telematics Data Intelligence."><figcaption><p>IoT Query Premium turns the data that your vehicles send into tables for analysis</p></figcaption></figure>

## What you can do with IoT Query Premium

**Combine business and telemetry data.** For example, to compare a sensor reading with a value that you store on each asset, one query can join your assets, geo objects, and custom fields with the positions and sensor values of their GPS devices. [Data schema](data-access/data-schema/#how-tables-join) shows how the tables join.

**Use one set of tables in each tool that you connect.** When your company already uses a business intelligence (BI) tool, connect it to the tables of your workspace. BI tools, SQL clients, and your own applications then calculate their results from the same data. The tables are stored in ClickHouse, a database built for analytical queries, so any BI tool with a ClickHouse connector can connect. [Use third-party BI tools](data-access/third-party-bi-tools/) has guides for Power BI, Apache Superset, Grafana, and Streamlit.

## Who it is for

Analysts, fleet managers and operations teams, and developers each use IoT Query Premium in their own way:

* **Analysts** who build dashboards and reports in a BI tool, instead of exporting data to spreadsheets. Start with [Use third-party BI tools](data-access/third-party-bi-tools/). You need basic SQL to write the queries.
* **Fleet managers and operations teams** who open these dashboards, instead of waiting for one-off reports. They don't need SQL.
* **Developers, data engineers, and BI specialists** who use the data in their own BI tools, data warehouses, or applications, with SQL instead of an API. Follow [Private Telematics Lakehouse](data-access/) in order: [connect](data-access/connection-setup.md), learn the [data schema](data-access/data-schema/), and [use a third-party BI tool](data-access/third-party-bi-tools/).

## Core concepts

* **Private Telematics Lakehouse (PTL):** The data part of IoT Query Premium: your workspace's data as SQL tables, stored in ClickHouse. PTL is a lakehouse in this sense: it keeps raw data as it arrives, together with tables calculated from it.
* **Raw data layer:** Your business data from Business Data Repository and the positions and sensor values that your GPS devices send, stored as they arrive. Query it when you need every data point.
* **Transformation layer:** Tables that Navixy calculates from the raw data, such as trips, stops, fuel use, sensor values in 5-minute periods, and positions in geo objects. Query it for common questions. Telemetry arrives as the GPS devices send it, and Navixy recalculates these tables on a schedule. See [How often the data is updated](data-access/#how-often-the-data-is-updated).
* **Workspace:** A part of your organization with its own data. Each workspace has its own connection details, and a connection reads the data of that workspace only.

[Data schema](data-access/data-schema/) lists the tables and columns of each layer.

## How IoT Query Premium differs from Reports and Dashboards

[Reports](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/reports) and [Dashboards](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/dashboards) in Location Intelligence use the same kind of data and need no SQL, but you can't change what they calculate. In IoT Query Premium, you decide what to calculate and how to show the result.

## Before you start

IoT Query Premium is a product that you enable for a workspace in Navixy Console, when the tariff plan of the workspace covers it. After you enable it, your organization's administrator receives the connection details.

## Where to start

Start with [Getting started](getting-started.md). It takes you from getting IoT Query Premium to your connection details and your first query.

## Section contents

* [Getting started](getting-started.md): Get IoT Query Premium, receive your connection details, and run your first query.
* [Private Telematics Lakehouse](data-access/): Learn where the data comes from, whose data you can see, how often it is updated, and how long it is kept.
  * [Connection setup](data-access/connection-setup.md): Find the connection details and run a first query.
  * [Data schema](data-access/data-schema/): Find the tables and columns of the raw data layer and the transformation layer.
  * [Use third-party BI tools](data-access/third-party-bi-tools/): Choose a BI tool and connect Power BI, Apache Superset, Grafana, or Streamlit.
