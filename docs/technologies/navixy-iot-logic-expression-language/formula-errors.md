---
description: "Formula errors in Navixy IoT Logic: every JEXL validation message with its cause and fix, and what happens when a saved formula fails while a message is processed."
tags:
  - reference
---

# Formula error reference

This page maps each raw error message to its cause and shows how to correct the formula. For the full list of functions and operators available, see the [Expression syntax reference](expression-syntax-reference.md).

## How formula errors are returned

Formulas are checked when you save the flow, with `flowCreate` or `flowUpdate`, not when a message is processed. A formula that fails the check fails the whole save: the flow isn't stored, and no part of the update is applied. For what happens when an already-saved formula fails on a message, see [When a saved formula fails on a message](#when-a-saved-formula-fails-on-a-message).

The mutation returns a `VALIDATION_ERROR`. `extensions.violations` lists every problem that the check found, so you can fix several formulas at once. Some checks run only when the others pass, so a new problem can appear on the next attempt. A formula error has the constraint `INVALID_EXPRESSION`. The example is shortened: `extensions` has more fields, such as `traceId` and `timestamp`.

```json
{
  "errors": [
    {
      "message": "Flow is invalid: 2 problems",
      "path": ["iotLogic", "flowCreate"],
      "extensions": {
        "code": "VALIDATION_ERROR",
        "violations": [
          {
            "constraint": "INVALID_EXPRESSION",
            "message": "Assignment 'speed_mph' has an invalid expression: 1:24 parsing error in '+'",
            "nodeIds": ["01a27a57-1a65-8000-8001-494c4e44932f"],
            "fields": ["input.nodes[1].attributes[0].expression"],
            "relatedFlowIds": []
          },
          {
            "constraint": "INVALID_EXPRESSION",
            "message": "Logic node 'Speeding' has an invalid condition: Cannot parse AttributeKey 'Speed': AttributeKey name must be lower_snake_case ASCII ([a-z0-9] segments joined by single underscores), got 'Speed'",
            "nodeIds": ["01a27a57-1a65-8001-8001-494c4e44bc8b"],
            "fields": ["input.nodes[2].condition"],
            "relatedFlowIds": []
          }
        ]
      }
    }
  ],
  "data": null
}
```

`fields` points at the field with the bad formula: `input.nodes[2].condition` for the condition of an IF/THEN Logic node, `input.nodes[1].attributes[0].expression` for the first attribute of an Initiate Attribute node. `message` names the node or the attribute, then gives the reason. Most reasons start with a position, the line and the column, such as `1:24`. It shows the part of the formula where the check stopped. That can be the call around the problem rather than the problem itself: `util:hexToLong(x, 1, 0) / 1000.0` is rejected at `1:15`, the call, not at the `/`. The reason is in English.

