---
description: >-
  Create a device emulator through Navixy GraphQL API, choose the values that it
  sends, change them while it works, and delete the emulator.
tags:
  - guide
  - beta
---

# Emulating a device

A device emulator is a virtual device. Navixy generates its data: the emulator drives along a route in a city and sends its position and the readings that you choose. Use emulators to test your integration without a GPS device, or to fill a demo workspace with moving vehicles.

In this guide, you will create an emulator, check that its data arrives, change what it sends, and delete it. To create an emulator in the Navixy interface instead, see [Emulators](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/device-management/emulators).

## Prerequisites

You need the following:

* An access token for the workspace, with a role that reads, creates, updates, and deletes devices. See [Authentication](../../authentication/README.md) for how to get a token.
* Tracking in the workspace, to read the emulator's position in the scenario.
* The ID of a supported device model. The model decides which readings the emulator can send.

Find the model by its code:

```graphql
query SupportedModel {
  bdr {
    deviceModels(filter: { supported: true, code: "fmb920" }) {
      nodes {
        id
        code
        title
      }
    }
  }
}
```

Response:

```json
{
  "data": {
    "bdr": {
      "deviceModels": {
        "nodes": [
          {
            "id": "019a6b2f-793e-807b-8001-43444d4c0020",
            "code": "fmb920",
            "title": "FMB920"
          }
        ]
      }
    }
  }
}
```

## How emulators work

An emulator is a device record like any other. You can rename it, tag it, and assign it to an asset. These points are different:

* **It has its own mutations.** Create it with `deviceEmulatorCreate`, not with `deviceActivate`. Navixy generates the device identifier.
* **It sends data on its own.** The first message arrives a few seconds after you create the emulator. Then it sends a message every 10 seconds and at each turn of the route. At the end of the route, it starts the route again.
* **It works until you delete it.** No operation pauses an emulator.
* **It doesn't receive commands.** For example, [`deviceSetLock`](locking-and-unlocking-a-device.md) doesn't lock an emulated lock.

### Parameters

A parameter is a reading that the emulator sends, with the rule for its values. Each parameter has a `code` and exactly one of these settings:

| Setting | Parameters | What the emulator sends |
| --- | --- | --- |
| `min` and `max` | Numbers, such as `speed` | A value that moves gradually between the 2 limits and back. For a constant value, send the same number in both fields. |
| `trueShare` | Values that are true or false, such as `moving` | `true` for this share of the time, from 0 to 1. For example, `0.25` is a quarter of the time. |
| `initial` | Only `hw_mileage` | The mileage in kilometers at the start. It grows as the emulator drives. |
| `values` | Text, such as `vin` or `hardware_key` | One of the texts in the list. With several texts, the emulator sends the next text every 3 minutes. A text has up to 64 characters. |

Some parameters also have a `channel`, which is the number of the input or the sensor. For example, `din` with `channel: 1` is the first digital input.

{% hint style="warning" %}
**Send every parameter that you need.** If you leave out `parameters`, the emulator sends only its position, heading, and speed. The default values in `deviceEmulatorParameters` are suggestions: Navixy doesn't add them for you.
{% endhint %}

## Example scenario: A demo van that breaks the speed limit

TransLog GmbH wants to show its customers how Navixy reports speeding. The company has no spare GPS device, so its developer creates an emulated van in Berlin.

To create the van and change its speed, follow these steps:

{% stepper %}
{% step %}
### List the routes and the parameters

Read both lists in one request:

```bash
curl -L \
  --request POST \
  --url 'https://nvx4.<REGION>.navixy.com/api/graphql' \
  --header 'Authorization: Bearer <ACCESS_TOKEN>' \
  --header 'Content-Type: application/json' \
  --data '{
    "query": "query EmulatorOptions($modelId: ID!) { bdr { deviceEmulatorRoutes { id title } deviceEmulatorParameters(modelId: $modelId) { code channel min max trueShare initial values } } }",
    "variables": { "modelId": "019a6b2f-793e-807b-8001-43444d4c0020" }
  }'
```

