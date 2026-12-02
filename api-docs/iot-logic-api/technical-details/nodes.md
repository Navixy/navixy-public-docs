---
description: "Build IoT Logic flows with six node types: data source, attribute, logic, webhook, action, and output endpoint. Schema and property reference for each."
tags:
  - legacy
---

# Nodes

{% include "../.gitbook/includes/legacy-note.md" %}

## Data Source node (`data_source`)

This node specifies which devices send data to your flow. It's the entry point of all data flows. Its connector fields can also merge data from an external system into the stream of a device that's already in the node, see [Connector configuration](#connector-configuration).

{% openapi-schemas spec="iot-logic" schemas="NodeDataSource" grouped="true" %}
[OpenAPI iot-logic](../resources/api-reference/IoT_Logic.json)
{% endopenapi-schemas %}

#### Data source node structure

```json
{
  "id": 1,
  "type": "data_source",
  "data": {
    "title": "Your Title Here",
    "source_ids": [12345, 67890]
  },
  "view": {
    "position": { "x": 50, "y": 50 }
  }
}
```

#### Key properties

| Property           | Type    | Required | Description                                                                            |
| ------------------ | ------- | -------- | ---------------------------------------------------------------------------------------- |
| `id`               | integer | Yes      | Unique identifier within the flow                                                        |
| `type`             | string  | Yes      | Must be `"data_source"`                                                                  |
| `data.title`       | string  | Yes      | Human-readable name for the node                                                         |
| `data.source_ids`  | array   | Yes      | Array of device IDs to collect data from. Use each device's `source.id`, not the tracker object ID. See [Source ID vs tracker object ID](#source-id-vs-tracker-object-id) |
| `data.push_type`   | string  | No       | Connector type. Currently only `"http"`. Omit for a devices-only node                    |
| `data.primary_key` | string  | No       | Name of the field that identifies the target device in an inbound push                   |
| `data.mappings`    | array   | No       | Maps inbound `data.primary_key` values to devices already listed in `data.source_ids`    |

#### Source ID vs tracker object ID <a href="#source-id-vs-tracker-object-id" id="source-id-vs-tracker-object-id"></a>

`data.source_ids` takes each device's `source.id` from `tracker/list` (or `tracker/register`), not the tracker object ID (`list[].id`). Submitting a tracker object ID is accepted but silently normalized to an empty array, leaving the node with no device attached and returning no error. `null` or an empty array `[]` in `source_ids` means no devices, not all devices.

### Connector configuration

Use the connector fields to merge data from an external system into the stream of a device that's already in your Navixy account. This lets you combine two systems that describe the same physical asset into one flow, for example a GPS device's native telemetry and a separate battery management system's readings for the same vehicle. In the flow builder, these fields appear on the node's Software tab.

The device that receives the pushed data must already be listed in `data.source_ids`. The connector doesn't create devices, it attributes inbound data to a device that's already part of the node.

{% hint style="warning" %}
Pushed field names share one namespace with the device's own native attributes. A pushed field can share a name with an attribute the device already reports, for example `fuel_level`, `board_voltage`, `analog_1`, or `can_*`. When it does, the push writes into that attribute's existing history instead of creating a new one. Downstream nodes, sensors, reports, and alerts then treat the pushed value as a real reading, so a colliding name can inject false data. For example, a push named `fuel_level` can produce a false refuel or drain event in a report. A connector only ever writes attributes, so a push can't alter system message fields (`speed`, `latitude`, `longitude`, `heading`, `satellites`, `hdop`). A pushed field with one of those names still appears under that name in Data Stream Analyzer.

The same risk applies across flows. Connector-pushed attributes merge at the device level, not scoped to the flow that pushed them. This matters if the same device ID appears in `source_ids` on Data Source nodes in more than one flow. Attributes pushed through one flow are visible in Data Stream Analyzer through every flow that lists the device, even before that other flow receives a push.

Use a naming convention that avoids both cases. Prefix every pushed field with the external system's name, for example `bms_battery_soc` instead of `battery_soc`. If the same device is enriched by more than one flow's connector, prefix with the flow's title instead, for example `<flow_title>_<attribute>`. Otherwise, a push can silently overwrite the device's own reading, or a value pushed by another connector.
{% endhint %}

To configure a connector:

1. List the devices that will receive pushed data in `data.source_ids`, as usual.
2. Set `data.push_type` to `"http"`.
3. Set `data.primary_key` to the name of the field the external system uses to identify each device, for example `"vehicle_id"`.
4. In `data.mappings`, pair each device's `source_id` with the value that identifies it in inbound pushes.

{% hint style="warning" %}
`primary_key` and every `mappings[].primary_key_value` accept only letters, digits, and underscores (`^[a-zA-Z0-9_]+$`). This is stricter than the general field-name/value pattern `POST /iot/logic/flow/push` accepts for its other fields (`^[a-zA-Z0-9_-]+$` / `^[a-zA-Z0-9_-]*$`, both of which allow hyphens). A push whose primary-key value contains a hyphen passes that endpoint's own validation and returns `success: true`, but can never match a mapping, since hyphens can't be stored in one. Use underscores in place of hyphens for any identifier you plan to use as a primary-key value.
{% endhint %}

5. Save the flow. No API endpoint returns the push URL, not even `flow/read`. Assemble it yourself: `flow/read` gives you the flow and node IDs (`value.id`, `value.nodes[].id`). Recommended: combine them with the regional API server domain you're already using, `https://api.eu.navixy.com/v2/iot/logic/flow/push?flow_id=<flow_id>&node_id=<node_id>` (or `api.us.navixy.com`), no extra request needed. Alternative: combine them instead with your account's own web application domain from [`user/get_info`](https://navixy.com/docs/navixy-api/user-api/resources/commons/user#post-user-get_info)'s `paas_settings.domain`, `https://<paas_settings.domain>/api-v2/iot/logic/flow/push?flow_id=<flow_id>&node_id=<node_id>` (note the `/api-v2/` prefix here, not `/v2/`), if you'd rather match what the flow builder UI shows.
6. Configure the external system to send its data to that URL.

See [Merging external system data into a flow](../navixy-iot-guide/merging-external-data-into-a-flow.md#getting-the-push-url) for a full worked example of assembling this URL.

Here's an example that connects two GPS devices to a battery management system reporting the state of charge and temperature of the same vehicles:

```json
{
  "id": 1,
  "type": "data_source",
  "data": {
    "title": "Fleet vehicles with battery management enrichment",
    "source_ids": [987654, 987655],
    "push_type": "http",
    "primary_key": "vehicle_id",
    "mappings": [
      { "source_id": 987654, "primary_key_value": "truck_12" },
      { "source_id": 987655, "primary_key_value": "truck_07" }
    ]
  },
  "view": {
    "position": { "x": 50, "y": 50 }
  }
}
```

With this configuration, a request to `POST /iot/logic/flow/push` that includes `"vehicle_id": "truck_12"` merges its other fields into device `987654`'s data stream:

```bash
curl -X POST "https://api.eu.navixy.com/v2/iot/logic/flow/push" \
  -H "Content-Type: application/json" \
  -H "Authorization: NVX your_api_key" \
  -d '{
    "flow_id": 42,
    "node_id": 1,
    "vehicle_id": "truck_12",
    "battery_soc": 76,
    "battery_temp": 34.2
  }'
```

`battery_soc` and `battery_temp` merge into device `987654`'s attributes, alongside its native GPS data, and downstream nodes can reference them like any other attribute. Both names are new here, so Navixy creates new attributes rather than appending to existing ones. `flow_id`, `node_id`, and the field named in `primary_key` are excluded from the merge. Only the remaining fields become attributes. If no mapping matches the pushed `vehicle_id` value, Navixy discards the push without returning an error.

### Usage notes

* The `data_source` node type is required in every flow
* Multiple devices can be specified in the `source_ids` array
* Each device is identified by its numeric ID in the Navixy system
* A flow can have multiple data source nodes for different device groups
* The connector fields (`push_type`, `primary_key`, `mappings`) are optional, omit them for a devices-only node
* The push URL isn't part of the node's data payload. It isn't returned by `flow/read` or any other endpoint, assemble it yourself from `flow/read` and `user/get_info`, see step 5 above
* `POST /iot/logic/flow/push` is rate-limited to 1 request per second per API key, with a burst size of 1

## Initiate Attribute node (`initiate_attributes`)

This node transforms raw data into meaningful information. It allows for creating new attributes or modifying existing ones through expressions.

{% openapi-schemas spec="iot-logic" schemas="NodeInitiateAttributes" grouped="true" %}
[OpenAPI iot-logic](../resources/api-reference/IoT_Logic.json)
{% endopenapi-schemas %}

#### Initiate Attribute node structure

```json
{
  "id": 2,
  "type": "initiate_attributes",
  "data": {
    "title": "Your Title Here",
    "items": [
      {
        "name": "attribute_name",
        "value": "expression"
      }
    ]
  },
  "view": {
    "position": { "x": 150, "y": 50 }
  }
}
```

#### Key properties

| Property             | Type    | Required | Description                         |
| -------------------- | ------- | -------- | ----------------------------------- |
| `id`                 | integer | Yes      | Unique identifier within the flow   |
| `type`               | string  | Yes      | Must be `"initiate_attributes"`     |
| `data.title`         | string  | Yes      | Human-readable name for the node    |
| `data.items`         | array   | Yes      | Array of attribute definitions      |
| `data.items[].name`  | string  | Yes      | The attribute identifier, shared account-wide rather than scoped to this flow. Uniqueness isn't enforced, see Usage notes |
| `data.items[].value` | string  | Yes      | Mathematical or logical expression  |

### Expression language

For calculations IoT Logic API uses [Navixy IoT Logic Expression Language](../Technologies/navixy-iot-logic-expression-language/).\
Here's a quick reference:

| Feature                | Operators/Examples                  | Description                    |
| ---------------------- | ----------------------------------- | ------------------------------ |
| Mathematical operators | `+`, `-`, `*`, `/`, `%`             | Basic arithmetic operations    |
| Functions              | `now()`, `sqrt()`, `pow()`, `abs()` | Built-in functions             |
| Attribute references   | `speed`, `fuel_level`, `analog_1`   | Reference to device attributes |

{% hint style="info" %}
To find more examples of formulas, see [Calculation examples](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/account/iot-logic/nodes/initiate-attribute-node/calculation-examples) in our User docs.
{% endhint %}

**Expression examples**

| Scenario               | Expression                                                | Description                       |
| ---------------------- | --------------------------------------------------------- | --------------------------------- |
| Temperature conversion | `(temperature_f - 32) * 5/9`                              | Convert Fahrenheit to Celsius     |
| Distance calculation   | `sqrt(pow(x2 - x1, 2) + pow(y2 - y1, 2))`                 | Calculate distance between points |
| Time-based condition   | `hour(time) >= 22 \|\| hour(time) <= 6 ? 'night' : 'day'` | Determine day/night status        |

### Core functions

**`value(parameter, index, validation_flag)`**

* `parameter` (string): Device parameter or calculated attribute name
* `index` (integer, 0-11, optional): Historical depth (0 = newest). Default: 0
* `validation_flag` (string, optional): `"valid"` excludes nulls, "all" includes nulls. Default: `"all"`

**`geofenceName(group, index, validation)`**

Returns the name of the geofence that contains the position of the message, as a string. All three parameters are optional. The function requires the account feature `iot_logic_geofence_search`, and without it `flowCreate` and `flowUpdate` reject the flow. For the parameters, the return values, and the feature, see [Geofence name function](geofence-name.md).

**`inGeofence(id, index, validation)`, `enterGeofence(id)`, `leaveGeofence(id)`**

Test one geofence named by its numeric ID. `inGeofence()` returns whether the device is inside it, and `enterGeofence()` and `leaveGeofence()` return whether the device has just crossed into or out of it. Each returns a boolean, or `null` when it can't answer, for example when the message includes no position. `enterGeofence()` and `leaveGeofence()` take the ID and nothing else. Compare the result with `== true` when the call is one operand of `&&` or `||`. For the parameters, the return values, and every case that gives `null`, see [Geofence functions](geofence-functions.md).

#### Historical data access (`index` )

IoT Logic maintains 12 values per parameter, addressed by index 0 to 11:

* Index 0: current value
* Index 1-10: previous values
* Index 11: oldest available value

Index 12 or higher is out of range. A formula that uses it fails validation with a `JEXL error : value` message and cannot be saved. This applies to `value()` alone. `genTime()`, `srvTime()`, `inGeofence()`, and `geofenceName()` accept any index and save without an error, and the attribute then stays empty for every message.

{% hint style="info" %}
Short syntax is also supported for attribute names in formulas. When referencing only the latest value of an attribute, you can omit the full `value()` function syntax and quotation marks. For example, the temperature conversion formula can be written as `temperature*1.8 + 32` instead of `value('temperature', 0, 'all')*1.8 + 32`.
{% endhint %}

### Usage notes

* Multiple attributes can be defined within a single node
* Expressions execute in real-time as device data arrives
* Historical values are stored in memory for high-performance access
* Use validation flags strategically: "valid" for accurate calculations, "all" when null values are meaningful
* Calculated attributes become available in Data Stream Analyzer and can create custom sensors in Navixy Tracking module when connected to Default Output Endpoint
* Attribute name uniqueness across the account isn't currently enforced at save time. Two unrelated flows can define a calculated attribute with the same name, and the duplicate is accepted without error. The name is shared account-wide in Data Stream Analyzer and custom sensor bindings, and it overwrites a matching device parameter in output data packets. Choose distinctive attribute names to avoid an unintended collision with another flow.

## IF/THEN Logic node (`logic`) <a href="#logic-node-logic" id="logic-node-logic"></a>

This node creates conditional branching points that route incoming data down different paths based on logical expressions. It evaluates conditions against real-time data and creates boolean attributes for monitoring and decision-making.

{% openapi-schemas spec="iot-logic" schemas="NodeLogic" grouped="true" %}
[OpenAPI iot-logic](../resources/api-reference/IoT_Logic.json)
{% endopenapi-schemas %}

#### Logic node structure

```json
{
  "id": 2,
  "type": "logic",
  "data": {
    "title": "Temperature Alert Check",
    "name": "high_temperature_alert",
    "condition": "value('temperature', 0, 'valid') > 75"
  },
  "view": {
    "position": { "x": 150, "y": 50 }
  }
}
```

#### Key properties

<table><thead><tr><th width="158.9090576171875">Property</th><th width="103.3636474609375">Type</th><th width="108.5455322265625">Required</th><th>Description</th></tr></thead><tbody><tr><td><code>id</code></td><td>integer</td><td>Yes</td><td>Unique identifier within the flow</td></tr><tr><td><code>type</code></td><td>string</td><td>Yes</td><td>Must be "logic"</td></tr><tr><td><code>data.title</code></td><td>string</td><td>Yes</td><td>Human-readable name for the node</td></tr><tr><td><code>data.name</code></td><td>string</td><td>Yes</td><td>Name for the boolean attribute created by this node</td></tr><tr><td><code>data.condition</code></td><td>string</td><td>Yes</td><td>Logical expression using Navixy IoT Logic Expression Language</td></tr></tbody></table>

#### Output connections

The Logic node supports two output connection types:

**THEN connection (`then_edge`)**

* Activates when the expression evaluates to `true`
* At least one THEN connection is required

**ELSE connection (`else_edge`)**

* Activates when the expression evaluates to `false`, when it produces no value, or when it fails
* Optional connection

#### Null operand behavior in conditions

A missing value doesn't route to ELSE the same way for every operator, and the stored attribute isn't always coerced to `false`:

| Operator family | Example | Result | Stored under `data.name` | Routes to |
| --- | --- | --- | --- | --- |
| Equality (`==`, `!=`) | `null != 5` | `true` | `true` | THEN |
| Containment (`=~`, `!~`) | `null =~ '.*'` | `false` | `false` | ELSE |
| Starts with, ends with, attribute by name | `attr =^ 'AB'` | no value | nothing | ELSE |
| Starts with, ends with, `value()` result | `value('attr',0,'all') =^ 'AB'` | `false` | `false` | ELSE |
| Relational (`<`, `<=`, `>`, `>=`) | `null > 0` | no value | nothing | ELSE |
| Arithmetic (`+`, `-`, `*`, `/`, `%`) | `null + 1 > 0` | no value | nothing | ELSE |
| Negation (`!`) | `!null` | no value | nothing | ELSE |
| Logical AND, left operand `false` | `false && null` | `false` | `false` | ELSE |
| Logical AND, null operand read | `true && null`, `null && true` | no value | nothing | ELSE |
| Logical OR, left operand `true` | `true || null` | `true` | `true` | THEN |
| Logical OR, null operand read | `false || null`, `null || true` | no value | nothing | ELSE |

A `!=` comparison against a missing value, for example, evaluates to `true` and routes to THEN. That is surprising for a condition meant to detect a specific value. The containment operators `=~` and `!~` accept a missing value and return a real boolean. The starts-with and ends-with operators do so only when the missing value comes from `value()`, and stop the evaluation when the attribute is referenced by name. See [Attribute name versus value()](../Technologies/navixy-iot-logic-expression-language/expression-syntax-reference.md#attribute-name-versus-value).

Two conditions that both route to ELSE can still be told apart, because the node stores `false` only when it evaluated the condition. An empty value under `data.name` means that the condition stopped. See [Null propagation](../Technologies/navixy-iot-logic-expression-language/expression-syntax-reference.md#null-propagation) for why each operator family behaves this way, and [When a saved formula fails on a message](../Technologies/navixy-iot-logic-expression-language/formula-errors.md#when-a-saved-formula-fails-on-a-message) for what happens to the attribute.

#### Common topology patterns

When you need to both trigger a side effect and forward data to Navixy on the same branch, connect the Logic node to both the terminal node and the Output Endpoint node using separate `then_edge` connections.

This applies to any terminal node type (e.g. Action, Webhook) since neither can have outgoing connections downstream. Both `then` edges fire in parallel when the condition is true. A single Output Endpoint node can receive connections from multiple upstream nodes, including from both `then` and `else` branches simultaneously.

{% tabs %}
{% tab title="Action + Output" %}
Use this pattern when you need to send a GPRS command to a device and still forward telemetry data to output on the same branch.

```
[Logic node]
├─ then_edge → [Action node] ← sends command to device
├─ then_edge → [Output Endpoint] ← forwards data
└─ else_edge → [Output Endpoint] ← forwards data
```
{% endtab %}

{% tab title="Webhook + Output" %}
Use this pattern when you need to send an HTTP POST to an external system and still forward telemetry data to output on the same branch.

```
[Logic node]
├─ then_edge → [Webhook node] ← sends HTTP POST to external system
├─ then_edge → [Output Endpoint] ← forwards data
└─ else_edge → [Output Endpoint] ← forwards data
```
{% endtab %}
{% endtabs %}

{% hint style="danger" %}
Do not attempt to chain Action → Output Endpoint or Webhook → Output Endpoint. Both Action and Webhook nodes are terminal and cannot have outgoing connections, this will produce a validation error on the Data Source node: "Flow path or one of its branches doesn't terminate with an output endpoint".
{% endhint %}

### Expression language

For logical conditions IoT Logic API uses [Navixy IoT Logic Expression Language](../Technologies/navixy-iot-logic-expression-language/).

`data.condition` also accepts [`geofenceName()`](geofence-name.md), which returns the name of the geofence containing the position of the message. Compare the result with `==` or `!=`, and note that the function requires the account feature `iot_logic_geofence_search`.

Here's a quick reference:

| Operator category    | Operators                         | Description                       |
| -------------------- | --------------------------------- | --------------------------------- |
| Comparison operators | `==`, `!=`, `<`, `<=`, `>`, `>=`  | Basic comparison operations       |
| Logical operators    | `&&`, `\|\|`, `!`                 | Logical operations (and, or, not) |
| Pattern matching     | `=~`, `!~`                        | Pattern matching operations       |
| String operators     | `=^`, `!^`, `=$`, `!$`            | String comparison operations      |
| Attribute references | `speed`, `fuel_level`, `analog_1` | Reference to device attributes    |

#### Expression examples

| Expression                                                                   | Description                               |
| ---------------------------------------------------------------------------- | ----------------------------------------- |
| `value('temperature', 0, 'valid') > 75`                                      | Temperature monitoring                    |
| `value('speed', 0, 'valid') > 60 && value('current_hour', 0, 'valid') >= 18` | Complex conditions with logical operators |
| `value('lock_state', 0, 'valid') =~ ['locked', 'unlocked']`                  | Pattern matching with arrays              |

### Usage notes

* The Logic node creates a boolean attribute using the `data.name` value.
* This attribute appears in Data Stream Analyzer and can be referenced by subsequent nodes.
* Any non-`true` result, including evaluation errors, routes through the ELSE path. A condition that stopped stores nothing under `data.name`, while a condition that is genuinely `false` stores `false`. That difference is how you tell the two apart. See [Null operand behavior in conditions](#null-operand-behavior-in-conditions) for how this plays out per operator.
* Multiple Logic nodes can be chained together for complex decision trees.

## Webhook node (`webhook`)

This node sends HTTP POST requests with IoT data to external endpoints, enabling real-time integration with any third-party system or API that accepts HTTP requests.

{% openapi-schemas spec="iot-logic" schemas="NodeWebhook" grouped="true" %}
[OpenAPI iot-logic](../resources/api-reference/IoT_Logic.json)
{% endopenapi-schemas %}

**Webhook node structure:**

```json
{
  "id": 5,
  "type": "webhook",
  "data": {
    "title": "External API Integration",
    "trackable_node_id": "webhook_3b7a9aa3",
    "url": "https://api.example.com/iot/data",
    "headers": [
      {
        "key": "Content-Type",
        "value": "application/json"
      },
      {
        "key": "Authorization",
        "value": "Bearer token123"
      }
    ],
    "body": "{\"device_id\": \"{{device_id}}\", \"temperature\": \"{{temperature}}\", \"location\": {\"lat\": \"{{latitude}}\", \"lng\": \"{{longitude}}\"}, \"timestamp\": \"{{message_time}}\"}"
  },
  "view": {
    "position": { "x": 550, "y": 100 }
  }
}
```

#### Key properties

| Property       | Type    | Required | Description                                                                |
| -------------- | ------- | -------- | -------------------------------------------------------------------------- |
| `id`           | integer | Yes      | Unique identifier within the flow                                          |
| `type`         | string  | Yes      | Must be "webhook"                                                          |
| `data.title`   | string  | Yes      | Human-readable name for the node (max 255 characters)                      |
| `data.trackable_node_id` | string | No (read-only) | Auto-generated identifier, max 64 characters; also used as this node's attribute name in Data Stream Analyzer |
| `data.url`     | string  | Yes      | Target endpoint URL with http:// or https:// protocol (max 255 characters) |
| `data.headers` | array   | No       | HTTP headers for POST requests (max 10 items)                              |
| `data.body`    | string  | No       | Request body template with attribute references (max 4000 characters)      |

### Body template syntax

The webhook body supports attribute references using `{{attribute_name}}` syntax:

**Syntax rules:**

* Reference attributes from upstream nodes: `{{device_id}}`, `{{temperature}}`
* Create nested JSON structures: `{{location.latitude}}`
* Null attributes output as JSON null: `"attribute": null`

{% tabs %}
{% tab title="Example body template" %}
```
{
  "device_id": "{{device_id}}",
  "temperature": "{{temperature}}",
  "location": {
    "lat": "{{latitude}}",
    "lng": "{{longitude}}"
  },
  "timestamp": "{{message_time}}"
}
```
{% endtab %}

{% tab title="Real-world example (ticket creation system)" %}
```
{
  "properties": {
    "subject": "Device maintenance {{device_id}}",
    "content": "Device communication failure. Diagnostic required.",
    "priority": "HIGH",
    "category": "Maintenance",
    "device_id": "{{device_id}}"
  }
}
```
{% endtab %}
{% endtabs %}

### Headers configuration

Headers must be explicitly specified, including `Content-Type`. Common authentication patterns:

{% tabs %}
{% tab title="Bearer token authentication" %}
```
{
  "headers": [
    {
      "key": "Content-Type",
      "value": "application/json"
    },
    {
      "key": "Authorization",
      "value": "Bearer your_token_here"
    }
  ]
}
```
{% endtab %}

{% tab title="API key authentication" %}
```
{
  "headers": [
    {
      "key": "Content-Type",
      "value": "application/json"
    },
    {
      "key": "X-API-Key",
      "value": "your_api_key_here"
    }
  ]
}
```
{% endtab %}
{% endtabs %}

### Usage notes

#### Execution behavior

**Request processing:**

* Each incoming message triggers one HTTP POST request immediately
* Requests execute asynchronously without waiting for response
* Failed requests are not retried automatically

**Data availability:**

* Access to all attributes from connected upstream nodes
* Direct attribute references only (expressions not supported in body template)

#### Tips

* Webhook nodes function as **terminal nodes** - they do not pass data to downstream nodes
* Requests use **fire-and-forget** model without response validation or retry logic
* Use HTTPS protocol for production endpoints to ensure data security
* All headers including `Content-Type` must be explicitly specified
* Common configuration errors to avoid:
  * Missing `Content-Type` header when sending JSON
  * Incorrect authentication method (verify against receiving endpoint requirements)
  * Body format mismatch (validate template against target API specification)
  * URL protocol omission (always include `https://` or `http://`)
  * Attribute name mismatches (ensure referenced attributes exist in upstream nodes)
* The Webhook node enables integration with RESTful APIs, webhook platforms (Zapier, Make, n8n), ticketing systems, CRM platforms, and custom internal systems
* For more information on webhook configuration, see [Webhook node user guide](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/account/iot-logic/nodes/webhook-node)
* `data.trackable_node_id` is generated automatically when the node is created and can't be changed. Its value (e.g. `webhook_1a2b3c4d`) also appears as an attribute name in Data Stream Analyzer, showing `0` when the node hasn't fired and `1` when it has. This lets you distinguish results when a flow has multiple Webhook nodes.

## Device action node (`action`)

This node executes automated commands when triggered by incoming data. It transforms data flows into device control actions, enabling automated responses to conditions detected in earlier nodes.

{% openapi-schemas spec="iot-logic" schemas="NodeAction" grouped="true" %}
[OpenAPI iot-logic](../resources/api-reference/IoT_Logic.json)
{% endopenapi-schemas %}

#### Device action node structure

```json
{
  "id": 4,
  "type": "action",
  "data": {
    "title": "Engine Control on Overspeed",
    "trackable_node_id": "action_50fb2abc",
    "actions": [
      {
        "type": "set_output",
        "number": 1,
        "value": false
      },
      {
        "type": "send_gprs_command",
        "command": "engineoff",
        "reliable": true
      }
    ]
  },
  "view": {
    "position": { "x": 600, "y": 300 }
  }
}
```

#### Key properties

| Property       | Type    | Required | Description                                |
| -------------- | ------- | -------- | ------------------------------------------ |
| `id`           | integer | Yes      | Unique identifier within the flow          |
| `type`         | string  | Yes      | Must be "action"                           |
| `data.title`   | string  | Yes      | Human-readable name for the node           |
| `data.trackable_node_id` | string | No (read-only) | Auto-generated identifier, max 64 characters; also used as this node's attribute name in Data Stream Analyzer |
| `data.actions` | array   | Yes      | Array of action definitions (max 10 items) |

### Action types

The Device action node supports two types of automated responses:

#### Set Output action

Controls device outputs by switching them on or off.

```json
{
  "number": 1,
  "value": true
}
```

**Properties:**

* `number` (integer, required): Output number (1-8) as shown in device UI
* `value` (boolean, required): The state to set (true = on, false = off)

#### Send Command action

Transmits custom GPRS commands directly to devices.

```json
{
  "command": "engine_block",
  "reliable": true
}
```

**Properties:**

* `command` (string, required): Custom command string (1-512 characters)
* `reliable` (boolean, optional, default: true): Whether to retry if device is offline

### Usage notes

* Device action nodes function as **terminal nodes** - they do not pass data to downstream nodes
* Actions execute **sequentially** in the order they appear in the `actions` array
* Commands are sent only to **devices that provided the triggering data**
* Each node can contain **up to 10 actions** of mixed types
* When connected to Logic nodes, actions execute only for devices where the condition evaluated to `true`
* Device compatibility varies - ensure your devices support the specific outputs or commands being configured
* `data.trackable_node_id` is generated automatically when the node is created and can't be changed. Its value (e.g. `action_1a2b3c4d`) also appears as an attribute name in Data Stream Analyzer, showing `0` when the node hasn't been triggered and `1` when it has. This lets you distinguish results when a flow has multiple Device action nodes.

#### Action execution behavior

**Device targeting**

* Actions are sent only to devices that provided data in the current trigger event
* This ensures commands reach only the specific devices involved in the condition
* Prevents unnecessary commands to unaffected devices in the fleet

**Sequential processing**

* Multiple actions within a node execute in configured order (top to bottom)
* Each action completes transmission before the next action begins
* Total execution time is typically within seconds of receiving the trigger

**Device validation**

* Individual devices process received commands according to their capabilities
* Supported commands execute immediately upon receipt
* Unsupported commands are received but ignored by the device
* Device safety mechanisms may prevent inappropriate commands (e.g., engine shutdown while moving)

#### Connection patterns

**With Logic nodes (recommended)**

When connected to Logic nodes, actions execute only for devices where the logical condition evaluated to true, providing precise conditional automation.

**Direct connections**

When connected directly to other node types (Data Source, Initiate Attribute), actions execute for all devices in the data stream each time data is received.

### Device compatibility

Action execution depends on individual device capabilities:

* Ensure your devices support the specific outputs or commands you're configuring
* Consult manufacturer documentation for supported command lists
* Test actions in a controlled environment before deploying to production flows
* For device compatibility information, refer to [Navixy integrated devices](https://www.navixy.com/devices/)

## Output endpoint node (`output_endpoint`)

This node defines where your data will be sent. It's the termination point for data flow paths.

{% openapi-schemas spec="iot-logic" schemas="NodeOutputEndpoint" grouped="true" %}
[OpenAPI iot-logic](../resources/api-reference/IoT_Logic.json)
{% endopenapi-schemas %}

#### Output types

The output endpoint node supports different destination types:

**Default output for sending data to Navixy**

```json
{
  "id": 3,
  "type": "output_endpoint",
  "data": {
    "title": "Your Title Here",
    "output_endpoint_type": "output_default"
  },
  "view": {
    "position": { "x": 250, "y": 50 }
  }
}
```

**MQTT output for sending data to to external systems**

```json
{
  "id": 4,
  "type": "output_endpoint",
  "data": {
    "title": "Your Title Here",
    "output_endpoint_type": "output_mqtt_client",
    "output_endpoint_id": 45678
  },
  "view": {
    "position": { "x": 250, "y": 150 }
  }
}
```

#### Key properties

| Property                    | Type    | Required      | Description                                                               |
| --------------------------- | ------- | ------------- | ------------------------------------------------------------------------- |
| `id`                        | integer | Yes           | Unique identifier within the flow                                         |
| `type`                      | string  | Yes           | Must be `"output_endpoint"`                                               |
| `data.title`                | string  | Yes           | Human-readable name for the node                                          |
| `data.output_endpoint_type` | string  | Yes           | Type of output destination (`"output_default"` or `"output_mqtt_client"`) |
| `data.output_endpoint_id`   | integer | For MQTT only | Reference to a previously created endpoint                                |

### Output endpoint types

| Type                 | Description                       | Use Case                              |
| -------------------- | --------------------------------- | ------------------------------------- |
| `output_default`     | Default output to Navixy platform | Sending processed data back to Navixy |
| `output_mqtt_client` | External MQTT broker connection   | Integrating with third-party systems  |

<details>

<summary>MQTT endpoint properties</summary>

| Property        | Type             | Required                  | Description                 | Example                           |
| --------------- | ---------------- | ------------------------- | --------------------------- | --------------------------------- |
| `protocol`      | string           | Yes                       | Protocol of messages        | `"NGP"` (Navixy Generic Protocol) |
| `domain`        | string           | Yes                       | MQTT broker domain/IP       | `"mqtt.example.com"`              |
| `port`          | integer          | Yes                       | MQTT port                   | `1883`                            |
| `client_id`     | string           | Yes                       | Client identifier           | `"navixy-client-1"`               |
| `qos`           | integer          | Yes                       | Quality of Service (0 or 1) | `1`                               |
| `topics`        | array of strings | Yes                       | Topic names                 | `["iot/data"]`                    |
| `version`       | string           | Yes                       | MQTT version                | `"5.0"` or `"3.1.1"`              |
| `use_ssl`       | boolean          | Yes                       | Whether to use SSL          | `true`                            |
| `mqtt_auth`     | boolean          | Yes                       | Whether auth is required    | `true`                            |
| `user_name`     | string           | Only if `mqtt_auth: true` | MQTT username               | `"mqtt_user"`                     |
| `user_password` | string           | Only if `mqtt_auth: true` | MQTT password               | `"mqtt_password"`                 |

**MQTT QoS levels**

| Level     | Description                                      | Use Case                                                           |
| --------- | ------------------------------------------------ | ------------------------------------------------------------------ |
| **QoS 0** | "At most once" delivery (fire and forget)        | High-volume, non-critical data where occasional loss is acceptable |
| **QoS 1** | "At least once" delivery (acknowledged delivery) | Important messages that must be delivered, can handle duplicates   |
| **QoS 2** | Not currently supported by the API               | -                                                                  |

**MQTT protocol versions**

| Version        | Description                          | Features                                                          |
| -------------- | ------------------------------------ | ----------------------------------------------------------------- |
| **MQTT 3.1.1** | Widely supported version             | Basic pub/sub functionality, broad broker compatibility           |
| **MQTT 5.0**   | Newer version with enhanced features | Message expiry, topic aliases, shared subscriptions, reason codes |

</details>

### Usage notes

* Every flow must have at least one output endpoint node to be functional
* The `output_default` type doesn't require a referenced endpoint (built-in)
* The `output_mqtt_client` type requires an `output_endpoint_id` referencing a previously created endpoint
* Multiple output nodes can be used to send the same data to different destinations
* Output nodes are "terminal" - they don't connect to any downstream nodes
