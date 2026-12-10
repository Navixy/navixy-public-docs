---
noIndex: true
description: >-
  Ask App Gateway whether the person who uses your Marketplace application may do an action, and which items that person may act on.
tags:
  - fundamentals
  - preview
---

# Access checks

An access check tells your application what the person who uses it may do in the workspace. Your application's GraphQL requests are limited by its own access rights, not by the person's roles. So your application asks App Gateway about the person, and shows the person only what they may use.

This page explains the 2 access check operations, their rules, and their errors. It's for developers who build applications for Marketplace. Before you start, your application needs an application token and the person's viewer token. See [Person sign-in](person-sign-in.md).

## How access checks work

App Gateway has 2 operations for access checks:

| Operation | What it returns |
| --- | --- |
| `POST /v1/iam/check` | Whether the person may do what each check names: use a product, use a feature, or do an action on a data type or on one item. |
| `POST /v1/iam/allowed-items` | The items of one data type that the person may do one action on. |

The same rules apply to both operations:

* Send the application token in the `Authorization` header, and the person's viewer token in the `viewer_token` field of the body, unchanged.
* Name only the products, features, data types, and actions that are in your application's access rights. App Gateway refuses the whole request when one name is outside them.
* Don't store a result. A person's access can change at any time, so App Gateway marks every response with `Cache-Control: no-store`. Ask again when you need the result again.
* When App Gateway returns the status 503, treat the result as no.

{% hint style="warning" %}
TODO: add the list of the product, feature, data type, and action codes that a check can name. The OpenAPI specification lists it among the items that are still to come. Danil Zakharov can supply it.
{% endhint %}

## Check what a person may do

Send 1 to 50 checks in one request. The following request has 2 checks. The first asks whether the person has a feature. The second asks whether the person may update one device:

```bash
curl -L \
  --request POST \
  --url 'https://apps.example.com/v1/iam/check' \
  --header 'Authorization: Bearer <APPLICATION_TOKEN>' \
  --header 'Content-Type: application/json' \
  --data '{
    "viewer_token": "<VIEWER_TOKEN>",
    "checks": [
      {
        "product": "bdr",
        "feature": "geofences.edit"
      },
      {
        "product": "bdr",
        "resources": [
          { "resource": "devices", "action": "update" }
        ],
        "item": "0193f0c4-2b7e-8c1d-9a3f-5e6d7c8b9a20"
      }
    ]
  }'
```

Response:

```json
{
  "results": [
    {
      "product": "bdr",
      "feature": "geofences.edit",
      "allowed": true
    },
    {
      "product": "bdr",
      "resources": [
        { "resource": "devices", "action": "update" }
      ],
      "item": "0193f0c4-2b7e-8c1d-9a3f-5e6d7c8b9a20",
      "allowed": false
    }
  ]
}
```

A check has these fields:

| Field | Description |
| --- | --- |
| `product` | Required. The code of a product. With no other field, the check asks whether the person has any access to the product. |
| `feature` | Optional. The code of a feature of the product. |
| `resources` | Optional. 1 to 50 data types of the product. Each entry has `resource`, the code of the data type, and an optional `action`. Without `action`, the entry asks whether the person has any access to the data type. |
| `item` | Optional. The ID of one item. It limits the action on each data type in `resources` to this item. |

The response has one result for each check, in the order of the request. A result repeats the check and adds `allowed`. `allowed` is `true` only when everything that the check names is true for the person. It's `false` when no role of the person allows the check, and when the person is no longer a member of the workspace.

App Gateway refuses a request that breaks one of these rules:

* A check with `item` needs `resources`, and each entry in `resources` then needs an `action`.
* Leave an optional field out instead of sending it empty. A `null` value counts as a field that you left out.
* A check has no fields other than the 4 in the table.
* The request body can have up to 1 MiB.

