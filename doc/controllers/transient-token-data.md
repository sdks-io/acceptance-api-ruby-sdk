# Transient Token Data

```ruby
transient_token_data_api = client.transient_token_data
```

## Class Name

`TransientTokenDataApi`

## Methods

* [Get Transaction for Transient Token](../../doc/controllers/transient-token-data.md#get-transaction-for-transient-token)
* [Get Payment Credentials for Transient Token](../../doc/controllers/transient-token-data.md#get-payment-credentials-for-transient-token)


# Get Transaction for Transient Token

Retrieve the data captured by Unified Checkout. This API is used to retrieve the detailed data represented by the Transient Token. This API will not return PCI payment data (PAN). Include the Request ID in the GET request to retrieve the transaction details.

```ruby
def get_transaction_for_transient_token(transient_token)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transient_token` | `String` | Template, Required | Transient Token returned by the Unified Checkout application. |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
transient_token = 'transientToken6'

result = transient_token_data_api.get_transaction_for_transient_token(transient_token)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | The specified resource not found in the system. | `APIException` |
| 500 | Unexpected server error | `APIException` |


# Get Payment Credentials for Transient Token

Retrieve the Payment data captured by Unified Checkout. This API is used to retrieve the detailed data represented by the Transient Token. This API will return PCI payment data captured by the Unified Checkout platform.

```ruby
def get_payment_credentials_for_transient_token(payment_credentials_reference)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_credentials_reference` | `String` | Template, Required | The paymentCredentialsReference field contained within the Transient token returned from a successful Unified Checkout transaction |

## Response Type

**200**: Retrieved payment credentials reference

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type `Mixed`.

## Example Usage

```ruby
payment_credentials_reference = 'paymentCredentialsReference6'

result = transient_token_data_api.get_payment_credentials_for_transient_token(payment_credentials_reference)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | The specified resource not found in the system. | `APIException` |
| 500 | Unexpected server error | `APIException` |

