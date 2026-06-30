# Capture

When you are ready to fulfill a customer’s order and transfer funds from the customer’s
bank to your bank, capture the payment for that order.

```ruby
capture_api = client.capture
```

## Class Name

`CaptureApi`


# Capture Payment

Include the payment ID in the POST request to capture the payment amount.

```ruby
def capture_payment(id,
                    body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The payment ID returned from a previous payment request. This ID links the capture to the payment. |
| `body` | [`CapturePaymentRequest`](../../doc/models/capture-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2PaymentsCapturesPost201Response`](../../doc/models/pts-v2-payments-captures-post-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = CapturePaymentRequest.new(
  client_reference_information: ClientReferenceInformation.new(
    code: 'TC50171_3'
  ),
  order_information: OrderInformation6.new(
    amount_details: AmountDetails9.new(
      total_amount: '102.21',
      currency: 'USD'
    )
  )
)

result = capture_api.capture_payment(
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
| 400 | Invalid request. | [`PtsV2PaymentsCapturesPost400Response1Exception`](../../doc/models/pts-v2-payments-captures-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsCapturesPost502Response1Exception`](../../doc/models/pts-v2-payments-captures-post-502-response-1-exception.md) |

