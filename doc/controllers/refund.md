# Refund

A refund is a follow-on transaction that uses the ID returned from either a payment or capture request.

```ruby
refund_api = client.refund
```

## Class Name

`RefundApi`

## Methods

* [Refund Payment](../../doc/controllers/refund.md#refund-payment)
* [Refund Capture](../../doc/controllers/refund.md#refund-capture)


# Refund Payment

Refund a Payment API is only used, if you have requested Authorization and Capture together in [/pts/v2/payments]( API call. Include the payment ID in the POST request to refund the payment amount.

```ruby
def refund_payment(id,
                   body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The payment ID. This ID is returned from a previous payment request. |
| `body` | [`RefundPaymentRequest`](../../doc/models/refund-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2PaymentsRefundPost201Response`](../../doc/models/pts-v2-payments-refund-post-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = RefundPaymentRequest.new(
  client_reference_information: ClientReferenceInformation10.new(
    code: 'Testing-VDP-Payments-Refund'
  ),
  order_information: OrderInformation8.new(
    amount_details: AmountDetails9.new(
      total_amount: '102.21',
      currency: 'USD'
    )
  )
)

result = refund_api.refund_payment(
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
| 400 | Invalid request. | [`PtsV2PaymentsRefundPost400Response1Exception`](../../doc/models/pts-v2-payments-refund-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsRefundPost502Response1Exception`](../../doc/models/pts-v2-payments-refund-post-502-response-1-exception.md) |


# Refund Capture

Refund a capture API is only used, if you have requested Capture independenlty using [/pts/v2/payments/{id}/captures]( API call. Include the capture ID in the POST request to refund the captured amount.

```ruby
def refund_capture(id,
                   body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The capture ID. This ID is returned from a previous capture request. |
| `body` | [`RefundPaymentRequest`](../../doc/models/refund-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2CapturesRefundsPost201Response`](../../doc/models/pts-v2-captures-refunds-post-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = RefundPaymentRequest.new(
  client_reference_information: ClientReferenceInformation10.new(
    code: 'Testing-VDP-Payments-Refund'
  ),
  order_information: OrderInformation8.new(
    amount_details: AmountDetails9.new(
      total_amount: '102.21',
      currency: 'USD'
    )
  )
)

result = refund_api.refund_capture(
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
| 400 | Invalid request. | [`PtsV2CapturesRefundsPost400Response1Exception`](../../doc/models/pts-v2-captures-refunds-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CapturesRefundsPost502Response1Exception`](../../doc/models/pts-v2-captures-refunds-post-502-response-1-exception.md) |

