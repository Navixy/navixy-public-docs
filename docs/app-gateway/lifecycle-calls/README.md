---
noIndex: true
description: >-
  Learn which lifecycle calls Navixy sends to your application, what each call contains, and how your application responds and handles repeated calls.
tags:
  - fundamentals
  - reference
  - preview
---

# Lifecycle calls

A lifecycle call is an HTTPS request that Navixy sends to your application when its installation in a workspace changes. This page explains the 4 calls, what each one contains, and how your application responds. It's for developers who build applications for Marketplace.

## Which calls Navixy sends

Navixy sends a call when your application is added to a workspace, enabled, disabled, or removed:

| Call | When Navixy sends it | What it means for your application |
| --- | --- | --- |
| `installed` | A Marketplace administrator adds the application to a workspace, or Navixy issues a new installation secret. | The application is added to a workspace. The call contains the installation secret. |
| `enabled` | The application is enabled in Console hub. | The application is on for the workspace and can get an application token. |
| `suspended` | The application is disabled in Console hub. | The application is off for the workspace and can't get a new token. |
| `removed` | A Marketplace administrator removes the application, or the workspace is deleted. | The installation ended and the application has no access. The application may delete its own data about the installation. |

The switch in the hub applies at once. Navixy sends `enabled` and `suspended` when it changes, and doesn't wait for a response from your application.

## What a call contains

Each call is a POST request with a JSON body and the header `Navixy-Signature`. The following request is an `installed` call:

```http
POST /navixy HTTP/1.1
Host: app.example.com
Content-Type: application/json
Navixy-Signature: <SIGNATURE>

{
  "event": "installed",
  "installation_id": "5b0d7e3a-9c24-4f1b-8a6e-2d3c9f417b85",
  "generation": 1,
  "application_code": "fleet_report",
  "listing_version": "1.2.0",
  "organization_id": "c91e5a07-3d48-4b2f-a7c6-0e8b1f6d2a39",
  "workspace_id": "7a4f2c18-e5b9-4d03-9f61-b8a30c5e7d24",
  "installation_actor_id": "e2d86b41-0a7c-4c95-b3f8-6d19a4e07c52",
  "installation_secret": "<INSTALLATION_SECRET>",
  "token_endpoint": "https://auth.example.com/token",
  "graphql_endpoint": "https://api.example.com/graphql",
  "app_gateway_url": "https://apps.example.com",
  "occurred_at": "2026-12-01T10:00:00Z"
}
```

Response, when the application took the call:

```http
HTTP/1.1 200 OK
```

The body has these fields:

