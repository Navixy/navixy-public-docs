---
description: >-
  Lock and unlock an electronic lock through Navixy GraphQL API, receive the
  lock's answer, and check whether it's locked now.
tags:
  - guide
  - beta
---

# Locking and unlocking a device

An electronic lock is a GPS device that also locks a door or a container. This guide shows how to add lock and unlock buttons to your app. You will read the lock's state, open a stream that receives the lock's answer, send the command, and check the result.

The guide uses 2 parts of the API. The `deviceSetLock` mutation of Business Data Repository sends the command. [Tracking](../../tracking/README.md) returns the lock's answer and its state.

## Prerequisites

You need the following:

* An access token for the workspace, with a role that reads and updates devices. The workspace also needs Tracking. See [Authentication](../../authentication/README.md) for how to get a token.
* An electronic lock that is activated and sends data. See [Activating a device](activating-a-device.md).
* A lock model that has a lock command. See the **GraphQL API** column in [Supported electronic locks](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/device-management/electronic-locks/supported-locks).

More models can get a lock command later, so don't store a list of models in your app. Send the command, and handle `COMMAND_NOT_SUPPORTED`, which `deviceSetLock` returns for any other model that is online. Such a lock can still report its state in the `locked` reading. To send it a command, use a flow in IoT Logic: see [Electronic locks](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/device-management/electronic-locks).

## How locking works

A lock command has 2 results, and they arrive at different times:

1. `deviceSetLock` returns `commandId` immediately. It means that the command is in the queue, not that the lock has moved.
2. The lock's answer arrives later in Tracking, as a [`TrackingEvent`](../../tracking/api-reference/state/README.md#trackingevent) with the same `commandId`. The `text` field contains the answer.

The state of the lock is a separate value: the `locked` reading of the device. It's `true` when the lock is locked and `false` when it's unlocked. The reading changes when the lock reports its new state, which can be later than the answer. Some models can also report that their state is unknown. The value is then a `TrackingClearedValue`, and the response has no `boolValue`.

These rules apply to the command:

* The device must be `ONLINE`. Otherwise, `deviceSetLock` returns `DEVICE_OFFLINE` and doesn't queue the command. See [Connectivity and motion thresholds](../../tracking/guides/building-a-live-fleet-map.md#connectivity-and-motion-thresholds).
* The command is sent once. Nothing sends it again if it's lost.
* A command waits in the queue for up to 1 hour. If the lock disconnects right after your request, the command can reach it when it connects again within that hour.
* The next command waits while the lock hasn't answered the previous one. The length of the wait depends on the vendor. For an HHD lock, it's up to 1 minute.
* If you send the same command again while the first one is still waiting, you get the same `commandId`, and the lock gets one command.

{% hint style="warning" %}
Some locks, such as HHD, can work in a short-connection mode, in which they disconnect right after each report. In this mode, the lock can be `ONLINE`, but the command doesn't reach it. Set the lock to stay connected between its reports.
{% endhint %}

## Example scenario: A dispatcher unlocks a trailer at the warehouse

TransLog GmbH has an HHD G-300N lock on a trailer. The trailer arrives at the customer's warehouse, and the dispatcher unlocks it from the company's app.

{% stepper %}
{% step %}
### Read the state of the lock

Check that the lock is online and locked. Send this request:

```bash
curl -L \
  --request POST \
  --url 'https://nvx4.<REGION>.navixy.com/api/graphql' \
  --header 'Authorization: Bearer <ACCESS_TOKEN>' \
  --header 'Content-Type: application/json' \
  --data '{
    "query": "query LockState($deviceId: ID!) { tracking { deviceState(deviceId: $deviceId) { connectivity { status lastReceivedAt } readings(codes: [\"locked\"]) { code updatedAt value { ... on TrackingBoolValue { boolValue } } } } } }",
    "variables": { "deviceId": "019a6b2f-793e-807b-8001-444556430021" }
  }'
```

Response:

```json
{
  "data": {
    "tracking": {
      "deviceState": {
        "connectivity": {
          "status": "ONLINE",
          "lastReceivedAt": "2026-12-29T09:14:32.000Z"
        },
        "readings": [
          {
            "code": "locked",
            "updatedAt": "2026-12-29T09:14:31.000Z",
            "value": { "boolValue": true }
          }
        ]
      }
    }
  }
}
```

The lock is online and locked. If `readings` is empty, Navixy has no stored lock state for this device.
{% endstep %}

{% step %}
### Subscribe to the lock's answer

