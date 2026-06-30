# Void

A void cancels a payment or capture. A transaction can be voided only when Visa Acceptance has not already
submitted the capture to your processor. You cannot undo a void.

```ruby
void_api = client.void
```

## Class Name

`VoidApi`

## Methods

* [Void Payment](../../doc/controllers/void.md#void-payment)
* [Void Capture](../../doc/controllers/void.md#void-capture)
* [Void Refund](../../doc/controllers/void.md#void-refund)
* [Void Credit](../../doc/controllers/void.md#void-credit)
* [Mit Void](../../doc/controllers/void.md#mit-void)


# Void Payment

Void a Payment API is only used, if you have requested Authorization and Capture together in [/pts/v2/payments]( API call. Include the payment ID in the POST request to cancel the payment.

```ruby
def void_payment(id,
                 body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The payment ID returned from a previous payment request. |
| `body` | [`VoidPaymentRequest`](../../doc/models/void-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2PaymentsVoidsPost201Response`](../../doc/models/pts-v2-payments-voids-post-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = VoidPaymentRequest.new(
  client_reference_information: ClientReferenceInformation4.new(
    transaction_id: ''
  )
)

result = void_api.void_payment(
  id,
  body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsVoidsPost400Response1Exception`](../../doc/models/pts-v2-payments-voids-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsVoidsPost502Response1Exception`](../../doc/models/pts-v2-payments-voids-post-502-response-1-exception.md) |


# Void Capture

Refund a capture API is only used, if you have requested Capture independenlty using [/pts/v2/payments/{id}/captures]( API call. Include the capture ID in the POST request to cancel the capture.

```ruby
def void_capture(id,
                 body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The capture ID returned from a previous capture request. |
| `body` | [`VoidPaymentRequest`](../../doc/models/void-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2CapturesVoidsPost201Response`](../../doc/models/pts-v2-captures-voids-post-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = VoidPaymentRequest.new(
  client_reference_information: ClientReferenceInformation4.new(
    transaction_id: ''
  )
)

result = void_api.void_capture(
  id,
  body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CapturesVoidsPost400Response1Exception`](../../doc/models/pts-v2-captures-voids-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CapturesVoidsPost502Response1Exception`](../../doc/models/pts-v2-captures-voids-post-502-response-1-exception.md) |


# Void Refund

Include the refund ID in the POST request to cancel the refund.

```ruby
def void_refund(id,
                body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The refund ID returned from a previous refund request. |
| `body` | [`VoidPaymentRequest`](../../doc/models/void-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2RefundsVoidsPost201Response`](../../doc/models/pts-v2-refunds-voids-post-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = VoidPaymentRequest.new(
  client_reference_information: ClientReferenceInformation4.new(
    transaction_id: ''
  )
)

result = void_api.void_refund(
  id,
  body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2RefundsVoidsPost400Response1Exception`](../../doc/models/pts-v2-refunds-voids-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2RefundsVoidsPost502Response1Exception`](../../doc/models/pts-v2-refunds-voids-post-502-response-1-exception.md) |


# Void Credit

Include the credit ID in the POST request to cancel the credit.

```ruby
def void_credit(id,
                body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The credit ID returned from a previous credit request. |
| `body` | [`VoidPaymentRequest`](../../doc/models/void-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2CreditsVoidsPost201Response`](../../doc/models/pts-v2-credits-voids-post-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = VoidPaymentRequest.new(
  client_reference_information: ClientReferenceInformation4.new(
    transaction_id: ''
  )
)

result = void_api.void_credit(
  id,
  body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CreditsVoidsPost400Response1Exception`](../../doc/models/pts-v2-credits-voids-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CreditsVoidsPost502Response1Exception`](../../doc/models/pts-v2-credits-voids-post-502-response-1-exception.md) |


# Mit Void

This is to void a previous payment, capture, refund, or credit that merchant does not receive a reply(Mostly due to timeout). To use this feature/API, make sure to pass unique value to field - clientReferenceInformation -> transactionId in your payment, capture, refund, or credit API call and use same transactionId in this API request payload to reverse the payment.

```ruby
def mit_void(body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`MitVoidRequest`](../../doc/models/mit-void-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2VoidsPost200Response`](../../doc/models/pts-v2-voids-post-200-response.md).

## Example Usage

```ruby
body = MitVoidRequest.new(
  client_reference_information: ClientReferenceInformation.new(
    transaction_id: ''
  )
)

result = void_api.mit_void(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2VoidsPost400Response1Exception`](../../doc/models/pts-v2-voids-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2VoidsPost502Response1Exception`](../../doc/models/pts-v2-voids-post-502-response-1-exception.md) |