Response, shortened to 2 routes and 5 parameters:

```json
{
  "data": {
    "bdr": {
      "deviceEmulatorRoutes": [
        { "id": "berlin", "title": "Berlin, Germany" },
        { "id": "toronto", "title": "Toronto, Canada" }
      ],
      "deviceEmulatorParameters": [
        { "code": "satellites", "channel": null, "min": 6, "max": 14, "trueShare": null, "initial": null, "values": null },
        { "code": "speed", "channel": null, "min": 0, "max": 60, "trueShare": null, "initial": null, "values": null },
        { "code": "hw_mileage", "channel": null, "min": null, "max": null, "trueShare": null, "initial": 12000, "values": null },
        { "code": "moving", "channel": null, "min": null, "max": null, "trueShare": 0.5, "initial": null, "values": null },
        { "code": "hardware_key", "channel": null, "min": null, "max": null, "trueShare": null, "initial": null, "values": ["cc6f8216", "a4e19b02"] }
      ]
    }
  }
}
```

The field that isn't `null` shows which setting the parameter accepts. Its value is the suggested default.

The other examples show only the operation and its variables. Send them in the same way.
{% endstep %}

{% step %}
### Create the emulator

Send the route and the parameters that the demo needs:

```graphql
mutation CreateEmulator($input: DeviceEmulatorCreateInput!) {
  bdr {
    deviceEmulatorCreate(input: $input) {
      device {
        id
        title
        status {
          code
        }
        activation {
          setup
          emulator {
            version
            route {
              id
            }
          }
        }
      }
    }
  }
}
```

Variables:

```json
{
  "input": {
    "modelId": "019a6b2f-793e-807b-8001-43444d4c0020",
    "title": "Emulator demo van",
    "route": "berlin",
    "parameters": [
      { "code": "speed", "min": 20, "max": 120 },
      { "code": "satellites", "min": 6, "max": 14 },
      { "code": "hw_mileage", "initial": 12000 },
      { "code": "hardware_key", "values": ["cc6f8216"] }
    ]
  }
}
```

Parameters:

* `title`: The name of the device. If you leave it out, Navixy uses the model and the generated identifier.
* `route`: The `id` of a route from the first step.
* `speed`: The van moves between 20 and 120 km/h, so it regularly exceeds a limit of 100 km/h.
* `hardware_key`: The key of the driver. The emulator always sends the same key, because the list has 1 text. Navixy sends it in capital letters: `CC6F8216`.

Response:

```json
{
  "data": {
    "bdr": {
      "deviceEmulatorCreate": {
        "device": {
          "id": "019a6b2f-793e-807b-8001-444556430040",
          "title": "Emulator demo van",
          "status": { "code": "awaiting_connection" },
          "activation": {
            "setup": "EMULATOR",
            "emulator": {
              "version": 1,
              "route": { "id": "berlin" }
            }
          }
        }
      }
    }
  }
}
```

Save the device `id`. The status changes to `active` when the first data arrives.
{% endstep %}

{% step %}
### Check that the data arrives

Wait about 10 seconds, and then read the state of the device from Tracking:

```graphql
query EmulatorState($deviceId: ID!) {
  tracking {
    deviceState(deviceId: $deviceId) {
      connectivity {
        status
        lastReceivedAt
      }
    }
  }
}
```

Variables:

```json
{
  "deviceId": "019a6b2f-793e-807b-8001-444556430040"
}
```

Response:

```json
{
  "data": {
    "tracking": {
      "deviceState": {
        "connectivity": {
          "status": "ONLINE",
          "lastReceivedAt": "2026-12-30T09:14:30.000Z"
        }
      }
    }
  }
}
```

`ONLINE` means that Navixy receives the emulator's data. To show the van on a map with your other vehicles, assign the device to an asset: see [Creating assets and assigning devices](creating-assets-and-assigning-devices.md).
{% endstep %}