| Field | Description |
| --- | --- |
| `event` | The call: `installed`, `enabled`, `suspended`, or `removed`. |
| `installation_id` | The ID of the installation. It stays the same for one application in one workspace. |
| `generation` | A counter of the calls for this installation. See [In what order calls arrive](#in-what-order-calls-arrive). |
| `application_code` | The code of your application. Refuse a call with another code. |
| `listing_version` | The version of your application that the Marketplace administrator agreed to. |
| `organization_id` | The ID of the workspace's organization. |
| `workspace_id` | The ID of the workspace. |
| `installation_actor_id` | The ID of the actor that represents your installation in Navixy. Audit events show it. |
| `installation_secret` | The installation secret. It's only in the `installed` call. |
| `token_endpoint` | The address where your application exchanges the secret for an application token, in the workspace's region. It's only in the `installed` call. |
| `graphql_endpoint` | The address of the Navixy GraphQL API in the workspace's region. Your application sends its GraphQL requests there. It's only in the `installed` call. |
| `app_gateway_url` | The address of App Gateway in the workspace's region, for signing in people and for access checks. It's only in the `installed` call. |
| `occurred_at` | When Navixy created the call. |

Navixy sends the installation secret once and keeps no copy of it. Store the secret where only your application can read it.

Navixy signs every call, so your application can check that the call came from Navixy. Verify the signature in `Navixy-Signature` before you act on a call.

### Verify the signature

The header `Navixy-Signature` has a JWS in compact form with detached content ([RFC 7515, appendix F](https://www.rfc-editor.org/rfc/rfc7515#appendix-F)). Detached means that the header has the signature but not the body. The signature covers the exact bytes of the request body.

The algorithm is `EdDSA` with an Ed25519 key ([RFC 8037](https://www.rfc-editor.org/rfc/rfc8037)). The protected header of the JWS has these fields:

| Field | Description |
| --- | --- |
| `alg` | `EdDSA` |
| `kid` | The ID of the key that signed the call. |
| `iat` | When Navixy signed the call. |
| `exp` | When the signature expires: 300 seconds after `iat`. |
| `crit` | `iat` and `exp`. Your application must check both. |

To verify a call:

1. Refuse a protected header whose `alg` isn't `EdDSA`, or that has `jku`, `jwk`, `x5u`, `x5c`, or `b64`.
2. Refuse a protected header whose `crit` names a field other than `iat` and `exp`.
3. Find the key with the call's `kid` in the Navixy key set at `/.well-known/jwks.json`.
4. Verify the signature over the body bytes that you received, before you parse the body.
5. Refuse the call if the time is past `exp`, or if `iat` is in the future. Allow up to 30 seconds of difference between the clocks.
6. Refuse the call if its `application_code` isn't the code of your application.

Set the algorithm `EdDSA` in your JWS library, so that the header of a call can't choose another algorithm. A JWS library refuses a `crit` field that it doesn't know. Tell the library that your application checks `iat` and `exp`.

The key set is a JWK Set ([RFC 7517](https://www.rfc-editor.org/rfc/rfc7517)). Each key has `kty` `OKP`, `crv` `Ed25519`, `alg` `EdDSA`, and `use` `sig`. Accept only such a key.

A call never contains the address of the key set. Configure it in your application in advance. Each region has its own key set, and 2 regions can use the same `kid` for different keys.

You can cache the keys by region and `kid`. On each fetch, replace the cached keys of the region with the keys of the key set. For a `kid` that isn't in the cache, fetch the key set again, at most once a minute. The key set's response allows a cache of 5 minutes, with the header `Cache-Control: public, max-age=300`. Navixy publishes a new key at least 24 hours before it signs with it. After Navixy switches to a newer key, the old key stays in the key set for 7 days.

{% hint style="warning" %}
TODO: add the production address of the key set and an example of a verified call. On 2026-12-10, only the test stand published the key set. The OpenAPI specification says that Navixy hasn't published the addresses yet. Danil Zakharov can supply them.
{% endhint %}

### When a call doesn't pass the check

Respond with the status 401 to a call that fails one of the steps. Navixy doesn't send that call again.

Respond with the status 503 when your application can't check the signature now. This happens when it can't fetch the key set, or when the `kid` is still unknown after a new fetch. Navixy then repeats the call, as [How Navixy delivers a call](#how-navixy-delivers-a-call) describes.

The same signature can arrive more than once while it's valid, because the attempts of one delivery have the same signature. Don't refuse such a call as a repeated one. Use `generation` to find a call that you already handled.

## How your application responds

Respond to every call with an HTTP status. A 2xx status means that your application took the call. Any other status is a refusal, whatever the body says.

A 2xx response can have a JSON body with these fields. Both are optional:

| Field | Description |
| --- | --- |
| `state` | The state of your application, in your own words. Navixy writes it to a log and doesn't act on it. |
| `failure_code` | A code that matches `^[a-z0-9_.-]{1,80}$`. Navixy acts on `secret_missing` only and writes other codes to a log. |

Respond within 5 seconds, with a body of 4 KiB or less and headers of 16 KiB or less. If the body is larger, App Gateway drops all of it, and Navixy doesn't see your `failure_code`.

### Ask for a new secret

If your application never received its installation secret or lost it, ask for a new one in the response to any call except `removed`. Respond with a 2xx status and the failure code `secret_missing`. The following response asks for a new secret:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "failure_code": "secret_missing"
}
```

Navixy then issues a new secret and sends it in a new `installed` call. The old secret stops working at once. Navixy issues a new secret at most once an hour for an installation.

If an `installed` call isn't delivered, Navixy also issues a new secret and sends a new `installed` call later. It waits 1 hour after the first failed delivery, and then doubles the wait each time, up to 24 hours. It stops 7 days after the first failed delivery.

Navixy doesn't issue a new secret on its own in 2 cases:

* Your application responds to an `installed` call with a status other than 2xx.
* App Gateway refuses your lifecycle address, for example because it's on a private network.

In these cases, fix the cause, and then ask for a new secret. Use the `reissueInstallationSecret` mutation of the Marketplace GraphQL API, with the installation's ID. Only members of your application's organization can ask for it. If Navixy sent an `installed` call for the installation within the last hour, the new secret waits, and `reissueDueAt` in the response says until when. For a removed installation, the request fails with `INSTALLATION_REMOVED`.

{% hint style="warning" %}
TODO: the Marketplace GraphQL API is only on the test stand. Check the name of the request when it's on production.
{% endhint %}

## How Navixy delivers a call

Navixy builds and signs each call, and App Gateway delivers it to the lifecycle address of your application:

* App Gateway sends a POST request with the header `Content-Type: application/json`. It sends the bytes that Navixy signed, without a change.
* The lifecycle address must use HTTPS on port 443 and a public host, with no user name or password. App Gateway refuses to call an address on a private network. It doesn't follow redirects, so a 3xx status is a final response.
* Each attempt must finish within 5 seconds. App Gateway makes up to 3 attempts within 20 seconds, and waits 1 second and then 2 seconds between them. It retries after a connection failure, a timeout, the status 429, or a 5xx status. Any other status is final.
* When no attempt gets a final status, Navixy repeats the call after 30 seconds, and doubles the wait each time, for 10 minutes. Navixy repeats a `removed` call for 7 days.
* After a workspace updates your application to a new version, Navixy sends later calls to the lifecycle address of the new version. A call that was already waiting keeps the old address.
* Navixy doesn't send a failed `enabled` or `suspended` call again later. Console hub shows the failure until the application is enabled or disabled again. When your application may have missed a call, read its state with [`GET /v1/console/installation`](../api-reference/README.md#get-v1-console-installation).

{% hint style="warning" %}
TODO: the body fields, the timeouts, the retry counts, and the size limits come from the OpenAPI specification, which is a preview. Check them again when App Gateway is on production. Danil Zakharov can supply the current values.
{% endhint %}

## In what order calls arrive

Navixy sends the calls of one installation one at a time, in `generation` order. It sends the next call after the previous call has a final outcome.

A repeated call has the same body and the same `generation` as the first attempt, and a new signature. Handle a call only when its `generation` is higher than the last one that you handled. For a call with the same or a lower `generation`, respond as you responded before and change nothing. The counter continues when the application is added again after it was removed.

## See also

* [App Gateway](../README.md): Learn what App Gateway does and how your application works with it.
* [API reference](../api-reference/README.md): Read the error format, the limits, and each operation.
