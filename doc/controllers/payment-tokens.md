# Payment-Tokens

A payment-tokens is a service that is used for retrieving vault details or deleting vault id/payment method.

```ruby
payment_tokens_api = client.payment_tokens
```

## Class Name

`PaymentTokensApi`


# Retrieve or Delete Payment Token

This API can be used in two flavours - for retrieval or deletion of vault id.

```ruby
def retrieve_or_delete_payment_token(body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`Request`](../../doc/models/request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RetrieveOrDeletePaymentTokenResponse`](../../doc/models/retrieve-or-delete-payment-token-response.md).

## Example Usage

```ruby
body = Request.new

result = payment_tokens_api.retrieve_or_delete_payment_token(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2RetrievePaymentTokenGet400Response1Exception`](../../doc/models/pts-v2-retrieve-payment-token-get-400-response-1-exception.md) |
| 502 | Internal server error. | [`PtsV2RetrievePaymentTokenGet502Response1Exception`](../../doc/models/pts-v2-retrieve-payment-token-get-502-response-1-exception.md) |