{% step %}
### Change what the emulator sends

After the demo of speeding, the van must drive at a normal speed. First, read the current settings:

```graphql
query EmulatorSettings($id: ID!) {
  bdr {
    device(id: $id) {
      activation {
        emulator {
          version
          route {
            id
          }
          parameters {
            code
            channel
            min
            max
            trueShare
            initial
            values
          }
        }
      }
    }
  }
}
```

Variables:

```json
{
  "id": "019a6b2f-793e-807b-8001-444556430040"
}
```

Response:

```json
{
  "data": {
    "bdr": {
      "device": {
        "activation": {
          "emulator": {
            "version": 1,
            "route": { "id": "berlin" },
            "parameters": [
              { "code": "satellites", "channel": null, "min": 6, "max": 14, "trueShare": null, "initial": null, "values": null },
              { "code": "speed", "channel": null, "min": 20, "max": 120, "trueShare": null, "initial": null, "values": null },
              { "code": "hw_mileage", "channel": null, "min": null, "max": null, "trueShare": null, "initial": 12000, "values": null },
              { "code": "hardware_key", "channel": null, "min": null, "max": null, "trueShare": null, "initial": null, "values": ["cc6f8216"] }
            ]
          }
        }
      }
    }
  }
}
```

Then send the complete list with the new speed:

```graphql
mutation UpdateEmulator($input: DeviceEmulatorUpdateInput!) {
  bdr {
    deviceEmulatorUpdate(input: $input) {
      version
      route {
        id
      }
      parameters {
        code
        min
        max
        initial
        values
      }
    }
  }
}
```

Variables:

```json
{
  "input": {
    "id": "019a6b2f-793e-807b-8001-444556430040",
    "version": 1,
    "parameters": [
      { "code": "speed", "min": 0, "max": 50 },
      { "code": "satellites", "min": 6, "max": 14 },
      { "code": "hw_mileage", "initial": 12000 },
      { "code": "hardware_key", "values": ["cc6f8216"] }
    ]
  }
}
```

Parameters:

* `version`: The `version` of the emulator settings, not of the device. If you leave it out, Navixy doesn't check whether someone changed the settings after you read them.
* `parameters`: The new list replaces the old list. The emulator stops sending each parameter that you leave out. Only `speed` keeps its current range.
* `hw_mileage`: Send the `initial` value that you read. The mileage continues from its current value. The response returns the current mileage as the new `initial`, so read the settings again before each update.
* `route`: The example leaves it out, so the van stays on its route. If you send another route, the van moves to a place on that route and keeps its mileage.

Response:

```json
{
  "data": {
    "bdr": {
      "deviceEmulatorUpdate": {
        "version": 2,
        "route": { "id": "berlin" },
        "parameters": [
          { "code": "satellites", "min": 6, "max": 14, "initial": null, "values": null },
          { "code": "speed", "min": 0, "max": 50, "initial": null, "values": null },
          { "code": "hw_mileage", "min": null, "max": null, "initial": 12011.7, "values": null },
          { "code": "hardware_key", "min": null, "max": null, "initial": null, "values": ["cc6f8216"] }
        ]
      }
    }
  }
}
```
{% endstep %}

{% step %}
### Delete the emulator

The emulator sends data until you delete it, so delete it after the demo:

```graphql
mutation DeleteEmulator {
  bdr {
    deviceDelete(input: { id: "019a6b2f-793e-807b-8001-444556430040" }) {
      deletedId
    }
  }
}
```

Response:

```json
{
  "data": {
    "bdr": {
      "deviceDelete": {
        "deletedId": "019a6b2f-793e-807b-8001-444556430040"
      }
    }
  }
}
```

