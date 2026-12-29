---
description: Write JEXL-based expressions in IoT Logic flows to transform raw device data, compute custom attributes, and route telemetry conditionally in logic nodes.
tags:
  - overview
---

# Expression language overview

## Introduction

The Navixy IoT Logic Expression Language enables real-time transformation of raw IoT device data into meaningful business metrics. Built on JEXL (Java Expression Language) with IoT-specific enhancements, it provides a familiar syntax for developers while offering specialized capabilities for telematics and sensor data processing.

The language operates within IoT Logic flows, where expressions power two critical functions: data transformation in Initiate Attribute nodes and conditional routing in Logic nodes. This separation allows you to build sophisticated data processing pipelines through composable, single-purpose expressions rather than complex scripts.

**Core capabilities:**

* **Mathematical transformations:** Unit conversions, statistical calculations, and formula-based metrics using standard arithmetic and mathematical operations.
* **Binary data processing:** Decode complex device protocols, parse BLE sensor data, extract bit-level status flags, and handle proprietary binary formats through specialized utility functions.
* **Conditional logic:** Route data based on real-time conditions using comparison operators, boolean logic, and pattern matching to create intelligent decision points.

For implementation details about using expressions within IoT Logic flows, see the [IoT Logic documentation](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic).

## Where expressions are used

Expressions operate in two specific contexts within IoT Logic flows:

#### Initiate Attribute nodes

Calculate new **attributes** from incoming device data. Each attribute definition includes an expression that transforms raw parameters into derived metrics. The calculated attributes become available to all downstream nodes in the flow.

Example attribute calculation that converts a temperature value from Celsius to Fahrenheit:

```javascript
temperature * 1.8 + 32
```

#### Logic nodes

Evaluate boolean conditions to determine data flow paths. The `condition` field contains an expression that evaluates to true or false, routing data through THEN or ELSE connections based on the result.

Example condition that creates a conditional branch for high-speed, low-fuel scenarios:

```javascript
position_speed > 80 && fuel_level < 20
```

For comprehensive details on node configuration and flow architecture, see the [Node documentation](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/nodes).

## Core concepts

### Attribute access

Within IoT Logic, Navixy Expression Language allows calculations on actual data attributes that come from data sources. There are two options to access the readings:

