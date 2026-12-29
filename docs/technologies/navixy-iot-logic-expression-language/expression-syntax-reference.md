---
description: "Full syntax reference for the IoT Logic Expression Language: literals, operators, attribute access, built-in functions, data types, and null handling rules."
tags:
  - reference
---

# Expression syntax reference

This reference documents the complete syntax of the Navixy IoT Logic Expression Language, including literals, operators, functions, and data types. For conceptual information about how expressions work within IoT Logic, see the [Expression language overview](overview.md).

## Basic syntax elements

The expression language uses JEXL (Java Expression Language) as its foundation, with IoT-specific enhancements for device data processing.

### Literals

| Literal Type            | Syntax                                                | Example                                 |
| ----------------------- | ----------------------------------------------------- | --------------------------------------- |
| Integer                 | Digits 0-9                                            | `42`                                    |
| Float                   | Digits with decimal point, optional `f` or `F` suffix | `3.14`, `42.0f`                         |
| Long                    | Digits with `l` or `L` suffix                         | `42L`                                   |
| Double                  | Digits with decimal point and `d` or `D` suffix       | `42.0d`                                 |
| Hexadecimal             | `0x` or `0X` prefix, then hex digits                  | `0xFF`, `0x1A2B`                        |
| Octal                   | `0` prefix, then octal digits                         | `010`                                   |
| Scientific notation     | Standard scientific notation with `e` or `E`          | `1.5e-10`                               |
| String (double quotes)  | Text enclosed in double quotes                        | `"Hello world"`                         |
| String (single quotes)  | Text enclosed in single quotes                        | `'Hello world'`                         |
| String escape sequences | Backslash escape character                            | `"Line 1\nLine 2"`, `"Quote: \"text\""` |
| Boolean                 | Keywords `true` or `false`                            | `true`, `false`                         |
| Null                    | Keyword `null`                                        | `null`                                  |

#### Identifiers and attribute names

Attribute names must exactly match names from device telemetry. To make sure you use correct names, you can:

* Insert them with the [attribute button](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/expressions/attributes) of the expression field
* Lookup attribute names in [Data Stream Analyzer](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/monitoring)

## Attribute access

### Short syntax (current values)

Direct attribute references provide the simplest way to access current device data in expressions. This syntax reads the current message without calling `value()`.

**Use for:** Simple calculations with current data

**Syntax:** `attribute_name`

**How it works:** Short syntax reads the value of the attribute in the current message, the same value as `value('temperature')`:

* `temperature` reads the current message, like index `0`
* When the message doesn't have the attribute, the result is `null`
* A few operators treat a missing value differently in the 2 forms. See [Attribute name versus value()](#attribute-name-versus-value)

**Examples:**

| Expression                  | Purpose            |
| --------------------------- | ------------------ |
| `temperature * 1.8 + 32`    | Unit conversion    |
| `position_speed > 80`                | Threshold check    |
| `fuel_level + reserve_tank` | Combine attributes |

### Full syntax (historical and advanced)

The explicit `value()` function unlocks historical data access and precise control over null handling. This syntax is essential for trend analysis, change detection, and any calculation requiring data from previous readings.

**Use for:** Historical data access, trend analysis, null handling control

**Function:** `value(attribute_name, index, validation)`

**How it works:** Full syntax explicitly defines all parameters of the `value()` function, enabling access to historical data and control over null handling.

| Parameter        | Values               | Description                                 |
| ---------------- | -------------------- | ------------------------------------------- |
| `attribute_name` | String               | Attribute name from device                  |
| `index`          | 0-12                 | 0=current, 1=previous, 12=oldest            |
| `validation`     | `'all'` \| `'valid'` | `'all'`=count every message, `'valid'`=count only the messages that have the attribute (from index 1) |

`index` and `validation` are optional. `value('position_speed')` is the same as `value('position_speed', 0, 'all')`, and `value('position_speed', 1)` is the same as `value('position_speed', 1, 'all')`. `value('position_speed', 'valid')` is the same as `value('position_speed', 0, 'valid')`.

#### **Parameter behavior explained:**

Given history: `[25.5, null, 24.8, null, 23.2]` (index 0 to 4)

<table><thead><tr><th>Expression</th><th width="87.18182373046875">Index</th><th width="118.6363525390625">Validation</th><th width="91.81817626953125">Result</th><th>Explanation</th></tr></thead><tbody><tr><td><code>value('temp', 1, 'all')</code></td><td>1</td><td>Include nulls</td><td><code>null</code></td><td>Returns value at exact index 1, which is null</td></tr><tr><td><code>value('temp', 1, 'valid')</code></td><td>1</td><td>Skip nulls</td><td><code>24.8</code></td><td>Skips null at index 1, returns first valid value</td></tr><tr><td><code>value('temp', 2, 'all')</code></td><td>2</td><td>Include nulls</td><td><code>24.8</code></td><td>Returns value at exact index 2</td></tr><tr><td><code>value('temp', 2, 'valid')</code></td><td>2</td><td>Skip nulls</td><td><code>23.2</code></td><td>Skips nulls at indices 1 and 3, returns second valid value</td></tr></tbody></table>

#### **When to use each validation mode:**

* `'all'` - For time-based analysis where null indicates missing data at specific time.
* `'valid'` - For trend analysis where you need actual values regardless of gaps. \
  **Important:** From index 1, it counts only the readings that have a value, so the value can belong to an earlier reading than you expect. Index 0 is always the current message: `value('pressure', 0, 'valid')` is `null` when the current message has no `pressure`. `'valid'` also skips the values of a message that arrived out of order (see [Late messages](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/expressions/history#late-messages)). A value cleared with `util:clear()` still counts, and reads as `null`.

#### **Formula examples:**

{% hint style="info" %}
Note that the examples in the table below showcase also a mix of short and full syntaxes used in the same formulas.
{% endhint %}

<table><thead><tr><th width="134.45458984375">Use case</th><th width="327.72723388671875">Formula</th><th>Calculation</th></tr></thead><tbody><tr><td>Detect temperature change</td><td><code>temperature - value('temperature', 1, 'all')</code></td><td>Difference between current and previous reading. No value if the previous message doesn't have the attribute</td></tr><tr><td>Speed change</td><td><code>position_speed - value('position_speed', 1, 'valid')</code></td><td>Difference between current and last valid reading, ignoring gaps</td></tr><tr><td>Detect gradual trends</td><td><code>(temp - value('temp', 2, 'valid')) / 2.0</code></td><td>Average change per reading over last 2 valid readings</td></tr><tr><td>Sustained speeding alert</td><td><code>position_speed > 80 &#x26;&#x26; value('position_speed', 1, 'valid') > 80</code></td><td>True if current AND previous valid reading both exceed 80</td></tr><tr><td>Smooth sensor fluctuations</td><td><code>(value('pressure', 0, 'valid') + value('pressure', 1, 'valid') + value('pressure', 2, 'valid')) / 3.0</code></td><td>Average of the current reading and the 2 previous valid readings. No value if the current message doesn't have <code>pressure</code></td></tr></tbody></table>

## Operators

### Arithmetic operators

| Operator | Operation           | Example             |
| -------- | ------------------- | ------------------- |
| `+`      | Addition            | `temperature + 10`  |
| `-`      | Subtraction         | `fuel_level - 5`    |
| `*`      | Multiplication      | `temperature * 1.8` |
| `/`      | Division            | `distance / time`   |
| `%`      | Modulus (remainder) | `value % 100`       |

`div` and `mod` are word forms of `/` and `%`: `7 div 2` is `3`, and `7 mod 2` is `1`.

### Comparison operators

| Operator | Comparison            | Example            |
| -------- | --------------------- | ------------------ |
| `==`     | Equal                 | `position_speed == 80`      |
| `!=`     | Not equal             | `status != 0`      |
| `<`      | Less than             | `temperature < 0`  |
| `<=`     | Less than or equal    | `fuel_level <= 10` |
| `>`      | Greater than          | `position_speed > 80`       |
| `>=`     | Greater than or equal | `voltage >= 12.0`  |

### Logical operators

| Operator | Alternative | Operation   | Example                      |
| -------- | ----------- | ----------- | ---------------------------- |
| `&&`     | `and`       | Logical AND | `position_speed > 80 && engine_on`    |
| `\|\|`   | `or`        | Logical OR  | `temp < 0 \|\| pressure_low` |
| `!`      | `not`       | Logical NOT | `!door_closed`               |

The word forms `eq`, `ne`, `lt`, `gt`, `le`, and `ge` aren't supported. Use `==`, `!=`, `<`, `>`, `<=`, and `>=`.

### Bitwise operators

| Operator | Operation | Example | Result |
| --- | --- | --- | --- |
| `&` | Bitwise AND | `6 & 3` | `2` |
| `\|` | Bitwise OR | `6 \| 3` | `7` |
| `^` | Bitwise XOR | `6 ^ 3` | `5` |
| `~` | Bitwise NOT | `~0` | `-1` |
| `<<` | Shift left | `1 << 4` | `16` |
| `>>` | Shift right | `256 >> 4` | `16` |


### Pattern matching operators

<table><thead><tr><th width="138.54547119140625">Operator</th><th>Description</th></tr></thead><tbody><tr><td><code>=~</code></td><td>Checks if the value of the left operand is in the set of the right operand. For strings, checks for regex pattern match</td></tr><tr><td><code>!~</code></td><td>Checks if the value of the left operand is not in the set of the right operand. For strings, checks for regex pattern mismatch</td></tr><tr><td><code>=^</code></td><td>Checks that the left string operand starts with the right string operand</td></tr><tr><td><code>!^</code></td><td>Checks that the left string operand doesn't start with the right string operand</td></tr><tr><td><code>=$</code></td><td>Checks that the left string operand ends with the right string operand</td></tr><tr><td><code>!$</code></td><td>Checks that the left string operand doesn't end with the right string operand</td></tr></tbody></table>

### Ternary conditional

**Syntax:** `condition ? value_if_true : value_if_false`

**Example:** `position_speed > 80 ? "Speeding" : "Normal"`

### Fallback values

| Operator | Returns the right operand when the left operand is | Example | Result when the value is missing |
| --- | --- | --- | --- |
| `??` | `null` | `position_speed ?? 0` | `0` |
| `?:` | `null`, `false`, `0`, empty text, or the text `'false'` | `position_speed ?: 0` | `0` |

With `?:`, a real `0` or `false` is replaced too: `0 ?: 7` returns `7`. Use `??` when `0` and `false` are valid values.

### Operator precedence

Operators are evaluated in order from highest to lowest precedence:

| Precedence  | Operators                            | Description                       |
| ----------- | ------------------------------------ | --------------------------------- |
| 1 (highest) | `( )`                                | Parentheses                       |
| 2           | `!`, `not`, `-` (unary), `~`         | Unary operators                   |
| 3           | `*`, `/`, `%`, `div`, `mod`          | Multiplication, division, modulus |
| 4           | `+`, `-`                             | Addition, subtraction             |
| 5           | `<<`, `>>`                           | Shift                             |
| 6           | `<`, `<=`, `>`, `>=`, `=~`, `!~`, `=^`, `!^`, `=$`, `!$` | Comparison and matching |
| 7           | `==`, `!=`                           | Equality                          |
| 8           | `&`                                  | Bitwise AND                       |
| 9           | `^`                                  | Bitwise XOR                       |
| 10          | `\|`                                 | Bitwise OR                        |
| 11          | `&&`, `and`                          | Logical AND                       |
| 12          | `\|\|`, `or`                         | Logical OR                        |
| 13 (lowest) | `? :`, `??`, `?:`                    | Ternary conditional and fallback  |

The bitwise operators `&`, `^`, and `|` come after `==`, so `status & 4 == 4` means `status & (4 == 4)`. Write `(status & 4) == 4`.

{% hint style="info" %}
Use parentheses to override precedence or clarify complex expressions.
{% endhint %}

## Core functions

### Time and data access functions

| Function | Parameters | Description |
| --- | --- | --- |
| `value(attribute_name, index, validation)` | <p><code>attribute_name</code> (String)</p><p><code>index</code> (Integer, 0-12, optional)</p><p><code>validation</code> (String: <code>'all'</code> or <code>'valid'</code>, optional)</p> | Attribute value at the specified historical position |
| `genTime(attribute_name, index, validation)` | The same as `value()` | Device-side generation time of the attribute value, in Unix milliseconds. `null` when the message at that position doesn't have the attribute |
| `srvTime(attribute_name, index, validation)` | The same as `value()` | Server-side reception time of the attribute value, in Unix milliseconds. `null` when the message at that position doesn't have the attribute |
| `dtFormat(timestamp)` | `timestamp` (Long): Unix milliseconds | The time as ISO 8601 text in UTC, such as `"2026-12-15T15:32:50.533Z"`. `null` when `timestamp` is `null` |

{% hint style="warning" %}
Navixy stores the 12 values that came before the current message. Index 0 is the current message, and indexes 1 to 12 are the stored values, so 12 is the oldest. Every function that accepts an index checks it: `value()`, `genTime()`, `srvTime()`, `inGeofence()`, and `geofenceName()`. An index outside 0 to 12 fails the save with `History index 13 is out of range 0..12`, if the check at save time reaches that call. See [When a saved formula fails on a message](formula-errors.md#when-a-saved-formula-fails-on-a-message). See [Invalid value() arguments](formula-errors.md#invalid-value-arguments).
{% endhint %}

{% hint style="info" %}
Navixy keeps the newest stored values and deletes the oldest when a new one is stored. With `'valid'`, the indexes count the attribute's own values. With `'all'`, they count the messages of the device, so a message without the attribute takes an index too. Nothing else removes the stored values, so a device that reports again after a long silence still has its earlier values.
{% endhint %}

**Usage examples:**

<table><thead><tr><th width="268.54541015625">Use case</th><th>Expression</th></tr></thead><tbody><tr><td>Time since the previous reading</td><td><code>genTime('temperature', 0, 'all') - genTime('temperature', 1, 'valid')</code></td></tr><tr><td>Message time as text</td><td><code>dtFormat(event_time)</code></td></tr><tr><td>Transmission delay</td><td><code>srvTime('temperature', 0, 'all') - genTime('temperature', 0, 'all')</code></td></tr><tr><td>Time offset</td><td><code>genTime('temperature', 0, 'valid') + 120000</code></td></tr></tbody></table>

The expression language has no function for the current time. To work with time, use the time of the message: `event_time` or `genTime()`.

### Message details

These names read details of the message:

| Name | Value |
| --- | --- |
| `event_time` | The time of the message, in Unix milliseconds |
| `device_id` | The ID of the device that sent the message, as text |
| `iot_out_of_order` | `true` when the message is older than a message that IoT Logic already processed from the same device, `false` otherwise. See [Late messages](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/expressions/history#late-messages) |

The position of the device is in 12 names that start with `position_`, such as `position_latitude` and `position_speed`. They behave like any other attribute. See [Attributes](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/expressions/attributes) in the IoT Logic chapter for the list.

### Geo object functions

| Function | Result |
| --- | --- |
| `inGeofence(id, index, validation)` | `true` when the position is inside the geo object. `index` and `validation` work as in `value()` and are optional |
| `enterGeofence(id)` | `true` when the message's position is inside and the previous position wasn't |
| `leaveGeofence(id)` | `true` when the previous position was inside and the message's position isn't |
| `geofenceName(index, validation)` | The name of the geo object that contains the position. When several do, the first by name. Empty text when none does. Both arguments are optional |

All 4 functions return `null` when the message has no position. The ID is text in quotes, such as `inGeofence('01a24c5e-1f20-8000-8001-47454f420001')`. When you add or change a formula, the save checks each ID written in it. It refuses an ID of a geo object that isn't in the workspace or that you can't read, and it always refuses a number. An ID built from an attribute or from joined text isn't checked, and returns `null` when no geo object has it. See [Geo object functions](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/expressions/geo-object-functions) in the IoT Logic chapter.

### Bit-level operations

The `util:` namespace provides specialized functions for binary data processing, data format conversions, and string operations.

#### Bit-level functions

<table><thead><tr><th>Function</th><th>Parameters</th><th width="120.636474609375">Result type</th><th>Description</th></tr></thead><tbody><tr><td><code>util:signed(n, bytesAmount)</code></td><td><p><code>n</code> (Number): unsigned number</p><p><code>bytesAmount</code> (int): bytes, 1 to 8</p></td><td>Long</td><td><p>Converts an unsigned integer of <code>bytesAmount</code> bytes to a signed two's-complement value. <code>null</code> for another byte count or a decimal number, even a whole one such as <code>4.0</code>.</p><p><strong>Note</strong>: It does not convert signed to unsigned.</p></td></tr><tr><td><code>util:checkBit(n, bitIndex)</code></td><td><p><code>n</code> (Number): number to check</p><p><code>bitIndex</code> (int): bit position, 0 to 63 (0=LSB)</p></td><td>Boolean</td><td>Check if bit is set (true) or not (false). <code>null</code> when <code>bitIndex</code> is outside 0 to 63</td></tr><tr><td><code>util:bit(n, bitIndex)</code></td><td><p><code>n</code> (Number): number to check</p><p><code>bitIndex</code> (int): bit position, 0 to 63 (0=LSB)</p></td><td>Integer</td><td>Get bit value (1 or 0). <code>null</code> when <code>bitIndex</code> is outside 0 to 63</td></tr><tr><td><code>util:bits(n, firstBitIndex, lastBitIndexInclusive)</code></td><td><p><code>n</code> (Number): source number</p><p><code>firstBitIndex</code> (int): start position</p><p><code>lastBitIndexInclusive</code> (int): end position</p></td><td>Long</td><td>Extract bit range; reverse if <code>lastBitIndexInclusive</code> &#x3C; <code>firstBitIndex</code>. Returns <code>null</code> if indexes are out of bounds.</td></tr><tr><td><code>util:bytes(n, firstByteIndex, lastByteIndexInclusive)</code></td><td><p><code>n</code> (Number): source number</p><p><code>firstByteIndex</code> (int): start position, 0 to 7 (0=least significant byte)</p><p><code>lastByteIndexInclusive</code> (int): end position, 0 to 7</p></td><td>Long</td><td>Extract byte range; byte swap if <code>lastByteIndexInclusive</code> &#x3C; <code>firstByteIndex</code>. Returns <code>null</code> if indexes are out of bounds.</td></tr></tbody></table>

**Examples:**

<table><thead><tr><th width="270.81817626953125">Expression</th><th width="109">Result</th><th>Use case</th></tr></thead><tbody><tr><td><code>util:signed(65535, 2)</code></td><td><code>-1</code></td><td>Convert 0xFFFF to signed 16-bit</td></tr><tr><td><code>util:checkBit(4, 2)</code></td><td><code>true</code></td><td>Check status flag bit</td></tr><tr><td><code>util:bits(1321678, 0, 3)</code></td><td><code>14</code></td><td>Extract 4-bit sensor value</td></tr><tr><td><code>util:bytes(11189196, 1, 0)</code></td><td><code>52411</code></td><td>Little-endian byte swap</td></tr></tbody></table>

#### HEX string operations

Binary data is processed as HEX strings (uppercase) for readability and protocol compatibility.

<table><thead><tr><th>Function</th><th>Parameters</th><th width="120.63641357421875">Result type</th><th>Description</th></tr></thead><tbody><tr><td><code>util:hex(n)</code></td><td><code>n</code> (Number): value to convert</td><td>String</td><td>Convert a whole number to an uppercase HEX string, with no leading zeros. A negative number keeps its minus sign: <code>util:hex(-1)</code> is <code>"-1"</code>. A byte array (the value of an attribute that the device sends as raw bytes) is converted byte by byte. <code>null</code> for a decimal number, even a whole one such as <code>4.0</code></td></tr><tr><td><code>util:hex(n, bytesAmount)</code></td><td><code>n</code> (Number): value to convert<code>bytesAmount</code> (int): byte length</td><td>String</td><td>Convert a whole number to fixed-length HEX (bytesAmount * 2 chars, bytesAmount 1 to 8). A shorter result is padded with zeros on the left. A longer result keeps its last characters: <code>util:hex(4660, 1)</code> is <code>"34"</code>. A negative number keeps its minus sign: <code>util:hex(-1, 4)</code> is <code>"000000-1"</code>. <code>null</code> for a decimal number</td></tr><tr><td><code>util:hexToLong(s)</code></td><td><code>s</code> (String): HEX string</td><td>Long</td><td>Convert HEX string to Long; <code>null</code> if the value isn't text or isn't HEX. See <a href="#calculating-with-a-hex-conversion">Calculating with a HEX conversion</a></td></tr><tr><td><code>util:hexToLong(s, firstByteIndex, lastByteIndexInclusive)</code></td><td><p> </p><ul><li><code>s</code> (String): HEX string</li><li><code>firstByteIndex</code> (int): start byte (0=left). <br>Byte 0 is the leftmost (most-significant) byte of the HEX string.</li><li><code>lastByteIndexInclusive</code> (int): end byte</li></ul></td><td>Long</td><td>Extract bytes from HEX string to Long; reverse if <code>lastByteIndexInclusive</code> &#x3C; <code>firstByteIndex</code>; <code>null</code> if invalid</td></tr></tbody></table>

**Examples:**

| Expression                       | Result           | Use case                   |
| -------------------------------- | ---------------- | -------------------------- |
| `util:hex(127)`                  | `"7F"`           | Variable length conversion |
| `util:hex(127, 6)`               | `"00000000007F"` | Fixed-width formatting     |
| `util:hexToLong("FF")`           | `255`            | Parse HEX value            |
| `util:hexToLong("AABBCC", 1, 0)` | `48042`          | Little-endian parsing      |

#### Calculating with a HEX conversion

When you save a flow, Navixy tests every formula with the number `1` in place of each attribute. `util:hexToLong` returns `null` for a number, so the save refuses a formula that calculates with its result or compares it with `<`, `<=`, `>`, or `>=` directly. `==` and `!=` accept `null`, so they save:

```
util:hexToLong(ble_additional_data_1, 1, 0) / 1000.0
```

The save fails with `/ error caused by null operand`. Convert the value in one attribute, and calculate with it in the next one. For example, `ble_voltage_mv`:

```
util:hexToLong(ble_additional_data_1, 1, 0)
```

Then `ble_voltage_v`, in a later position of the same node or in a later node:

```
ble_voltage_mv / 1000.0
```

A function call around the conversion saves, because a `util:` function accepts `null`: `util:signed(util:hexToLong(sensor_data, 0, 1), 2)` saves.

### Other functions

| Function | Result | Description |
| --- | --- | --- |
| `util:clear()` | Empty value | Gives the attribute an empty value instead of a number or text, such as `position_speed > 200 ? util:clear() : position_speed` |
| `empty(x)` | Boolean | `true` for `null`, empty text, or `0`. It doesn't stop the formula on a missing value, but it can't tell a missing value from a real `0` |
| `size(x)` | Integer | The length of a text value: `size('abc')` is `3`. `0` for `null` |

### Math functions

The `math:` prefix calls a static method of Java's [`Math` class](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Math.html). The most useful ones:

| Function | Result | Example |
| --- | --- | --- |
| `math:abs(x)` | The value without its sign | `math:abs(-3)` is `3` |
| `math:round(x)` | The nearest whole number | `math:round(2.5)` is `3` |
| `math:floor(x)`, `math:ceil(x)` | The whole number below or above, as a decimal | `math:floor(2.7)` is `2.0` |
| `math:min(a, b)`, `math:max(a, b)` | The smaller or the larger value | `math:max(1, 2)` is `2` |
| `math:sqrt(x)` | The square root, as a decimal | `math:sqrt(16)` is `4.0` |
| `math:pow(a, b)` | `a` to the power `b`, as a decimal | `math:pow(2, 10)` is `1024.0` |

`math:floor`, `math:ceil`, `math:sqrt` and `math:pow` return decimals. The bit and HEX functions of `util:` return `null` for a decimal, so use `math:round` before them. A `math:` function stops the formula when an argument is `null`.

### Data format conversions

<table><thead><tr><th>Function</th><th>Parameters</th><th width="120.636474609375">Result type</th><th>Description</th></tr></thead><tbody><tr><td><code>util:fromBcd(o)</code></td><td><code>o</code> (Object): BCD number</td><td>Long</td><td>Convert BCD to decimal; <code>null</code> if invalid BCD</td></tr><tr><td><code>util:toBcd(o)</code></td><td><code>o</code> (Object): decimal (0 to 9999999999999999)</td><td>Long</td><td>Convert decimal to BCD; <code>null</code> if out of range</td></tr><tr><td><code>util:text(o)</code></td><td><code>o</code> (Object): byte array</td><td>String</td><td>Convert a byte array to text (UTF-8); <code>null</code> for any other value</td></tr></tbody></table>

**Examples:**

| Expression                 | Result          | Use case                |
| -------------------------- | --------------- | ----------------------- |
| `util:fromBcd(0x1234)`     | `1234`          | Decode BCD device ID    |
| `util:toBcd(1234)`         | `0x1234` (4660) | Encode for BCD protocol |

### String padding functions

<table><thead><tr><th>Function</th><th>Parameters</th><th width="120.63641357421875">Result type</th><th>Description</th></tr></thead><tbody><tr><td><code>util:leftPad(o, length)</code></td><td><p><code>o</code> (Object): value</p><p><code>length</code> (int): target length</p></td><td>String</td><td>Pad left with "0" to length; <code>null</code> if input null or <code>length</code> is outside 0 to 480. A longer value isn't shortened</td></tr><tr><td><code>util:leftPad(o, length, padStr)</code></td><td><p><code>o</code> (Object): value</p><p><code>length</code> (int): target length</p><p><code>padStr</code> (String): padding</p></td><td>String</td><td>Pad left with custom string; <code>null</code> if input null or <code>length</code> is outside 0 to 480. Write <code>padStr</code> as text in the formula: see <a href="formula-errors.md#errors-caused-by-the-check-itself">Errors caused by the check itself</a></td></tr><tr><td><code>util:rightPad(o, length)</code></td><td><p><code>o</code> (Object): value</p><p><code>length</code> (int): target length</p></td><td>String</td><td>Pad right with "0" to length; <code>null</code> if input null or <code>length</code> is outside 0 to 480. A longer value isn't shortened</td></tr><tr><td><code>util:rightPad(o, length, padStr)</code></td><td><p><code>o</code> (Object): value</p><p><code>length</code> (int): target length</p><p><code>padStr</code> (String): padding</p></td><td>String</td><td>Pad right with custom string; <code>null</code> if input null or <code>length</code> is outside 0 to 480. Write <code>padStr</code> as text in the formula: see <a href="formula-errors.md#errors-caused-by-the-check-itself">Errors caused by the check itself</a></td></tr></tbody></table>

**Examples:**

| Expression                | Result    |
| ------------------------- | --------- |
| `util:leftPad(123, 5)`    | `"00123"` |
| `util:leftPad(7, 3, "*")` | `"**7"`   |
| `util:rightPad(123, 5)`   | `"12300"` |

### String join functions

Use these functions to combine multiple attribute values into a single string. They are particularly useful when consolidating readings from indexed device attributes, such as BLE sensor slots, where only some values may be present.

<table><thead><tr><th>Function</th><th>Parameters</th><th width="122">Result type</th><th>Description</th></tr></thead><tbody><tr><td><code>util:join(separator, arguments...)</code></td><td><code>separator</code> (String): delimiter<br><code>arguments</code> (Object...): values to join</td><td>String</td><td>Joins all arguments into a single string using the given separator. Null arguments are treated as empty strings</td></tr><tr><td><code>util:joinNonNull(separator, arguments...)</code></td><td><code>separator</code> (String): delimiter<br><code>arguments</code> (Object...): values to join</td><td>String</td><td>Joins non-null arguments into a single string using the given separator. Null arguments are skipped; returns empty string if all arguments are null</td></tr></tbody></table>

**Examples:**

<table><thead><tr><th width="271">Expression</th><th>Result</th><th>Use case</th></tr></thead><tbody><tr><td><code>util:join(', ', 'a', null, 'b')</code></td><td><code>"a, , b"</code></td><td>Preserve empty positions</td></tr><tr><td><code>util:joinNonNull(', ', 'a', null, 'b')</code></td><td><code>"a, b"</code></td><td>Skip absent values</td></tr><tr><td><code>util:joinNonNull(', ', ble_name_1, ble_name_2, ble_name_3)</code></td><td><code>"Sensor A, Sensor B"</code> (if <code>ble_name_3</code> is null)</td><td>Collect active BLE sensor names</td></tr></tbody></table>

## Data types and type handling

### Supported data types

| Data Type  | Description                             | Examples             |
| ---------- | --------------------------------------- | -------------------- |
| Integer    | Whole numbers                           | `42`, `-100`, `0xFF` |
| Long       | Large integers with `L` suffix          | `42L`, `9999999999L` |
| Float      | Floating-point with `f` suffix          | `42.0f`              |
| Double     | Double-precision floating-point         | `3.14`, `42.0d`      |
| String     | Text enclosed in quotes                 | `"text"`, `'text'`   |
| Boolean    | True or false values                    | `true`, `false`      |
| HEX String | Uppercase hexadecimal representation    | `"FF"`, `"1A2B"`     |
| Null       | Absence of value                        | `null`               |

A formula's result is stored only when it's `true` or `false`, a number, or text. A formula whose result is `null`, a list, or a big number leaves the attribute without a value. A big number is a literal with the `H` suffix, such as `42H`, or the `B` suffix, such as `3.0B`.

Division of 2 whole numbers returns a whole number: `7 / 2` is `3`. Write one of the numbers as a decimal for a decimal result: `7 / 2.0` is `3.5`. Text and numbers mix: `'5' * 2` is `10` and `'1' == 1` is `true`, but `+` joins text, so `'5' + 1` is `"51"`.

### Null propagation

**Rule:** An attribute name that the message doesn't include resolves to `null` rather than failing. Each operator then decides what to do with that `null`:

* Equality (`==`, `!=`), the containment operators (`=~`, `!~`), `empty()` and `size()` accept a `null` operand and return a real result, on either side and in either syntax.
* The starts-with and ends-with operators (`=^`, `!^`, `=$`, `!$`) depend on how the `null` reached them. See [Attribute name versus value()](#attribute-name-versus-value).
* Every other operator rejects it in both syntaxes: arithmetic (`+`, `-`, `*`, `/`, `%`), the bitwise operators (`&`, `|`, `^`), the relational operators (`<`, `<=`, `>`, `>=`), and `!`. The engine's null check runs before the arithmetic method, so it stops the evaluation instead of choosing a result.
* `&&` and `||` read their operands from left to right and stop as soon as one operand decides the answer. A `null` that they never read has no effect. A `null` that they do read stops the evaluation, on either side.
* A `math:` function that receives a `null` argument stops the evaluation, because `java.lang.Math` has no overload that accepts `null`. The first argument of a `util:` function accepts any value, and the function returns `null` instead, so the operator that reads that `null` decides what happens next. A `null` in a number argument, such as the length of `util:leftPad`, stops the formula, because no function matches.

An operator that stops the evaluation stops the **whole formula**, not just the failing term. IoT Logic contains the failure, and the formula produces no value at all. No value isn't the same as `false`. `(temperature + 10) > 30` produces nothing when `temperature` is missing, and an IF/THEN Logic node with that condition takes the `ELSE` path without storing a result. For what happens next, see [When a saved formula fails on a message](formula-errors.md#when-a-saved-formula-fails-on-a-message).

In this table, "no value" means that the evaluation stopped: the attribute has no value for that message, and a `logic` node condition routes to `else`.

| Expression | Result | Notes |
| --- | --- | --- |
| `null == null` | `true` | Equality accepts a `null` operand |
| `null != 5` | `true` | A real result, not an empty one |
| `null =~ '.*'` | `false` | Containment accepts a `null` operand |
| `null =~ ['x','y']` | `false` | The same for a list on the right |
| `null !~ 'AB'` | `true` | The negated form of the same operator |
| `attr =^ 'AB'` | no value | Starts-with on an attribute referenced by name, and the same for `!^`, `=$`, `!$` |
| `value('attr',0,'all') =^ 'AB'` | `false` | The same operator on a `null` returned by a method |
| `value('attr',0,'all') !^ 'AB'` | `true` | The negated form of the same call |
| `null + 5` | no value | Arithmetic rejects a `null` operand |
| `temperature + 10` | no value | The same, when the message doesn't include `temperature` |
| `null > 0` | no value | Relational operators reject a `null` operand. The result is not `false` |
| `null & 1` | no value | Bitwise operators reject a `null` operand |
| `!door_closed` | no value | `!` rejects a `null` operand. A missing flag doesn't become `true` |
| `false && null` | `false` | `&&` stops at the first `false` and never reads the right operand |
| `true && null` | no value | `&&` reads the right operand and rejects the `null` |
| `null && true` | no value | `&&` rejects the `null` that it reads first |
| `true || null` | `true` | `||` stops at the first `true` and never reads the right operand |
| `false || null` | no value | `||` reads the right operand and rejects the `null` |
| `null || true` | no value | `||` rejects the `null` that it reads first |
| `(temperature + 10) > 30` | no value | The whole formula stops, so the result is not `false` either |
| `math:round(temperature)` | no value | A `math:` function stops on a `null` argument |
| `util:hex(temperature)` | `null` | A `util:` function returns `null` instead. Stored as an attribute, `null` means no value |

{% hint style="warning" %}
The `JexlArithmetic` methods in [Apache Commons JEXL](https://commons.apache.org/proper/commons-jexl/reference/syntax.html) return `false` for a `null` operand in `lessThan`, `greaterThan`, `lessThanOrEqual`, and `greaterThanOrEqual`. Those methods are not what you observe, because the engine's null check runs first and stops the evaluation. What reaches the data is an attribute with no value, never `false`.

The check exempts equality, containment, `empty()` and `size()`. That is why `==`, `!=`, `=~` and `!~` accept a `null` operand while the relational, arithmetic and bitwise operators and `!` don't. `STARTSWITH` and `ENDSWITH` are not exempt either, but the check reaches them only on one of the two code paths, which is why those four operators depend on the syntax.
{% endhint %}

For how these results affect branching in a Logic node's condition, see [IF/THEN Logic node](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/nodes/logic). For what happens to the attribute itself, see [When a saved formula fails on a message](formula-errors.md#when-a-saved-formula-fails-on-a-message). For the same behavior written for the flow builder rather than the API, see [Expressions](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/expressions) in the IoT Logic chapter.

#### Attribute name versus value()

`=^`, `!^`, `=$` and `!$` give different results for the same missing attribute, depending on how the formula reads it:

| Expression | Result | Why |
| --- | --- | --- |
| `driver_id =^ 'AB'` | no value | The engine resolves the name, finds `null`, and checks the parent operator. `STARTSWITH` is strict, so it stops there |
| `value('driver_id',0,'all') =^ 'AB'` | `false` | The `null` is a method return, so no name resolution happens. `JexlArithmetic.startsWith` runs and reports no match |
| `value('driver_id',0,'all') !^ 'AB'` | `true` | The negated form of the same result |

No other operator behaves this way. Arithmetic, bitwise, relational and `!` run the null check on both paths, so they stop in either syntax, and `==`, `!=`, `=~` and `!~` are exempt on both.

The two fallback forms split the same way, because each catches only the failure that the method path raises. `(value('x',0,'all') + 1) ?? 0` returns `0`, while `(x + 1) ?? 0` produces no value. A fallback applied directly to a name, such as `x ?? 0`, works in both forms, because no operator runs before it.

Short syntax is what the attribute picker inserts in the flow builder, so a saved flow is more likely to hold the first form than the second.

#### Functions that return null

These functions return `null` as a normal result rather than stopping the evaluation. The `null` then behaves like any other `null`, and the operator that reads it decides what happens next.

| Condition                       | Expression example                   | Result                         |
| ------------------------------- | ------------------------------------ | ------------------------------ |
| Invalid function input          | `util:hexToLong("invalid")`          | `null`                         |
| Invalid BCD                     | `util:fromBcd(0x99A0)`               | `null`                         |
| Missing historical data         | `value('temperature', 5, 'valid')`   | `null` (if < 5 valid readings) |
| Missing earlier time            | `genTime('temperature', 5, 'valid')` | `null` (if < 5 valid readings) |
| No position in the message      | `inGeofence('<geo object ID>')`, `geofenceName()` | `null`            |
| Decimal input to a whole-number function | `util:checkBit(4.0, 2)` | `null` |

{% hint style="danger" %}
An attribute name that doesn't match the name that the device sends returns `null`, exactly like a name that the message happens to be missing. Nothing reports the mismatch, at save time or at runtime, and the operator that reads the `null` then stops the whole formula. Check the name against Data Stream Analyzer before you rely on it. Names are lowercase: a name with a capital letter fails the save. See [Invalid attribute names](formula-errors.md#invalid-attribute-names).
{% endhint %}

## Expression patterns

<table><thead><tr><th width="159">Pattern type</th><th>Expression</th><th>Use case</th></tr></thead><tbody><tr><td><strong>Unit conversion</strong></td><td><code>temperature * 1.8 + 32</code></td><td>Celsius to Fahrenheit</td></tr><tr><td></td><td><code>distance / 1.609</code></td><td>Kilometers to miles</td></tr><tr><td></td><td><code>volume * 0.264172</code></td><td>Liters to gallons</td></tr><tr><td><strong>Change detection</strong></td><td><code>temperature - value('temperature', 1, 'all')</code></td><td>Temperature change</td></tr><tr><td></td><td><code>value('fuel_level', 1, 'valid') - fuel_level</code></td><td>Fuel consumption</td></tr><tr><td></td><td><code>position_speed - value('position_speed', 1, 'valid')</code></td><td>Speed change</td></tr><tr><td><strong>Binary parsing</strong></td><td><code>util:signed(util:hexToLong(hex_data, 0, 1), 2)</code></td><td>Signed value from HEX. To scale it, divide in a second attribute: see <a href="#calculating-with-a-hex-conversion">Calculating with a HEX conversion</a></td></tr><tr><td></td><td><code>util:checkBit(status_flags, 0)</code></td><td>Check status flag</td></tr><tr><td></td><td><code>util:bits(status_word, 4, 7)</code></td><td>Extract sensor value</td></tr><tr><td><strong>Time calculations</strong></td><td><code>genTime('temperature', 0, 'all') - genTime('temperature', 1, 'valid')</code></td><td>Time since the previous reading</td></tr><tr><td></td><td><code>srvTime('temp', 0, 'all') - genTime('temp', 0, 'all')</code></td><td>Transmission delay</td></tr><tr><td></td><td><code>genTime('temperature', 0, 'valid') + 120000</code></td><td>Time offset (2 min)</td></tr></tbody></table>

## Quick reference tables

#### Core functions summary

<table><thead><tr><th>Function</th><th width="121.72735595703125">Result type</th><th>Primary use</th></tr></thead><tbody><tr><td><code>value(attr, idx, val)</code></td><td>Any</td><td>Historical attribute value</td></tr><tr><td><code>genTime(attr, idx, val)</code></td><td>Long</td><td>Device generation time</td></tr><tr><td><code>srvTime(attr, idx, val)</code></td><td>Long</td><td>Server reception time</td></tr><tr><td><code>dtFormat(ms)</code></td><td>String</td><td>Time as ISO 8601 text</td></tr><tr><td><code>inGeofence(id, idx, val)</code>, <code>enterGeofence(id)</code>, <code>leaveGeofence(id)</code></td><td>Boolean</td><td>Position against a geo object</td></tr><tr><td><code>geofenceName(idx, val)</code></td><td>String</td><td>Name of the geo object at the position</td></tr></tbody></table>

#### Bit operations summary

<table><thead><tr><th>Function</th><th width="120.81817626953125">Result type</th><th>Primary use</th></tr></thead><tbody><tr><td><code>util:signed(n, bytes)</code></td><td>Long</td><td>Convert unsigned to signed</td></tr><tr><td><code>util:checkBit(n, bit)</code></td><td>Boolean</td><td>Check if bit is set</td></tr><tr><td><code>util:bit(n, bit)</code></td><td>Integer</td><td>Get bit value (0/1)</td></tr><tr><td><code>util:bits(n, firstBitIndex, lastBitIndexInclusive)</code></td><td>Long</td><td>Extract bit range</td></tr><tr><td><code>util:bytes(n, firstByteIndex, lastByteIndexInclusive)</code></td><td>Long</td><td>Extract byte range</td></tr></tbody></table>

#### HEX operations summary

<table><thead><tr><th>Function</th><th width="120.81817626953125">Result type</th><th>Primary use</th></tr></thead><tbody><tr><td><code>util:hex(n)</code></td><td>String</td><td>Number to variable-length HEX</td></tr><tr><td><code>util:hex(n, bytes)</code></td><td>String</td><td>Number to fixed-length HEX</td></tr><tr><td><code>util:hexToLong(s)</code></td><td>Long</td><td>HEX string to number</td></tr><tr><td><code>util:hexToLong(s, firstByteIndex, lastByteIndexInclusive)</code></td><td>Long</td><td>Extract bytes from HEX string</td></tr></tbody></table>

#### Data conversion summary

<table><thead><tr><th>Function</th><th width="120.81817626953125">Result type</th><th>Primary use</th></tr></thead><tbody><tr><td><code>util:fromBcd(o)</code></td><td>Long</td><td>BCD to decimal</td></tr><tr><td><code>util:toBcd(o)</code></td><td>Long</td><td>Decimal to BCD</td></tr><tr><td><code>util:text(o)</code></td><td>String</td><td>Byte array to text</td></tr></tbody></table>

#### String operations summary

<table><thead><tr><th>Function</th><th width="121.7271728515625">Result type</th><th>Primary use</th></tr></thead><tbody><tr><td><code>util:leftPad(o, len)</code></td><td>String</td><td>Pad left with "0"</td></tr><tr><td><code>util:leftPad(o, len, pad)</code></td><td>String</td><td>Pad left with custom string</td></tr><tr><td><code>util:rightPad(o, len)</code></td><td>String</td><td>Pad right with "0"</td></tr><tr><td><code>util:rightPad(o, len, pad)</code></td><td>String</td><td>Pad right with custom string</td></tr></tbody></table>