If an IoT Logic flow, a required device field, or a device relation uses the device, the delete returns `IN_USE`. See [Deleting a device](managing-device-records-and-identifiers.md#deleting-a-device).
{% endstep %}
{% endstepper %}

{% hint style="success" %}
You created an emulated van, received its data, changed its speed while it was driving, and deleted it.
{% endhint %}

## Related operations

**Find the emulators in a workspace.** `devices` has no filter for emulators. Read `activation { setup }` for each device, and select the devices with the value `EMULATOR`. A common word in the title, such as "Emulator", also lets you find them with `devices(filter: { titleContains: "Emulator" })`.

**Change the model.** When you change the model of an emulator with `deviceUpdate`, the emulator stops sending the parameters of the old model. Read `deviceEmulatorParameters` for the new model, and send a new list with `deviceEmulatorUpdate`.

## Error handling

The emulator operations return errors in the shared format. See [Error handling](../../error-handling.md) for the response structure and the general codes.

| Code | When it occurs | How to resolve |
| --- | --- | --- |
| `VALIDATION_ERROR` | The route doesn't exist (`input.route`), or a parameter isn't accepted (`input.parameters.<code>`, with `.<channel>` at the end for a numbered parameter). | Read `field` and `detail`, and correct the value. |
| `NOT_FOUND` | No model has this ID (`input.modelId`), or the device isn't an emulator of this workspace (`input.id`). | Check the ID and the workspace of your token. |
| `CONFLICT` | The `version` that you sent isn't the current version of the emulator settings. | Read the settings again, and send the update with the new `version`. |
| `PERMISSION_DENIED` | Your role doesn't let you do this with devices. | Ask your organization's administrator for a role that does. |
| `PRODUCT_DISABLED` | The workspace doesn't have Tracking. The query that reads the emulator's state returns this error. | Ask your organization's administrator to enable Tracking for the workspace. |
| `SERVICE_UNAVAILABLE` | The emulator service doesn't answer. | Before you repeat a create, check whether the device exists. Wait before you retry, and wait longer after each refusal. |

A parameter that the model doesn't have returns this error:

```json
{
  "errors": [{
    "message": "Parameter is not supported by this model",
    "path": ["bdr", "deviceEmulatorCreate"],
    "extensions": {
      "type": "https://api.navixy.com/errors/validation",
      "title": "Validation Error",
      "status": 400,
      "detail": "Parameter is not supported by this model",
      "instance": "/graphql",
      "code": "VALIDATION_ERROR",
      "field": "input.parameters.locked",
      "traceId": "0af7651916cd43dd8448eb211c80319c",
      "timestamp": "2026-12-30T09:14:00Z"
    }
  }],
  "data": { "bdr": { "deviceEmulatorCreate": null } }
}
```

### How to handle a refused parameter

The API checks the parameters before it creates or changes the emulator, so nothing is saved. Compare `detail` with this list:

* "Parameter is not supported by this model": send only the codes and channels that `deviceEmulatorParameters` returns for the model.
* "Duplicate emulator parameter": the list has the same `code` and `channel` twice.
* "Min is required" or "Max is required": a number needs both `min` and `max`.
* "Expected a min and max", "Expected a true share", or "Expected text values": the parameter needs a different setting. See [Parameters](#parameters).
* "Expected whole numbers" or "Satellite bounds must be integers between 0 and 255": the parameter accepts only whole numbers in `min` and `max`.
* "Range exceeds the values supported by this model" or "Speed must be between 0 and 6553.5": a limit is outside the accepted range. Send values closer to the defaults in `deviceEmulatorParameters`.
* "Mileage cannot decrease": in an update, `initial` is lower than the current mileage. Send the `initial` value that you read from the settings, or a value above the current mileage.

## See also

* [Devices](../api-reference/devices/README.md#deviceemulatorcreate): Every field of the emulator operations.
* [Activating a device](activating-a-device.md): Connect a GPS device.
* [Creating assets and assigning devices](creating-assets-and-assigning-devices.md): Show the emulator as a vehicle.
* [Building a live fleet map](../../tracking/guides/building-a-live-fleet-map.md): Show the state of all your assets on a map.