Open the stream before you send the command, so that your app is ready when the answer arrives. Subscriptions use a different connection from queries: see [Connect to the subscription endpoint](../../tracking/guides/building-a-live-fleet-map.md#connect-to-the-subscription-endpoint).

```graphql
subscription LockAnswers($deviceId: ID!) {
  trackingDeviceStates(
    input: {
      deviceIds: [$deviceId]
      readingCodes: ["locked"]
      eventCodes: null
    }
  ) {
    changes {
      deviceId
      state {
        readings {
          code
          updatedAt
          value {
            ... on TrackingBoolValue {
              boolValue
            }
          }
        }
        lastEvents {
          commandId
          text
          occurredAt
        }
      }
    }
  }
}
```

Variables:

```json
{
  "deviceId": "019a6b2f-793e-807b-8001-444556430021"
}
```

Parameters:

* `deviceIds`: The locks to follow.
* `readingCodes`: The readings to receive. `locked` is the state of the lock.
* `eventCodes`: Send `null` to receive every event. The default is an empty list, which delivers no events. The lock's answer can have no event code, so a list of codes can leave it out.

The first message contains the current state of the lock. Keep the stream open.
{% endstep %}

{% step %}
### Send the unlock command

Call `deviceSetLock` with `locked: false`:

```graphql
mutation Unlock($input: DeviceSetLockInput!) {
  bdr {
    deviceSetLock(input: $input) {
      commandId
    }
  }
}
```

Variables:

```json
{
  "input": {
    "deviceId": "019a6b2f-793e-807b-8001-444556430021",
    "locked": false
  }
}
```

Parameters:

* `deviceId`: The ID of the lock.
* `locked`: `false` unlocks, and `true` locks.

Response:

```json
{
  "data": {
    "bdr": {
      "deviceSetLock": {
        "commandId": "01a2c16a-2967-8000-801f-44434d440001"
      }
    }
  }
}
```

Save `commandId`, and show in your app that the command is in progress.
{% endstep %}

{% step %}
### Match the answer to the command

The lock's answer arrives in the stream. Find the event in `lastEvents` whose `commandId` is the one that you saved:

```json
{
  "data": {
    "trackingDeviceStates": {
      "changes": [
        {
          "deviceId": "019a6b2f-793e-807b-8001-444556430021",
          "state": {
            "readings": [
              {
                "code": "locked",
                "updatedAt": "2026-12-29T09:14:31.000Z",
                "value": { "boolValue": true }
              }
            ],
            "lastEvents": [
              {
                "commandId": "01a2c16a-2967-8000-801f-44434d440001",
                "text": "Parameter: 24 success",
                "occurredAt": "2026-12-29T09:15:06.000Z"
              }
            ]
          }
        }
      ]
    }
  }
}
```

The `text` is the answer of the lock, and its format depends on the vendor. An HHD lock answers `Parameter: 24` and a result: `success`, `fail`, `error`, or `not support`. For other vendors, show the text as it is.

In this message, `locked` is still `true`, because the lock accepted the command but hasn't reported its new state yet.
{% endstep %}

{% step %}
### Wait for the new state

The next report of the lock changes the reading:

```json
{
  "data": {
    "trackingDeviceStates": {
      "changes": [
        {
          "deviceId": "019a6b2f-793e-807b-8001-444556430021",
          "state": {
            "readings": [
              {
                "code": "locked",
                "updatedAt": "2026-12-29T09:15:31.000Z",
                "value": { "boolValue": false }
              }
            ],
            "lastEvents": [
              {
                "commandId": "01a2c16a-2967-8000-801f-44434d440001",
                "text": "Parameter: 24 success",
                "occurredAt": "2026-12-29T09:15:06.000Z"
              }
            ]
          }
        }
      ]
    }
  }
}
```

Compare `updatedAt` with the time of the command. A `locked` value that is older than the command doesn't show its result.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
The trailer is unlocked, and your app shows it from the lock's own report. To lock the trailer again, send the same mutation with `locked: true`.
{% endhint %}

## Error handling

`deviceSetLock` returns errors in the shared format. See [Error handling](../../error-handling.md) for the response structure and the general codes.

| Code | When it occurs | How to resolve |
| --- | --- | --- |
| `DEVICE_OFFLINE` | The lock isn't `ONLINE`. The command isn't queued. | Wait until `connectivity.status` is `ONLINE`, and send the command again. |
| `COMMAND_NOT_SUPPORTED` | The lock's model has no lock command. | Don't retry. Hide the lock buttons for this device. |
| `NOT_FOUND` | No device with this ID exists in the workspace, or your role doesn't let you see it. | Check `deviceId` and the workspace of your token. |
| `PERMISSION_DENIED` | Your role doesn't let you read and update devices. | Ask your organization's administrator for a role that does. |
| `PRODUCT_DISABLED` | The workspace doesn't have Tracking. The operations that read the lock's state and answer return this error. | Ask your organization's administrator to enable Tracking for the workspace. |
| `FAILED_PRECONDITION` | The command queue refused the command, for example, because it's full. | Read `detail` for the reason. Send the command again later. |
| `SERVICE_UNAVAILABLE` | The API can't reach the service that sends commands, or can't read the state of the device. | Wait before you retry, and wait longer after each refusal. |

A command to a lock that is offline returns this error:

```json
{
  "errors": [{
    "message": "Device 019a6b2f-793e-807b-8001-444556430021 is not online",
    "path": ["bdr", "deviceSetLock"],
    "extensions": {
      "type": "https://api.navixy.com/errors/device-offline",
      "title": "Device Offline",
      "status": 409,
      "detail": "Device 019a6b2f-793e-807b-8001-444556430021 is not online",
      "instance": "/graphql",
      "code": "DEVICE_OFFLINE",
      "traceId": "0af7651916cd43dd8448eb211c80319c",
      "timestamp": "2026-12-29T09:15:00Z"
    }
  }],
  "data": { "bdr": { "deviceSetLock": null } }
}
```

### How to handle a missing answer

A lock can accept a command and send no answer, or send the answer late. A late answer can have no `commandId`, so you can't match it to the command. If you already sent a second command, the late answer can have the `commandId` of the second one with some vendors. Wait for the result of one command before you send the next. The stream can also miss an answer: `lastEvents` contains only the latest events, and a newer event replaces the answer.

If no answer arrives within 1 minute, read the `locked` reading again. The value from `deviceState` can be older than the value in the stream, so check that its `updatedAt` is later than the command. Don't send the opposite command until you know the state: the first command can still reach the lock within 1 hour.

## See also

* [Devices](../api-reference/devices/README.md#devicesetlock): Every field of `deviceSetLock`.
* [State streams](../../tracking/api-reference/state/streams.md#trackingdevicestates): Every field of `trackingDeviceStates`.
* [Live state](../../tracking/api-reference/state/README.md): Device state, connectivity, and events.
* [Building a live fleet map](../../tracking/guides/building-a-live-fleet-map.md): Show the state of all your assets on a map.
