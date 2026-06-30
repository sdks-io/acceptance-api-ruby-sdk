# Reversal

An authorization reversal releases the hold that the payment placed on the customer’s funds.

```ruby
reversal_api = client.reversal
```

## Class Name

`ReversalApi`

## Methods

* [Auth Reversal](../../doc/controllers/reversal.md#auth-reversal)
* [Mit Reversal](../../doc/controllers/reversal.md#mit-reversal)


# Auth Reversal

Include the payment ID in the POST request to reverse the payment amount.

```ruby
def auth_reversal(id,
                  body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The payment ID returned from a previous payment request. |
| `body` | [`AuthReversalRequest`](../../doc/models/auth-reversal-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2PaymentsReversalsPost201Response`](../../doc/models/pts-v2-payments-reversals-post-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = AuthReversalRequest.new(
  client_reference_information: ClientReferenceInformation4.new(
    code: 'TC50171_3',
    transaction_id: 'code'
  ),
  reversal_information: ReversalInformation.new(
    amount_details: AmountDetails5.new(
      total_amount: '102.21'
    ),
    reason: 'testing'
  )
)

result = reversal_api.auth_reversal(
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
| 400 | Invalid request. | [`PtsV2PaymentsReversalsPost400Response1Exception`](../../doc/models/pts-v2-payments-reversals-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsReversalsPost502Response1Exception`](../../doc/models/pts-v2-payments-reversals-post-502-response-1-exception.md) |


# Mit Reversal

This is to reverse a previous payment that merchant does not receive a reply(Mostly due to Timeout). To use this feature/API, make sure to pass unique value to field - clientReferenceInformation -> transactionId in [/pts/v2/payments]( API call and use same transactionId in this API request payload to reverse the payment.

```ruby
def mit_reversal(body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`MitReversalRequest`](../../doc/models/mit-reversal-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2ReversalsPost201Response`](../../doc/models/pts-v2-reversals-post-201-response.md).

## Example Usage

```ruby
body = MitReversalRequest.new(
  client_reference_information: ClientReferenceInformation.new(
    transaction_id: ''
  ),
  reversal_information: ReversalInformation.new(
    amount_details: AmountDetails5.new(
      total_amount: '102.21'
    ),
    reason: 'testing'
  )
)

result = reversal_api.mit_reversal(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2ReversalsPost400Response1Exception`](../../doc/models/pts-v2-reversals-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2ReversalsPost502Response1Exception`](../../doc/models/pts-v2-reversals-post-502-response-1-exception.md) |

