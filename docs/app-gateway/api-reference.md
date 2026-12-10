---
noIndex: true
description: >-
  App Gateway API reference: the error format, the limits, and every operation with its request and responses.
tags:
  - reference
  - preview
---

# API reference

This page is the reference of the App Gateway operations: the error format, the limits, and each operation with its request and responses. It's for developers who build applications for Marketplace. For what the operations are for, start with [App Gateway](README.md).

The base address is the `app_gateway_url` of the `installed` call. Each region has its own address. The operations under `/v1` and `POST /signin/token` need your installation's application token in the `Authorization` header.

The operation blocks on this page come from the [OpenAPI specification of App Gateway](reference/app-gateway-openapi.yaml).

{% hint style="warning" %}
TODO: the operation blocks don't work until the specification is added to GitBook under the name `app-gateway`. The specification is a copy of `contracts/openapi/app-gateway-openapi.yaml` from the Marketplace repository, at commit 366e895 of 2026-12-09. It describes itself as a preview that Navixy hasn't published. Sofia Shcherbakova decides how the specification reaches GitBook and how the copy stays up to date.
{% endhint %}

## Error format

Every error has the same JSON body, except the pages that the sign-in shows to a person:

```json
{
  "error": {
    "code": "token_invalid",
    "message": "An application token of this zone is required in Authorization: Bearer"
  }
}
```

| Field | Description |
| --- | --- |
| `code` | A code that doesn't change. Your application can decide what to do by this code. |
| `message` | A text in English for the developer. It can change, so don't compare it in code. |

Every operation can return these codes. Each operation below lists its own codes too.

| Code | Status | When it occurs | How to resolve |
| --- | --- | --- | --- |
| `token_invalid` | 401 | The request has no application token, or the token isn't valid in this region. | Get a new application token. |
| `rate_limited` | 429 | Your installation sent too many requests. | Wait for the number of seconds in the `Retry-After` header. |
| `upstream_unavailable` | 503 | App Gateway couldn't finish the request this time. | Wait for the number of seconds in the `Retry-After` header, and then retry. |
| `upstream_error` | 502 | App Gateway got a response that it couldn't use. | Don't retry at once. |
| `payload_too_large` | 413 | The request body is larger than the limit of the operation. | Send a smaller body. |
| `unsupported_media_type` | 415 | The request body isn't JSON in UTF-8. | Send the header `Content-Type: application/json`. |
| `method_not_allowed` | 405 | The path doesn't accept this HTTP method. | Use the method that the operation names. |
| `not_found` | 404 | App Gateway has no such path. | Check the path. |
| `internal_server_error` | 500 | App Gateway failed. | Retry later. |

Retry a request only after the status 429 or 503, and only after the time in its `Retry-After` header.

Your application can get a code that this page doesn't list, because a later version can add codes. Handle an unknown code as a failed request.

## Limits

| Limit | Value |
| --- | --- |
| Request rate | 20 requests a second for each installation. Above it, App Gateway can return `rate_limited`. |
| Requests in progress | 4 requests of one installation on one path. Above it, App Gateway can return `upstream_unavailable` at once. |
| Time for a response | 10 seconds. Then App Gateway returns `upstream_unavailable`. |
| Request body | 1 MiB. `POST /signin/token` accepts up to 4 KiB. |

## Installation

{% openapi-operation spec="app-gateway" path="/v1/console/installation" method="get" %}
[OpenAPI app-gateway](reference/app-gateway-openapi.yaml)
{% endopenapi-operation %}

## Application token

Your application sends this request to the `token_endpoint` of the `installed` call, not to App Gateway.

{% openapi-operation spec="app-gateway" path="/realms/{realm}/protocol/openid-connect/token" method="post" %}
[OpenAPI app-gateway](reference/app-gateway-openapi.yaml)
{% endopenapi-operation %}

## Person sign-in

The steps are in [Person sign-in](person-sign-in.md).

{% openapi-operation spec="app-gateway" path="/signin" method="get" %}
[OpenAPI app-gateway](reference/app-gateway-openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="app-gateway" path="/signin/token" method="post" %}
[OpenAPI app-gateway](reference/app-gateway-openapi.yaml)
{% endopenapi-operation %}

## Access checks

The rules are in [Access checks](access-checks.md).

{% openapi-operation spec="app-gateway" path="/v1/iam/check" method="post" %}
[OpenAPI app-gateway](reference/app-gateway-openapi.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="app-gateway" path="/v1/iam/allowed-items" method="post" %}
[OpenAPI app-gateway](reference/app-gateway-openapi.yaml)
{% endopenapi-operation %}

{% hint style="warning" %}
TODO: add the blocks of `POST /v1/billing/usage` when applications can be paid, and of `POST /v1/bi/events` when the path is on in a region. The specification also describes the 4 lifecycle calls as webhooks. Decide whether [Lifecycle calls](lifecycle-calls/README.md) embeds them.
{% endhint %}