The full request and responses are in [API reference](api-reference/README.md#post-v1-iam-check).

## List the items a person may act on

Use this operation to filter the items that your application read through the Navixy GraphQL API. The following request asks which devices the person may read:

```bash
curl -L \
  --request POST \
  --url 'https://apps.example.com/v1/iam/allowed-items' \
  --header 'Authorization: Bearer <APPLICATION_TOKEN>' \
  --header 'Content-Type: application/json' \
  --data '{
    "viewer_token": "<VIEWER_TOKEN>",
    "product": "bdr",
    "resource": "devices",
    "action": "read"
  }'
```

Response:

```json
{
  "product": "bdr",
  "resource": "devices",
  "action": "read",
  "all": false,
  "items": [
    "0193f0c4-2b7e-8c1d-9a3f-5e6d7c8b9a20",
    "0193f0c4-2b7e-8c1d-9a3f-5e6d7c8b9a21"
  ]
}
```

The request has exactly 4 fields, and all of them are required: `viewer_token`, `product`, `resource`, and `action`.

The response repeats `product`, `resource`, and `action`, and adds these fields:

| Field | Description |
| --- | --- |
| `all` | `true` when the person may do the action on every item of the data type. Then the response has no list. |
| `items` | The IDs of the items that the person may act on, when `all` is `false`. An empty list means that the person may act on no item. |

A person who isn't a member of the workspace gets `all` as `false` and an empty list.

The full request and responses are in [API reference](api-reference/README.md#post-v1-iam-allowed-items).

### When the list is too large

This operation has no pagination. When the list is larger than 4 MiB, which is about 100,000 IDs, App Gateway returns the status 502 with the code `upstream_error`. The same request returns the same error again, so don't retry it.

For a data type with that many items, check only the items that the person is about to see. Send them to `POST /v1/iam/check`, one check for each item, with `resources` and `item`. One request has up to 50 checks.

{% hint style="warning" %}
TODO: nobody has sent the requests on this page yet. The examples come from the OpenAPI specification, because the test stand has no application with a token. Danil Zakharov can supply a sample application on the test stand.
{% endhint %}

## Access check errors

Both operations return errors in the format of the other App Gateway paths: a JSON body with a code and a message. See [API reference](api-reference/README.md).

| Code | When it occurs | How to resolve |
| --- | --- | --- |
| `invalid_request` | The body breaks a rule of the request: a missing or unknown field, an empty value, a wrong type, or more than 50 checks. | Fix the request. Don't retry it unchanged. |
| `check_not_in_grant` | A check names a product, a feature, a data type, or an action outside your application's access rights. | See [How to handle a check outside the access rights](#how-to-handle-a-check-outside-the-access-rights). |
| `viewer_token_invalid` | The viewer token is invalid or expired, or it names another workspace or installation. | Sign the person in again. Don't show the person that they have no access. |
| `installation_disabled` | Your installation isn't enabled. | Wait for the `enabled` lifecycle call. |
| `token_invalid` | The request has no application token, or the token isn't valid in this region. | Get a new application token. |
| `payload_too_large` | The body is larger than 1 MiB. | Send fewer checks in one request. |
| `unsupported_media_type` | The body isn't JSON in UTF-8. | Send the header `Content-Type: application/json`. |
| `rate_limited` | Your installation sent too many requests. | Wait for the number of seconds in the `Retry-After` header. |
| `upstream_error` | App Gateway got a response that it couldn't use, or the list of items is too large. | For a list, see [When the list is too large](#when-the-list-is-too-large). |
| `upstream_unavailable` | App Gateway couldn't get the result this time. | Treat the result as no, and ask again later. |

The following response is a `check_not_in_grant` error:

```json
{
  "error": {
    "code": "check_not_in_grant",
    "message": "checks[0].resources[1].action"
  }
}
```

### How to handle a check outside the access rights

The `message` field names each part of the request that is outside your application's access rights, as a path. In the example, the path is the `action` of the second entry in `resources` of the first check. App Gateway refuses the whole request, also the checks that are inside the access rights.

Remove that part from the request. If your application needs the check, add the product, feature, data type, or action to its access rights in a new version. A Marketplace administrator then agrees to the new rights in each workspace.

## See also

* [Person sign-in](person-sign-in.md): Learn how your application gets the viewer token.
* [API reference](api-reference/README.md): Read the full request and response of each App Gateway operation.
* [App Gateway](README.md): Learn what App Gateway does and how your application works with it.
