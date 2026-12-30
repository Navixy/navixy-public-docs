---
description: >-
  Activate a batch of GPS devices through Navixy GraphQL API with automatic or
  manual setup, correct a wrong phone number, resend a lost SMS, and list the
  devices still waiting to connect.
tags:
  - guide
  - beta
---

# Activating a device

This guide shows how to activate GPS devices in your workspace through the Business Data Repository API and how to handle what goes wrong on the way: a wrong phone number, a lost SMS, and a device that never connects. You will check that the phone numbers are available, activate a batch of devices, correct one of them, resend the settings to another, and list the devices that are still waiting to connect. Then you will activate a device that you set up by hand.

Every operation on this page reads or changes the data of the workspace named by your access token. For the shortest path from a token to one activated device, see [Getting started](../../getting-started.md). This guide starts where that page ends.

## Prerequisites

You need an access token for the workspace, with a role that creates and updates devices. See [Authentication](../../authentication/README.md) for how to get a token and what your roles allow. For each device you also need its identifier: the IMEI, or another identifier for the models in the table in [How activation works](#how-activation-works). For automatic setup, which the scenario below uses, you also need the phone number of its SIM card and the APN settings of the carrier.

Activation needs the ID of a supported device model. List the supported models, narrowed to the model you hold:

```graphql
query SupportedModel {
  bdr {
    deviceModels(filter: { supported: true, titleContains: "FMB003" }) {
      nodes {
        id
        code
        title
        vendor {
          title
        }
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
            "id": "019a6b2f-793e-807b-8001-43444d4c0005",
            "code": "fmb003",
            "title": "FMB003",
            "vendor": { "title": "Teltonika" }
          }
        ]
      }
    }
  }
}
```

An empty list means that the model isn't supported: the platform doesn't decode its data, so `deviceActivate` refuses it. Only supported models can be activated.

The last step of the scenario filters devices by status. Read the IDs of the built-in statuses once:

```graphql
query DeviceStatuses {
  bdr {
    deviceStatuses {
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
      "deviceStatuses": {
        "nodes": [
          { "id": "019a6b2f-793e-807b-8001-434453540001", "code": "not_activated", "title": "Not Activated" },
          { "id": "019a6b2f-793e-807b-8001-434453540002", "code": "awaiting_connection", "title": "Awaiting Connection" },
          { "id": "019a6b2f-793e-807b-8001-434453540003", "code": "active", "title": "Active" },
          { "id": "019a6b2f-793e-807b-8001-434453540004", "code": "inactive", "title": "Inactive" }
        ]
      }
    }
  }
}
```

Save the ID of `awaiting_connection`. Status IDs are the same in every workspace, so you can read them once.

## How activation works

`deviceActivate` creates the device record with the value of `identifier` as its identifier and sets its status to `awaiting_connection`. The identifier is the value that the protocol of the model names a device by:

| Model | `identifier` | Stored as |
| --- | --- | --- |
| Suntech models | The serial number that the device sends: 6 to 10 digits, not all zeros. Leading zeros are kept. | The `SERIAL_NUMBER` identifier of the device, in the `suntech` namespace |
| NGP device (`ngp-device`) | The identifier that the device sends in the `device_id` field of its NGP 4.0 packets: 1 to 64 characters in any format. It must match `device_id` exactly, including letter case and leading zeros. | The `CUSTOM` identifier of the device, in the `nvx3` namespace |
| HHD locks | The 12-digit device ID of the lock, not all zeros. Leading zeros are kept. | The `CUSTOM` identifier of the device, in the `hhd` namespace |
| Jointech locks | The device ID of the lock: 10 or 12 digits, not all zeros. Leading zeros are kept. | The `CUSTOM` identifier of the device, in the `jointech` namespace |
| Models that use the Gotop protocol, for example, SinoTrack and Cantrack models | The 10-digit ID that the vendor gave the device, or the 15-digit IMEI, whichever the device sends. Not all zeros. Leading zeros are kept. | The `CUSTOM` identifier of the device, in the `gotop` namespace |
| Seeworld W15 | The terminal number of the device, without leading zeros | The `CUSTOM` identifier of the device, in the `seeworld` namespace |
| Every other model | The IMEI: exactly 15 digits | The `IMEI` identifier of the device |

To see which type of identifier a model has, read `identifierType` of the `DeviceModel`. For the ID that each vendor's models send, see [Enter the details of a device with a vendor ID](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/device-management/activate-device#enter-the-details-of-a-device-with-a-vendor-id).

The API checks the value against the model. For the NGP device and the Seeworld W15, it checks only the length, 1 to 64 characters, after it removes spaces at the start and the end. The examples on this page activate Teltonika devices, so they send an IMEI.

An NGP device sends its data in NGP 4.0, the Navixy Generic Protocol. Activate it with `setup: MANUAL`, and set up the sender as the [NGP 4.0 pages](https://app.gitbook.com/s/8Ti8OItwJGZAFzK8jsG6/navixy-generic-protocol/getting-started) describe. With `setup: AUTOMATIC`, `deviceActivate` still creates the device as `awaiting_connection`, but it sends no SMS and returns `activationSms: MODEL_NOT_SUPPORTED`.

Before the device can send data, it needs two settings: the address of the Navixy server and the APN of the carrier. The `setup` field of the input says how the device gets them:

| `setup` | How the device gets its settings | `phone` and `apn` |
| --- | --- | --- |
| `AUTOMATIC`, the default | `deviceActivate` queues an SMS to the SIM card. The SMS contains the APN settings and the address of the Navixy platform. When the device receives it, the device connects to the platform on its own. The platform sends this SMS to Teltonika, Queclink, and Meitrack models only. | Required |
| `MANUAL` | You enter the server address, the port, and the APN on the device yourself, for example in the configuration tool of the manufacturer. `deviceActivate` sends nothing to the device. | Optional. When you send them, they must have the correct format. `apn.password` is ignored. |

`deviceActivate` stores the phone number and the APN settings that you send, and `activation.setup` of the device returns the setup. Every activated device gets the built-in `gps_tracker` type, so the input takes no type. The scenario below uses automatic setup. For manual setup, see [Activation with manual setup](#activation-with-manual-setup).

With automatic setup, `activationSms` in the response says whether the SMS was queued:

| `activationSms` | Meaning |
| --- | --- |
| `QUEUED` | Every SMS is queued for sending. Some models take the settings in several SMS. The value doesn't say whether an SMS was sent or delivered. |
| `SERVICE_UNAVAILABLE` | Your installation of Navixy can't send activation SMS. No SMS is queued. |
| `MODEL_NOT_SUPPORTED` | The platform can't build the SMS for this device. The model or its protocol has no such command, the installation publishes no server address, or the device lacks the identifier that its protocol needs. No SMS is queued. |
| `QUEUE_REFUSED` | The command queue refused an SMS, for example, because the queue is full. The SMS queued before it stay queued, but they don't contain all the settings. |

With any value except `QUEUED`, the device is still created and `awaiting_connection`. Enter the server address, the port, and the APN on the device yourself, from `activation.server` when it isn't `null`. With manual setup, `activationSms` is `null`, because nothing is sent.

The **Devices** screen in Location Intelligence expects a device to connect within 2 minutes after `activatedAt`. The screen measures the 2 minutes on the server clock, not on the clock of the browser. To do the same, read `serverTime` at the root of the query and compare it with `activatedAt`:

```graphql
query ActivationAge {
  serverTime
  bdr {
    device(id: "019a6b2f-793e-807b-8001-444556430001") {
      status { code }
      activation { activatedAt }
    }
  }
}
```

Response:

```json
{
  "data": {
    "serverTime": "2026-09-30T09:15:02Z",
    "bdr": {
      "device": {
        "status": { "code": "awaiting_connection" },
        "activation": { "activatedAt": "2026-09-30T09:12:41Z" }
      }
    }
  }
}
```

The device was activated 2 minutes and 21 seconds ago by the server clock. Each request reads the clock again, so `serverTime` changes with every request. If a device with automatic setup is still `awaiting_connection` after 2 minutes, the app offers **Try again**. It sends `deviceActivate` again with the same IMEI, as the [correction](#correct-a-wrong-phone-number) and [resend](#resend-a-lost-sms) steps of the scenario below do.

A second activation with a `SERIAL_NUMBER` or `CUSTOM` identifier, such as the serial number of a Suntech device or the identifier of an NGP device, always fails with `DUPLICATE` on `input.identifier`. The status of the existing device doesn't matter. Such an activation never attaches to the existing device, even when the identifier has 15 digits, like an IMEI. Three rules decide what happens to a second activation with the same IMEI:

* While the device is `not_activated` or `awaiting_connection`, the call attaches to it. It replaces the setup, the phone number, the APN settings, and the model, and it replaces the title when you send a title that isn't blank. If the SMS of the earlier activation is still waiting to be sent, the call cancels it. With automatic setup, it then queues a new SMS. Use it to correct a typo, to resend a lost SMS, or to change the setup of a device that hasn't connected yet.
* Once the device is `active` or `inactive`, the IMEI is taken, and the call fails with `DUPLICATE` on `input.identifier`.
* An IMEI that belongs to a device of another workspace fails the same way. The error doesn't say which workspace holds it.

The second activation replaces the phone number and the APN settings even when it doesn't send them. A re-run with manual setup and without `phone` leaves the device with no phone number, and the number becomes available for another device.

The phone number is unique across the platform too. A second device with the same number fails with `DUPLICATE` on `input.phone`. Devices with manual setup that have no phone number don't conflict with each other. To check a number before you activate, call `deviceActivationPhoneAvailable`, as the [first step of the scenario](#check-that-the-phone-numbers-are-available) shows. With automatic setup, the APN password goes into the SMS only: the API neither stores nor returns it, so every re-run needs it again.

A device that was created with `deviceCreate` can be activated later with the same call. It attaches to the existing record, because that record is `not_activated`.

[Devices](../api-reference/devices/README.md#deviceactivate) documents every field of the input and of `DeviceActivation`.

## Example scenario: A fleet operator activates a shipment of devices

TransLog GmbH runs delivery trucks out of Hamburg. A shipment of three Teltonika FMB003 devices arrived, each with a SIM card from the same carrier. The administrator checks that the three phone numbers are available and activates the devices, then finds that one phone number was typed wrong and that another device didn't receive its SMS.

{% stepper %}
{% step %}
### Check that the phone numbers are available

A phone number can belong to only one device on the platform. Before you activate, check the three numbers with `deviceActivationPhoneAvailable`. `deviceActivationPhoneAvailable` checks one number per call, so give each number its own alias in the `bdr` block. See [Aliases](../../graphql-basics/graphql-tips-and-patterns.md#aliases) to learn how aliases work. Run this query:

```graphql
query CheckPhones {
  bdr {
    truck01: deviceActivationPhoneAvailable(phone: "4915112345678")
    truck02: deviceActivationPhoneAvailable(phone: "4915112345697")
    truck03: deviceActivationPhoneAvailable(phone: "4915112345670")
  }
}
```

Response:

```json
{
  "data": {
    "bdr": {
      "truck01": true,
      "truck02": true,
      "truck03": true
    }
  }
}
```

`true` means that no device in any workspace has the number, so `deviceActivate` accepts it. `false` means that another device has the number, and `deviceActivate` with it fails with `DUPLICATE` on `input.phone`. The response doesn't say which device or workspace has the number.

Key fields:

* `phone` is 5 to 20 digits, as in `deviceActivate`.
* `identifier` is optional. It's the identifier of the device that you activate, as in `deviceActivate`. Send it when you run the activation again for a device of your workspace. Then the number that this device has returns `true`, because the re-run keeps the number. Without `identifier`, the same number returns `false`.

The check doesn't reserve the number. If another device gets the number before your activation, `deviceActivate` still fails with `DUPLICATE`. The check doesn't find a typo either: a wrong number that no device has returns `true`. See [Correct a wrong phone number](#correct-a-wrong-phone-number) for an example.

A `phone` in the wrong format or an `identifier` of more than 64 characters returns `VALIDATION_ERROR`, and `field` is `phone` or `identifier`, without the `input.` prefix. A shorter `identifier` in any format is accepted and matches no device. `deviceActivationPhoneAvailable` never returns `null`, so an error on one alias makes the whole `data` `null`: the other numbers get no result either. Before you send the query, check that every number has 5 to 20 digits and nothing else.

The query needs the rights to read and create devices, because the response can show that a device of another workspace has the number. Without these rights, it returns `PERMISSION_DENIED`.
{% endstep %}

{% step %}
### Activate the first device

Send the IMEI, the SIM phone number, and the APN settings:

```graphql
mutation ActivateDevice($input: DeviceActivateInput!) {
  bdr {
    deviceActivate(input: $input) {
      device {
        id
        version
        title
        status {
          code
        }
        identifiers {
          type
          value
        }
        activation {
          phone
          apn {
            name
            user
          }
          activatedAt
        }
      }
      activationSms
    }
  }
}
```

Variables:

```json
{
  "input": {
    "modelId": "019a6b2f-793e-807b-8001-43444d4c0005",
    "title": "Truck 01",
    "identifier": "356307042772396",
    "phone": "4915112345678",
    "apn": {
      "name": "internet.example.net",
      "user": "iot",
      "password": "iot"
    }
  }
}
```

Response:

```json
{
  "data": {
    "bdr": {
      "deviceActivate": {
        "device": {
          "id": "019a6b2f-793e-807b-8001-444556430001",
          "version": 2,
          "title": "Truck 01",
          "status": { "code": "awaiting_connection" },
          "identifiers": [
            { "type": "IMEI", "value": "356307042772396" }
          ],
          "activation": {
            "phone": "4915112345678",
            "apn": { "name": "internet.example.net", "user": "iot" },
            "activatedAt": "2026-09-30T09:12:41Z"
          }
        },
        "activationSms": "QUEUED"
      }
    }
  }
}
```

The device exists, holds its IMEI, and is `awaiting_connection`. `activationSms` says that the platform queued the SMS, not that the SMS arrived. `activation` shows what was sent, without the password.

Key fields:

* `identifier` is the IMEI for this model: exactly 15 digits. It becomes the `IMEI` identifier of the device.
* `phone` is 5 to 20 digits, with no `+`, spaces, or dashes.
* `apn.name` is 1 to 40 characters of letters, digits, `.`, `_`, or `-`. `apn.user` and `apn.password` are optional and at most 40 characters each, with `@` allowed too.
* `title` is optional. Without it, or when it's blank, the API names a new device after the model and the identifier, for example, `FMB003 356307042772396`.
{% endstep %}

{% step %}
### Activate the other devices in one request

A `bdr` block runs one mutation at a time, so give each device its own aliased `bdr` block. See [Aliases](../../graphql-basics/graphql-tips-and-patterns.md#aliases) to learn how aliases work. The root fields run in the order you write them:

```graphql
mutation ActivateShipment {
  truck02: bdr {
    deviceActivate(input: {
      modelId: "019a6b2f-793e-807b-8001-43444d4c0005"
      title: "Truck 02"
      identifier: "356307042772404"
      phone: "4915112345697"
      apn: { name: "internet.example.net", user: "iot", password: "iot" }
    }) {
      device { id title status { code } }
      activationSms
    }
  }
  truck03: bdr {
    deviceActivate(input: {
      modelId: "019a6b2f-793e-807b-8001-43444d4c0005"
      title: "Truck 03"
      identifier: "356307042772412"
      phone: "4915112345670"
      apn: { name: "internet.example.net", user: "iot", password: "iot" }
    }) {
      device { id title status { code } }
      activationSms
    }
  }
}
```

Response:

```json
{
  "data": {
    "truck02": {
      "deviceActivate": {
        "device": { "id": "019a6b2f-793e-807b-8001-444556430002", "title": "Truck 02", "status": { "code": "awaiting_connection" } },
        "activationSms": "QUEUED"
      }
    },
    "truck03": {
      "deviceActivate": {
        "device": { "id": "019a6b2f-793e-807b-8001-444556430003", "title": "Truck 03", "status": { "code": "awaiting_connection" } },
        "activationSms": "QUEUED"
      }
    }
  }
}
```

When one activation fails, the others still run. The failed alias holds `null`, and its error names the alias in `path`, for example `["truck03", "deviceActivate"]`. Read `errors` and `activationSms` for every alias before you treat the batch as done.
{% endstep %}

{% step %}
### Correct a wrong phone number

Truck 02 doesn't connect within 2 minutes. The administrator finds that its phone number ends in 79 on the SIM card, not 97 as typed. Run the activation again with the same IMEI and the corrected number. The device is still `awaiting_connection`, so the call attaches to it:

```graphql
mutation CorrectPhone {
  bdr {
    deviceActivate(input: {
      modelId: "019a6b2f-793e-807b-8001-43444d4c0005"
      identifier: "356307042772404"
      phone: "4915112345679"
      apn: { name: "internet.example.net", user: "iot", password: "iot" }
    }) {
      device {
        id
        version
        title
        status { code }
        activation {
          phone
          activatedAt
        }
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
      "deviceActivate": {
        "device": {
          "id": "019a6b2f-793e-807b-8001-444556430002",
          "version": 3,
          "title": "Truck 02",
          "status": { "code": "awaiting_connection" },
          "activation": {
            "phone": "4915112345679",
            "activatedAt": "2026-09-30T10:03:15Z"
          }
        }
      }
    }
  }
}
```

The same device came back: the `id` didn't change, `version` moved on, and `title` stayed because the input didn't send one. `activation.phone` holds the corrected number, `activatedAt` is the time of the re-run, and the SMS was queued again. Send the APN password again on every re-run, because the API doesn't keep it.

A wrong IMEI can't be corrected this way. A re-run with another IMEI and the same phone number fails with `DUPLICATE` on `input.phone`, because the phone number still belongs to the first device, and nothing is created. Delete the device with the wrong IMEI first, then activate again.
{% endstep %}

{% step %}
### Resend a lost SMS

Truck 03 has the right number but doesn't connect within 2 minutes either: it didn't receive the SMS. Run the activation again with the same input. Nothing changes on the device except `activatedAt` and `version`, and the SMS is queued once more:

```graphql
mutation ResendSettings {
  bdr {
    deviceActivate(input: {
      modelId: "019a6b2f-793e-807b-8001-43444d4c0005"
      identifier: "356307042772412"
      phone: "4915112345670"
      apn: { name: "internet.example.net", user: "iot", password: "iot" }
    }) {
      device {
        id
        status { code }
        activation { activatedAt }
      }
      activationSms
    }
  }
}
```

Response:

```json
{
  "data": {
    "bdr": {
      "deviceActivate": {
        "device": {
          "id": "019a6b2f-793e-807b-8001-444556430003",
          "status": { "code": "awaiting_connection" },
          "activation": { "activatedAt": "2026-09-30T10:05:02Z" }
        },
        "activationSms": "QUEUED"
      }
    }
  }
}
```

`activationSms` is `QUEUED` again, so the SMS is in the queue. The value doesn't say whether the SMS left the platform or reached the device.
{% endstep %}

{% step %}
### List the devices that are still waiting to connect

The platform moves a device to `active` when it admits the first message from it. Nothing notifies you, so list the devices that are still `awaiting_connection`, with the status ID from the prerequisites:

```graphql
query WaitingToConnect {
  bdr {
    devices(
      filter: { statusIds: ["019a6b2f-793e-807b-8001-434453540002"] }
      first: 50
    ) {
      nodes {
        id
        title
        activation {
          phone
          activatedAt
        }
      }
      total {
        count
      }
    }
  }
}
```

Response, 10 minutes after the re-runs:

```json
{
  "data": {
    "bdr": {
      "devices": {
        "nodes": [
          {
            "id": "019a6b2f-793e-807b-8001-444556430003",
            "title": "Truck 03",
            "activation": { "phone": "4915112345670", "activatedAt": "2026-09-30T10:05:02Z" }
          }
        ],
        "total": { "count": 1 }
      }
    }
  }
}
```

Truck 01 and Truck 02 connected and left the list. Truck 03 is still waiting after the resend, so the problem is on the device side: the SIM card, its data plan, or the power. The list is ordered by title. It's the same `devices` query as everywhere else, so combine `statusIds` with `identifierContains` or `titleContains` to find one device.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
Three GPS devices were activated in your workspace, one phone number was corrected, one SMS was resent, and the list of devices still waiting to connect tells you where to look next. Every call acted in the workspace named by your token.
{% endhint %}

## Activation with manual setup

With manual setup, you enter the server address, the port, and the APN on the device yourself, and the platform sends no SMS. Use it when you configure devices before you install them, or when the SIM card can't receive SMS.

### Server address for manual setup

Read the server address before you activate, so that you can configure the device first. `deviceActivationServer` accepts the ID of the model that you activate:

```graphql
query ActivationServer {
  bdr {
    deviceActivationServer(modelId: "019a6b2f-793e-807b-8001-43444d4c0005") {
      host
      port
    }
  }
}
```

Response:

```json
{
  "data": {
    "bdr": {
      "deviceActivationServer": {
        "host": "gps.example.com",
        "port": 47776
      }
    }
  }
}
```

`host` is a host name or an IP address, and `port` is a TCP port. The port is the port of the model's protocol, so models of different vendors can return different ports. Enter both on the device, together with the APN of the carrier.

The query returns `null` when your installation of Navixy publishes no server address. Then you can't set up a device by hand: use automatic setup, or ask the people who run your installation. A model that isn't supported fails with `VALIDATION_ERROR` on `modelId`, as in `deviceActivate`. The query needs the right to create devices.

### Device activation without a phone number

Send `setup: MANUAL`. The phone number and the APN settings are optional, so this device is activated with its IMEI only:

```graphql
mutation ActivateManually {
  bdr {
    deviceActivate(input: {
      setup: MANUAL
      modelId: "019a6b2f-793e-807b-8001-43444d4c0005"
      title: "Truck 04"
      identifier: "356307042772420"
    }) {
      device {
        id
        status { code }
        activation {
          setup
          phone
          apn { name }
          server { host port }
          activatedAt
        }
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
      "deviceActivate": {
        "device": {
          "id": "019a6b2f-793e-807b-8001-444556430004",
          "status": { "code": "awaiting_connection" },
          "activation": {
            "setup": "MANUAL",
            "phone": null,
            "apn": null,
            "server": { "host": "gps.example.com", "port": 47776 },
            "activatedAt": "2026-09-30T11:20:07Z"
          }
        }
      }
    }
  }
}
```

The device is `awaiting_connection`, and nothing was sent to it. `activation.server` returns the same address as `deviceActivationServer`, so you can read the address from the device later. The port follows the model of the device: after `deviceUpdate` changes the model, `activation.server` returns the port of the new model. It's `null` when your installation publishes no address, or when the platform doesn't know the protocol of the device's model.

If you know the phone number or the APN settings, send them too. `deviceActivate` checks their format and stores them, and the [`search` filter](managing-device-records-and-identifiers.md#filtering) then finds the device by its phone number. A phone number that another device has fails with `DUPLICATE` on `input.phone`, as with automatic setup.

The platform can't read the settings of the device. The device stays `awaiting_connection` until its first message arrives, and then it becomes `active`. You don't need to run the activation again: list the devices that are still waiting, as in the [last step of the scenario](#list-the-devices-that-are-still-waiting-to-connect).

## Related operations

**Read the activation of one device.** `device(id:)` returns `activation` with how the device receives its settings (`setup`), the phone number, the APN name and user, the server address for manual setup (`server`), and `activatedAt`. With manual setup, `phone` and `apn` are `null` when the activation didn't send them. The field is `null` for a device created with `deviceCreate` that was never activated. For a device of another workspace, `device` itself returns `null`.

**Rename a device.** Once the device is active, change its title with `deviceUpdate`. Send the `version` from your last read, so a concurrent change isn't overwritten. See [Managing device records and identifiers](managing-device-records-and-identifiers.md#update-a-device).

**Find every activated device.** Filter `devices` by the status of your choice. The four built-in statuses are `not_activated`, `awaiting_connection`, `active`, and `inactive`. Only `deviceActivate` sets `awaiting_connection`, and only the platform sets `active`.

**Retire a device.** `deviceDelete` hides the device and detaches it from the assets that used it. A required `DEVICE` field that holds the device, or an IoT Logic flow that lists it in a workspace that has IoT Logic, refuses the delete with `IN_USE`; see [Deleting a device](managing-device-records-and-identifiers.md#deleting-a-device). The identifier and the phone number of the deleted device become available again, so you can activate the same hardware again, in this workspace or in another one.

## Error handling

The activation operations return errors in the shared format. See [Error handling](../../error-handling.md) for the response structure and the general codes.

| Code                | When it occurs                                                                                                                                                                                                | Resolution                                                                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `PERMISSION_DENIED` | The API couldn't tell which workspace the request acts in, or your roles don't allow creating devices. Attaching to an existing device also needs the right to update it. `deviceActivationPhoneAvailable` needs the right to read devices too. `deviceActivationServer` needs the right to create devices. | Request a token issued for the workspace, or ask an administrator of your organization for a role that reads, creates, and updates devices.             |
| `VALIDATION_ERROR`  | `identifier` doesn't fit the model (15 digits for an IMEI, 6 to 10 digits for the serial number of a Suntech model, 1 to 64 characters for an NGP device, and the formats in [How activation works](#how-activation-works) for the other models), `phone` isn't 5 to 20 digits, `apn.name` breaks its format, or the model isn't supported. Or `setup` is `AUTOMATIC`, the default, and the input has no `phone` (`input.phone`) or no `apn` (`input.apn.name`). `field` names the argument. | Read `field` and `detail` and correct the value. Pick the model from `deviceModels(filter: { supported: true })`. To activate without a phone number or APN, send `setup: MANUAL`. |
| `NOT_FOUND`         | `modelId` names no model.                                                                                                                                                                                     | Send the `id` as `deviceModels` returned it.                                                                                                           |
| `DUPLICATE`         | The IMEI belongs to a device that is `active` or `inactive`, or to a device of another workspace (`input.identifier`). Or a `SERIAL_NUMBER` or `CUSTOM` identifier belongs to any device that isn't deleted (`input.identifier`). Or the phone number belongs to another device (`input.phone`).   | Check the IMEI and the phone number against the SIM card and the device label. For a wrong IMEI on an existing record, delete that record first.       |

Activating with a model that the platform doesn't support returns this error:

```json
{
  "errors": [{
    "message": "Device model 'gl300' is not supported by the platform",
    "path": ["bdr", "deviceActivate"],
    "extensions": {
      "type": "https://api.navixy.com/errors/validation",
      "title": "Validation Error",
      "status": 400,
      "detail": "Device model 'gl300' is not supported by the platform",
      "instance": "/graphql",
      "code": "VALIDATION_ERROR",
      "field": "input.modelId",
      "traceId": "0af7651916cd43dd8448eb211c80319c",
      "timestamp": "2026-09-30T10:45:00Z"
    }
  }],
  "data": { "bdr": { "deviceActivate": null } }
}
```

### How to handle an unsupported model

Read `field`: `input.modelId` means that the model exists but isn't supported. List the supported models with `deviceModels(filter: { supported: true })` and pick the one that matches the hardware. If your hardware isn't in that list, the platform can't activate it. Register it with `deviceCreate` instead and configure it by other means.

Activating a second device with a phone number that is already in use returns this error:

```json
{
  "errors": [{
    "message": "A device with this phone number is already registered",
    "path": ["bdr", "deviceActivate"],
    "extensions": {
      "type": "https://api.navixy.com/errors/duplicate",
      "title": "Duplicate Entry",
      "status": 409,
      "detail": "A device with this phone number is already registered",
      "instance": "/graphql",
      "code": "DUPLICATE",
      "field": "input.phone",
      "traceId": "0af7651916cd43dd8448eb211c80319c",
      "timestamp": "2026-09-30T10:45:00Z"
    }
  }],
  "data": { "bdr": { "deviceActivate": null } }
}
```

### How to handle a duplicate phone number

Find the device that has the number with `devices(filter: { search: "<phone number>" })`: `search` matches the activation phone number of a device too. An empty result means that the device with this number belongs to another workspace or that your role can't read it. If that record has the wrong IMEI, delete it and activate again. If the number is really shared, the SIM card is in the wrong device.

## See also

* [Getting started](../../getting-started.md): The shortest path from a token to one activated device.
* [Emulating a device](emulating-a-device.md): Test your integration with a virtual device when you have no GPS device.
* [Managing device records and identifiers](managing-device-records-and-identifiers.md): Update and delete devices, and manage their identifiers.
* [Creating assets and assigning devices](creating-assets-and-assigning-devices.md): Link the activated devices to the vehicles they track.
* [Devices](../api-reference/devices/README.md): Every device operation and type, including `deviceActivate` and `DeviceActivation`.
* [Error handling](../../error-handling.md): The error format, every error code, and how to handle each one.