* **Current values:** Reference attributes by name directly in expressions. This provides clean, readable syntax for accessing real-time device data. [Short syntax](expression-syntax-reference.md#short-syntax-current-values) is supported in this case (e.g., `temperature` reads the same value as `value('temperature')`).
* **Historical values:** Access previous readings using the `value()` function with parameters for historical depth and validation mode. Navixy stores the 12 values that came before the current message, for trend analysis and change detection. Index 0 is the current message, and indexes 1 to 12 are the stored values. Navixy deletes the oldest stored value when it stores a new one, as described in [Time and data access functions](expression-syntax-reference.md#time-and-data-access-functions). [Full syntax](expression-syntax-reference.md#full-syntax-historical-and-advanced) is needed.

{% hint style="warning" %}
Attribute names in expressions must exactly match device-transmitted names. Names are lowercase, and a name with a capital letter fails the save. A misspelled lowercase name returns `null`, exactly like a name that the message doesn't include, and most operators that read that `null` then stop the whole formula. Nothing reports the misspelling, at save time or at runtime.
{% endhint %}

For complete syntax details, see [Expression syntax reference](expression-syntax-reference.md).

### Data types and null handling

The expression language handles numbers, strings, booleans, hexadecimal literals, and null values. Null represents missing or undefined data from devices.

{% hint style="info" %}
**Missing values:** An attribute name that the message doesn't include returns `null`. Equality (`==`, `!=`) and the containment operators (`=~`, `!~`) return a real `true` or `false` for it. The fallback operators `??` and `?:` replace it with another value. Arithmetic, comparison with `<` or `>`, the bitwise operators and `!` stop the evaluation, and the formula produces no value at all. The starts-with and ends-with operators give a different result when you read the attribute with `value()`. See [Null propagation](expression-syntax-reference.md#null-propagation).
{% endhint %}

For detailed type behavior and null handling rules, see [Data types](expression-syntax-reference.md#data-types-and-type-handling) in the Expression syntax reference.

### Binary data processing

Many IoT devices transmit data in compact binary formats to minimize bandwidth and power consumption. The expression language provides specialized `util:` namespace functions to decode these formats without external processing.

<details>

<summary><strong>Common use cases</strong></summary>

#### Extract sensor values from HEX-encoded data

This calculation uses 2 attributes of an Initiate Attribute node. The first one, `ble_voltage_mv`, extracts the value:

```javascript
util:hexToLong(ble_additional_data_1, 1, 0)
```

The second one, `ble_voltage_v`, converts it from millivolts to volts:

```javascript
ble_voltage_mv / 1000.0
```

**What this calculation does:** Extracts a 2-byte sensor value from BLE additional data in HEX format, reverses byte order for little-endian reading, and converts from millivolts to volts.

**Calculation example:** Device sends `ble_additional_data_1 = "AF0B2B"` → `ble_voltage_mv` is `2991`, and `ble_voltage_v` is `2.991` (volts)

**Formula breakdown:**

* `util:hexToLong` - Converts HEX string bytes to a Long integer
* `ble_additional_data_1` - Attribute containing HEX string from the device
* `1` - First byte position (starting from left, 0-indexed)
* `0` - Last byte position (reading right-to-left for little-endian byte swap)
* `/ 1000.0` - Division operation to convert millivolts to volts

The division needs its own attribute. When you save the flow, Navixy checks each formula with the number `1` in place of every attribute, and `util:hexToLong` returns `null` for a number. A formula that divides or compares the result of `util:hexToLong` directly fails the save. See [Calculating with a HEX conversion](expression-syntax-reference.md#calculating-with-a-hex-conversion).

#### Check device status flags at bit level

```javascript
util:checkBit(status_flags, 2)
```

**What this expression does:** Checks if a specific bit is set in a status byte, useful for reading boolean device states like door open/closed, engine on/off, or sensor active/inactive.

**Calculation example:** Device sends `status_flags = 4` (binary `0100`) → Result: `true` (bit 2 is set)

**Formula breakdown:**

* `util:checkBit` - Returns `true` if the specified bit is set (equals 1), `false` otherwise
* `status_flags` - Attribute containing the device status byte
* `2` - Bit position to check (0 = rightmost/LSB, counting from right to left)

#### Decode BCD-encoded identifiers

```javascript
util:fromBcd(raw_device_id)
```

**What this expression does:** Converts a Binary Coded Decimal (BCD) number to standard decimal format, commonly used for device IDs and timestamps in industrial protocols.

**Calculation example:** Device sends `raw_device_id = 0x1234` → Result: `1234`

**Formula breakdown:**

* `util:fromBcd` - Converts BCD-encoded number to decimal Long integer
* `raw_device_id` - Attribute containing the BCD-encoded identifier from the device

{% hint style="info" %}
In BCD format, each decimal digit (0-9) is represented by 4 bits. For example, BCD `0x1234` represents decimal `1234`.
{% endhint %}

#### Handle signed values from binary protocols

```javascript
util:signed(util:hexToLong(sensor_data, 0, 1), 2)
```

**What this expression does:** Extracts a 2-byte value from HEX data and interprets it as a signed integer, necessary when devices transmit negative values (like temperatures below zero) as unsigned integers.

**Calculation example:** Device sends `sensor_data = "FFFF"` → Result: `-1`

**Formula breakdown:**

* `util:signed` - Converts unsigned number to signed by interpreting the most significant bit as a sign bit
* `util:hexToLong(sensor_data, 0, 1)` - Inner function that extracts bytes 0-1 from HEX string
  * `sensor_data` - Attribute containing HEX string from the device
  * `0` - First byte position
  * `1` - Last byte position (big-endian byte order)
* `2` - Number of bytes to interpret as signed (2 bytes = 16-bit signed integer, range: -32768 to 32767)

</details>

The `util:` namespace includes functions for bit manipulation, byte extraction, format conversion (BCD), HEX string operations, and string padding.

For complete function reference, see [Bit-level operations](expression-syntax-reference.md#bit-level-operations) in the Expression syntax reference.

## Built-in functions

### Time functions

Access timing information for data processing and latency analysis:

* **Device generation time:** `genTime(attribute, index, validation)` returns when the device generated the value, in Unix milliseconds. Useful for detecting sensor delays or calculating time between events.
* **Server reception time:** `srvTime(attribute, index, validation)` returns when the server received the value, in Unix milliseconds. Useful for transmission latency analysis.
* **Time as text:** `dtFormat(timestamp)` returns a time in Unix milliseconds as ISO 8601 text in UTC. `dtFormat(event_time)` returns text such as `"2026-12-15T15:32:50.533Z"`.

The expression language has no function for the current time. `event_time` is the time of the message.

For function signatures and usage examples, see [Core functions](expression-syntax-reference.md#core-functions) in the Expression syntax reference.

### Data access functions

The `value()` function reads earlier values of an attribute. You choose how far back to read, up to 12 previous readings, and whether to skip readings without a value.

{% hint style="danger" %}
With `'valid'`, an index from 1 counts only the readings that have a value, so the value can belong to an earlier reading. Index 0 is always the current message. Consider it carefully when building expressions.
{% endhint %}

For parameter details and historical data access patterns, see [Full syntax](expression-syntax-reference.md#full-syntax-historical-and-advanced) in the Expression syntax reference.

### Bit-level functions

The `util:` namespace provides functions for binary data processing, bit manipulation, format conversion, and string operations. These handle device protocols and binary data formats common in telematics applications.

For complete utility function catalog, see [Bit-level operations](expression-syntax-reference.md#bit-level-operations) in the Expression syntax reference.

## Operators and expressions

The expression language is based on [JEXL ](https://commons.apache.org/proper/commons-jexl/reference/syntax.html)and supports standard arithmetic, comparison, logical, and conditional operators. Expressions can combine multiple operations with explicit precedence control using parentheses.

Example combining operators:

```javascript
(position_speed > 80 && fuel_level < 20) || maintenance_due
```

Function calls can be nested, so that one function reads the result of another:

```javascript
util:signed(util:hexToLong("FF7A"), 2)
```

Method calls with a dot, such as `status.toString()`, aren't supported.

For complete operator reference and precedence rules, see [Operators](expression-syntax-reference.md#operators) in the Expression syntax reference.

#### Common expression patterns

Unit conversion:

```javascript
temperature * 1.8 + 32
```

Threshold detection:

```javascript
position_speed > 80 && fuel_level < 20
```

Trend analysis:

```javascript
temperature - value('temperature', 1, 'valid') > 5
```

Status flag extraction:

```javascript
util:checkBit(device_status, 3)
```

## Integration and results

Expression results integrate with the Navixy platform through multiple channels:

[**Data Stream Analyzer**](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/monitoring)**:** Monitor expression results in real-time. View calculated attributes, historical values, and expression evaluation results for debugging and validation.

[**Output Endpoint**](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/nodes/output-endpoint)**:** Send calculated attributes to the Navixy platform, which stores them with the readings of the device. Tracking shows them like any other attribute.

[**Third-party integration**](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/nodes/webhook)**:** Send a request to another system with a Webhook node, with calculated attributes in its body.

### Additional resources

* [Expression syntax reference](expression-syntax-reference.md)
* [Formula error reference](formula-errors.md)
* [Expressions](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/expressions) in the IoT Logic chapter
* [IoT Logic user guide](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic)