Navixy checks a condition and an attribute formula of up to 480 characters. An attribute formula can have up to 960 characters, but a formula longer than 480 characters isn't run when you save it, so its errors aren't found. If it has an error, the attribute gets no value. Its geo object IDs are still checked. For the other constraints, see [Flow validation errors](https://app.gitbook.com/s/eaPUYn5ATRhY1fALtOkq/products/iot-logic/flow-validation-errors) in the GraphQL API documentation.

## When a saved formula fails on a message

The check at save time runs the formula once, with stand-in values. Every attribute is the number `1`, `event_time`, `genTime()` and `srvTime()` are `0`, and every geo object answers "outside". The run finds syntax errors, unknown functions, wrong numbers or types of arguments, and history indexes outside 0 to 12. A separate check finds the geo object IDs that you can't read: see [Geo object IDs](#geo-object-ids).

The run covers only the parts of the formula that it reaches. In `speed > 60 ? now() : 0`, `speed` is `1`, so the run takes the `0` branch and the save accepts `now()`, which doesn't exist. The same applies to the right side of `&&` and `||` when the left side decides the result. A formula that saves can still fail on real data. The check doesn't compare the formula with the data of the device, so it can't tell whether an attribute the formula reads is ever actually sent. A formula that fails on every real message therefore saves without an error. The flow saving cleanly isn't evidence that the formula works.

At runtime a formula that fails produces no value, and nothing reports the failure:

| Where | What happens |
| --- | --- |
| The message | The attribute has no value for that message. |
| An IF/THEN Logic condition | Any result other than `true` takes the `ELSE` path, so a failed condition routes to `ELSE`. A result that isn't `true` or `false`, such as a number, routes to `ELSE` too. In both cases the node doesn't store its `expressionName` attribute. |
| The API | No error, no event, and no counter records it. `flow` returns the flow unchanged. |
| `flowDebugValues` | `allFields` has an entry with `value: null` for that message, and `nonNullFields` has none. An attribute that got no value in any recent message isn't in either list. |

Compare the empty attribute with the attributes that its formula reads. If those have values and the calculated one doesn't, the formula failed or returned `null`. A function can return `null` for data it can't use, such as text that isn't HEX for `util:hexToLong`. An attribute is also empty when the message took the other branch of an IF/THEN Logic node.

### How to tell a failure from a real result

An attribute holding `false` was calculated. An attribute with no value either failed or was never calculated. Two ways to tell them apart:

* An IF/THEN Logic node stores `false` under its `expressionName` when the condition really is `false`, and stores nothing when the condition failed. A stored `false` therefore proves that the condition was evaluated.
* Compare the attribute with the attributes that its formula reads, message by message, in `flowDebugValues` or in Data Stream Analyzer. A message that has the inputs but not the result, and that reached the node, failed or returned `null`.

### Writing a formula that survives a missing attribute

Compare against the value that you expect instead of relying on the attribute being a usable boolean or number:

| Instead of | Write | Why |
| --- | --- | --- |
| `door_open || hood_open` | `door_open == true || hood_open == true` | `==` returns a real `true` or `false` for a missing attribute, so the chain keeps working |
| `ignition && inGeofence('<geo object ID>')` | `ignition == true && inGeofence('<geo object ID>') == true` | Either operand can be missing. A missing operand that `&&` actually reads stops the condition |
| `!door_closed` | `door_closed == false` | `!` rejects a missing operand, `==` doesn't |
| `temperature + 10 > 30` | `temperature != null && temperature + 10 > 30` | `&&` never reads the arithmetic once the guard is `false` |
| `speed ?: 0` | `speed ?? 0` | `??` substitutes only for `null`, while `?:` also substitutes for `false`, `0`, and empty text |
| `(s * 2) ?? 0` | `(s ?? 0) * 2` | A fallback around a calculation on a name doesn't catch the failure. Around the name it works |

The guard has to come first. `&&` reads its operands from left to right, so `temperature + 10 > 30 && temperature != null` fails before the guard is ever read.

For the operator-by-operator rules, see [Null propagation](expression-syntax-reference.md#null-propagation). For the same behavior written for the flow builder rather than the API, see [Expressions](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/expressions) in the IoT Logic chapter.

## Quick reference

| Error pattern | Meaning | Section |
| --- | --- | --- |
| `global assign/modify error in 'X'` | Tried to assign or mutate a value | [Assignment errors](#assignment-errors) |
| `create instance error in 'new(..., ...)'` | Used `new(...)` to create an object | [Disabled language features](#disabled-language-features) |
| `method call error in '.X(...)'` | Called a method with dot notation | [Disabled language features](#disabled-language-features) |
| `local variable error in '...'` | Used a lambda expression (`->`) | [Disabled language features](#disabled-language-features) |
| `parsing error in 'X'` | Syntax error near the indicated token | [Syntax errors](#syntax-errors) |
| `unsolvable function/method 'X'` | Function doesn't exist, or wrong number or types of arguments | [Unknown or misused functions](#unknown-or-misused-functions) |
| `JEXL error : no such function namespace X` | Unknown function namespace | [Unknown or misused functions](#unknown-or-misused-functions) |
| `undefined property 'X'` | Array index or dot-property access on an attribute | [Property access errors](#property-access-errors) |
| `JEXL error : value (...)` | Invalid arguments passed to `value()` | [Invalid value() arguments](#invalid-value-arguments) |
| `JEXL error : genTime (...)` / `JEXL error : srvTime (...)` | Invalid arguments passed to `genTime()` or `srvTime()` | [Invalid value() arguments](#invalid-value-arguments) |
| `Cannot parse AttributeKey 'X'` | An attribute name that isn't lowercase letters, digits, and single underscores | [Invalid attribute names](#invalid-attribute-names) |
| `JEXL error : / error caused by null operand` | Arithmetic or `<`, `>` on a function result that is `null` when the formula is checked | [Errors caused by the check itself](#errors-caused-by-the-check-itself) |
| `JEXL error : / error (/)` | Division by zero during the check, such as by a time difference | [Errors caused by the check itself](#errors-caused-by-the-check-itself) |
| `Geofences do not exist or belong to another workspace: <IDs>` | A geo object ID that you can't read, or a number ID | [Geo object IDs](#geo-object-ids) |

## Assignment errors

**Error pattern:** `1:N global assign/modify error in 'X'`

The expression language is read-only. You can read attribute values and compute results, but you cannot assign or change variables. This error appears when the formula contains an assignment or mutation operator.

The most common cause is using `=` to compare values when `==` is required.

| What was typed | Error | Fix |
| --- | --- | --- |
| `can_ignition_state = 1` | `global assign/modify error in 'can_ignition_state'` | `can_ignition_state == 1` |
| `speed = speed + 1` | `global assign/modify error in 'speed'` | Not possible; reference the current value directly |
| `power += 5` | `global assign/modify error in 'power'` | Not supported |
| `counter++` | `global assign/modify error in 'counter'` | Not supported |
| `--counter` | `global assign/modify error in 'counter'` | Not supported |

{% hint style="info" %}
Use `==` for equality comparisons, not `=`. Example: `can_ignition_state == 1`.
{% endhint %}

## Disabled language features

The expression language is a restricted subset of JEXL. Several Java and scripting features are intentionally disabled.

### Creating objects (`new`)

**Error pattern:** `1:N create instance error in 'new(..., ...)'`

The `new(...)` keyword for creating Java objects is not available.

| What was typed | Error |
| --- | --- |
| `new('java.lang.Long', 1)` | `create instance error in 'new(..., ...)'` |

### Method calls (dot notation)

**Error pattern:** `1:N method call error in '.X(...)'`

Calling methods directly on values using `.method()` syntax is disabled. Use `util:` namespace functions instead.

| What was typed | Error |
| --- | --- |
| `status.toString()` | `method call error in '.toString(...)'` |
| `ble_ids.size()` | `method call error in '.'size'(...)'` |

### Lambda expressions

**Error pattern:** `1:N local variable error in '...'`

Lambda expressions and local variable definitions using `->` are not available. The expression language does not support defining inline functions or local variables.

| What was typed | Error |
| --- | --- |
| `(x) -> x + 1` | `local variable error in '(x) -> x + 1'` |
| `x = y -> y` | `local variable error in 'x = y -> y'` |

## Syntax errors

**Error pattern:** `1:N parsing error in 'X'`

The formula cannot be parsed because of a syntax problem near the indicated token. The column number (`N`) and the token in quotes point to where parsing failed.

### Reserved keywords

The following keywords are not part of the expression language and produce a parsing error:

| What was typed | Error | Fix |
| --- | --- | --- |
| `var x = 5` | `parsing error in 'var'` | No variable declarations are supported |
| `for (i : [1,2,3]) i` | `parsing error in 'for'` | No loops are supported |
| `while (true) 1` | `parsing error in 'while'` | No loops are supported |
| `if (speed > 60) 1 else 0` | `parsing error in 'if'` | Use the ternary operator: `speed > 60 ? 1 : 0` |
| `speed eq 60` | `parsing error in 'eq'` | Use `==`. The word forms `eq`, `ne`, `lt`, `gt`, `le`, and `ge` aren't supported |
| `return speed > 60` | `parsing error in 'return'` | No return statement; the expression result is the value |

### Incomplete or malformed expressions

| What was typed | Error | Cause |
| --- | --- | --- |
| `1+2+param1 42` | `parsing error in '42'` | Two values with no operator between them |
| `math:round(1` | `parsing error in '1'` | Missing closing parenthesis |
| `(1 + 2` | `parsing error in '2'` | Missing closing parenthesis |
| `1 2 3` | `parsing error in '2'` | Values with no operator between them |
| `* 5` | `parsing error in '*'` | Expression starts with an operator |
| `speed >` | `parsing error in '>'` | Comparison operator with no right-hand operand |
| `1 +` | `parsing error in '+'` | Arithmetic operator with no right-hand operand |
| `speed > 60 and` | `parsing error in 'and'` | Condition without right-hand side |
| `speed =< 5` | `parsing error in '<'` | Invalid operator; use `<=` |
| `temperature > 30 AND humidity > 50` | `parsing error in 'AND'` | Operator keywords are lowercase: use `and` or `&&` |

### Incomplete ternary expressions

The ternary operator requires all three parts: `condition ? value_if_true : value_if_false`.

| What was typed | Error | Fix |
| --- | --- | --- |
| `speed > 60 ? 'fast'` | `parsing error in ''fast''` | Add `: 'slow'` to complete the expression |

### Missing closing parenthesis or trailing commas

| What was typed | Error | Fix |
| --- | --- | --- |
| `(speed > 60 and ignition == 1` | `parsing error in '1'` | Add the closing `)` |
| `util:checkBit(status, )` | `parsing error in ')'` | Remove the trailing comma: `util:checkBit(status, 0)` |

## Unknown or misused functions

### Wrong function name or argument count

**Error pattern:** `1:N unsolvable function/method 'X'` or `1:N unsolvable function/method 'X(arg, ...)'`

This error means the function doesn't exist, or was called with the wrong number or types of arguments. The error message shows the argument count as `(arg, arg, ...)` to indicate how many were passed.

| What was typed | Error | Fix |
| --- | --- | --- |
| `math:round()` | `unsolvable function/method 'round'` | Pass one argument: `math:round(speed)` |
| `math:round(1, 2)` | `unsolvable function/method 'round(arg, arg)'` | `math:round` takes exactly 1 argument |
| `math:unknown(1)` | `unsolvable function/method 'unknown(arg)'` | `unknown` is not a function in the `math:` namespace |
| `value()` | `unsolvable function/method 'value'` | Pass at least the attribute name: `value('speed')`, or reference the attribute name directly |
| `value('speed', 0, 1, 'all')` | `unsolvable function/method 'value(arg, arg, arg, arg)'` | `value()` accepts at most 3 arguments |
| `util:bit(status)` | `unsolvable function/method 'bit(arg)'` | Pass a bit index too: `util:bit(status, 0)` |
| `inGeofence()` | `unsolvable function/method 'inGeofence'` | Pass a geo object ID as text: `inGeofence('<geo object ID>')` |
| `util:toFloat(1065353216)` | `unsolvable function/method 'toFloat(arg)'` | `util:toFloat` and `util:toDouble` don't exist |
| `now()` | `unsolvable function/method 'now'` | There is no current-time function. Use the time of the message: `event_time` |

For all available functions and their correct signatures, see the [Expression syntax reference](expression-syntax-reference.md).

### Unknown namespace

**Error pattern:** `1:N JEXL error : no such function namespace X`

The namespace before the colon is not recognised. Only `util:` and `math:` namespaces are supported.

| What was typed | Error | Fix |
| --- | --- | --- |
| `unknown:round(1)` | `JEXL error : no such function namespace unknown` | Use `math:round(1)` or a `util:` function |

## Property access errors

**Error pattern:** `1:N undefined property 'X'`

This error appears when an expression tries to access a property of a value using array index notation (`[0]`) or dot notation (`.field`). During the check every attribute is the number `1`, which has no properties, so the save always refuses this. That applies even to an attribute that the device sends as a list.

| What was typed | Error | Fix |
| --- | --- | --- |
| `ble_ids[0]` | `undefined property '0'` | Reference the attribute by its full name (e.g., `ble_id_1`) |
| `status.field` | `undefined property 'field'` | Use the attribute name directly as provided by the device |

To extract parts of binary or numeric values, use `util:bit`, `util:bits`, `util:bytes`, or `util:hexToLong`. See [Bit-level operations](expression-syntax-reference.md#bit-level-operations).

## Invalid value() arguments

**Error pattern:** `1:N JEXL error : value`

This error comes from the platform's own check of the `value()` function, not from the JEXL parser. The function call is syntactically correct, but one or more arguments are out of the allowed range. The reason is in brackets.

| What was typed | Error | Problem |
| --- | --- | --- |
| `value('speed', -1, 'valid')` | `JEXL error : value (History index -1 is out of range 0..12)` | Index `-1` isn't valid. Use 0 to 12 |
| `value('speed', 13, 'valid')` | `JEXL error : value (History index 13 is out of range 0..12)` | Index `13` is out of range. 12 is the highest index |
| `value('speed', 0, 'bad')` | `JEXL error : value (Unknown history type 'bad', expected 'valid' or 'all')` | `'bad'` isn't a recognized validation mode |
| `value('fuel_level', 0, 'last')` | `JEXL error : value (Unknown history type 'last', expected 'valid' or 'all')` | `'last'` isn't a recognized validation mode |

**Correct `value()` call:**

```
value(attribute_name, index, validation)
```

| Parameter | Valid values |
| --- | --- |
| `attribute_name` | The attribute name as the device sends it, in lowercase |
| `index` | Integer 0 to 12 (0 = current reading, 12 = oldest stored). Optional, 0 by default |
| `validation` | `'all'` or `'valid'`. Optional, `'all'` by default |

`genTime()` and `srvTime()` accept the same arguments and reject a wrong index or validation mode the same way, reporting `JEXL error : genTime (...)` or `JEXL error : srvTime (...)`.

{% hint style="info" %}
`inGeofence()` and `geofenceName()` accept an index too, and the save checks it the same way: `inGeofence('<geo object ID>', 13)` and `geofenceName(13)` both fail the save with `History index ... is out of range 0..12`.
{% endhint %}

For details on how each parameter behaves, see [Full syntax](expression-syntax-reference.md#full-syntax-historical-and-advanced) in the Expression syntax reference.

## Invalid attribute names

**Error pattern:** `Cannot parse AttributeKey 'X': AttributeKey name must be lower_snake_case ASCII ([a-z0-9] segments joined by single underscores), got 'X'`

An attribute name in a formula uses lowercase letters and digits in groups joined by single underscores. A name with a capital letter fails the save. Written directly, it gives the message above. Passed to a function, it gives the same reason after the function's name, such as `JEXL error : value (...)`.

| What was typed | Error | Fix |
| --- | --- | --- |
| `Speed > 60` | `Cannot parse AttributeKey 'Speed': ...` | `speed > 60` |
| `value('fuelLevel', 1, 'valid')` | `JEXL error : value (AttributeKey name must be lower_snake_case ASCII ..., got 'fuelLevel')` | Use the name as the device sends it, such as `fuel_level` |

## Errors caused by the check itself

The save runs each formula once, with the number `1` in place of every attribute. Some formulas fail this run, although they are correct for the data that the device sends.

**Arithmetic or a comparison on a HEX conversion.** `util:hexToLong` reads text and returns `null` for the number `1`, so arithmetic or a comparison on its result fails:

| What was typed | Error |
| --- | --- |
| `util:hexToLong(ble_additional_data_1, 1, 0) / 1000.0` | `1:15 JEXL error : / error caused by null operand` |
| `util:hexToLong(ble_data) > 100` | `1:15 JEXL error : > error caused by null operand` |

Convert the value in one attribute, and calculate with it in the next one. See [Calculating with a HEX conversion](expression-syntax-reference.md#calculating-with-a-hex-conversion).

**Division by zero.** `1 / 0` fails with `JEXL error : / error (/)`. So does a division whose divisor is zero with the stand-in values:

| What was typed | Why the divisor is zero during the check |
| --- | --- |
| `a_x / (b_x - 1)` | `b_x` is `1` |
| `fuel_l / (event_time - genTime('fuel_l', 1, 'valid'))` | Both times are `0` |

Guard the division, so that the run never reaches it with a zero divisor: `(b_x - 1) != 0 ? a_x / (b_x - 1) : null`. Division by a single attribute saves.

**Text from an attribute where a function needs text.** `util:leftPad(serial_no, 8, pad_char)` fails with `unsolvable function/method 'leftPad(arg, arg, arg)'`, because `pad_char` is the number `1` during the check. Write the padding text in the formula: `util:leftPad(serial_no, 8, '0')`.

## Geo object IDs

**Error pattern:** `Geofences do not exist or belong to another workspace: <IDs>`

This message has the constraint `UNKNOWN_GEO_OBJECT`, not `INVALID_EXPRESSION`. A formula names a geo object that isn't in the workspace, or that your role doesn't let you read. An ID written as a number, such as `inGeofence(123)`, always fails. Write the ID as text in single quotes. See [Geo object functions](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/iot-logic/expressions/geo-object-functions) in the IoT Logic chapter.

This check is separate from the run with stand-in values. It reads the IDs written in each formula that the save adds or changes, so a formula that the save leaves as it was isn't checked again. An ID built from an attribute isn't checked, and returns `null` at runtime when no geo object has it.

## Common mistakes

The table below lists frequent real-world mistakes along with the intended formula and its corrected version.

| What was typed | What they meant | Correct formula |
| --- | --- | --- |
| `speed => 5` | `speed >= 5` | `speed >= 5` |
| `speed =< 5` | `speed <= 5` | `speed <= 5` |
| `ignition = 1 and speed > 60` | `ignition == 1 and speed > 60` | `ignition == 1 and speed > 60` |
| `speed > 60 ? 'fast'` | `speed > 60 ? 'fast' : 'slow'` | `speed > 60 ? 'fast' : 'slow'` |
| `(speed > 60 and ignition == 1` | Missing closing `)` | `(speed > 60 and ignition == 1)` |
| `speed > 60 and` | Unfinished condition | `speed > 60 and fuel_level < 10` |
| `temperature > 30 AND humidity > 50` | Lowercase `and` | `temperature > 30 and humidity > 50` |
| `value(fuel_level, 0, 'all')` | `value('fuel_level', 0, 'all')` | `value('fuel_level', 0, 'all')` |
| `value('fuel_level', 0, 'last')` | Use `'all'` or `'valid'` | `value('fuel_level', 0, 'all')` |
| `util:bit(status)` | `util:bit(status, 0)` | `util:bit(status, 0)` |
| `util:checkBit(status, )` | Trailing comma after last argument | `util:checkBit(status, 0)` |
| `inGeofence()` | `inGeofence('<geo object ID>')` | `inGeofence('<geo object ID>')` |
| `inGeofence(123)` | `inGeofence('<geo object ID>')` | `inGeofence('<geo object ID>')` |
| `if (speed > 60) 1 else 0` | Ternary expression | `speed > 60 ? 1 : 0` |
| `return speed > 60` | Just the expression result | `speed > 60` |
