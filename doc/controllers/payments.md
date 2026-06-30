# Payments

A payment authorizes the amount for the transaction. There are a number of supported payment
instruments, such as Credit Card, Debit Card, e-Wallet, and Alternative Payments. A payment
response includes the status of the request. It also includes processor-specific information
when the request is successful and errors if unsuccessful.

```ruby
payments_api = client.payments
```

## Class Name

`PaymentsApi`

## Methods

* [Create Payment](../../doc/controllers/payments.md#create-payment)
* [Increment Auth](../../doc/controllers/payments.md#increment-auth)
* [Refresh Payment Status](../../doc/controllers/payments.md#refresh-payment-status)
* [Create Order Request](../../doc/controllers/payments.md#create-order-request)
* [Create Session Request](../../doc/controllers/payments.md#create-session-request)
* [Update Session Req](../../doc/controllers/payments.md#update-session-req)


# Create Payment

A payment authorizes the amount for the transaction. There are a number of supported payment features, such as E-commerce and Card Present - Credit Card/Debit Card, Echeck, e-Wallets, Level II/III Data, etc..

A payment response includes the status of the request. It also includes processor-specific information when the request is successful and errors if unsuccessful. See the [Payments Developer Guides Page](

Authorization can be requested with Capture, Decision Manager, Payer Authentication(3ds), and Token Creation.

```ruby
def create_payment(body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreatePaymentRequest`](../../doc/models/create-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type `Object`.

## Example Usage

```ruby
body = CreatePaymentRequest.new(
  client_reference_information: ClientReferenceInformation.new(
    code: 'TC50171_3'
  ),
  payment_information: PaymentInformation.new(
    card: Card.new(
      number: '4111111111111111',
      expiration_month: '12',
      expiration_year: '2031'
    )
  ),
  order_information: OrderInformation.new(
    amount_details: AmountDetails.new(
      total_amount: '102.21',
      currency: 'USD'
    ),
    bill_to: BillTo.new(
      first_name: 'John',
      last_name: 'Doe',
      address1: '1 Market St',
      locality: 'san francisco',
      administrative_area: 'CA',
      postal_code: '94105',
      country: 'US',
      email: 'test@cybs.com',
      phone_number: '4158880000'
    )
  )
)

result = payments_api.create_payment(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | `APIException` |
| 502 | Unexpected system error or system timeout. | `APIException` |


# Increment Auth

Use this service to authorize additional charges in a lodging or autorental transaction. Include the ID returned from the original authorization in the PATCH request to add additional charges to that authorization.

```ruby
def increment_auth(id,
                   body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The ID returned from the original authorization request. |
| `body` | [`IncrementAuthRequest`](../../doc/models/increment-auth-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2IncrementalAuthorizationPatch201Response`](../../doc/models/pts-v2-incremental-authorization-patch-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = IncrementAuthRequest.new(
  client_reference_information: ClientReferenceInformation2.new(
    code: 'TC50171_3'
  ),
  processing_information: ProcessingInformation2.new(
    authorization_options: AuthorizationOptions3.new(
      initiator: Initiator1.new(
        stored_credential_used: true
      )
    )
  ),
  order_information: OrderInformation2.new(
    amount_details: AmountDetails3.new(
      additional_amount: '22.49',
      currency: 'USD'
    )
  ),
  merchant_information: MerchantInformation2.new(
    transaction_local_date_time: '20191002080000'
  ),
  travel_information: TravelInformation1.new(
    duration: '4'
  )
)

result = payments_api.increment_auth(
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
| 400 | Invalid request. | [`PtsV2IncrementalAuthorizationPatch400Response1Exception`](../../doc/models/pts-v2-incremental-authorization-patch-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2IncrementalAuthorizationPatch502Response1Exception`](../../doc/models/pts-v2-incremental-authorization-patch-502-response-1-exception.md) |


# Refresh Payment Status

Checks and updates the payment status

```ruby
def refresh_payment_status(id,
                           body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The payment id whose status needs to be checked and updated. |
| `body` | [`RefreshPaymentStatusRequest`](../../doc/models/refresh-payment-status-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2PaymentsPost201Response1`](../../doc/models/pts-v2-payments-post-201-response-1.md).

## Example Usage

```ruby
id = 'id0'

body = RefreshPaymentStatusRequest.new

result = payments_api.refresh_payment_status(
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
| 400 | Invalid request. | [`PtsV2PaymentsPost400Response11Exception`](../../doc/models/pts-v2-payments-post-400-response-11-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsPost502Response11Exception`](../../doc/models/pts-v2-payments-post-502-response-11-exception.md) |


# Create Order Request

Create a Payment Order Request

```ruby
def create_order_request(id,
                         body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | Request identifier number for the order request. |
| `body` | [`OrderPaymentRequest`](../../doc/models/order-payment-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2PaymentsOrderPost201Response`](../../doc/models/pts-v2-payments-order-post-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = OrderPaymentRequest.new

result = payments_api.create_order_request(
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
| 400 | Invalid request. | [`PtsV2PaymentsPost400Response11Exception`](../../doc/models/pts-v2-payments-post-400-response-11-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsPost502Response11Exception`](../../doc/models/pts-v2-payments-post-502-response-11-exception.md) |


# Create Session Request

Create Alternative Payments Sessions Request

```ruby
def create_session_request(body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateSessionReq`](../../doc/models/create-session-req.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2PaymentsPost201Response2`](../../doc/models/pts-v2-payments-post-201-response-2.md).

## Example Usage

```ruby
body = CreateSessionReq.new

result = payments_api.create_session_request(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2PaymentsPost400Response11Exception`](../../doc/models/pts-v2-payments-post-400-response-11-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsPost502Response11Exception`](../../doc/models/pts-v2-payments-post-502-response-11-exception.md) |


# Update Session Req

Update Alternative Payments Sessions Request

```ruby
def update_session_req(id,
                       body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The payment ID. This ID is returned from a previous payment request. |
| `body` | [`CreateSessionRequest`](../../doc/models/create-session-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2PaymentsPost201Response2`](../../doc/models/pts-v2-payments-post-201-response-2.md).

## Example Usage

```ruby
id = 'id0'

body = CreateSessionRequest.new

result = payments_api.update_session_req(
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
| 400 | Invalid request. | [`PtsV2PaymentsPost400Response11Exception`](../../doc/models/pts-v2-payments-post-400-response-11-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2PaymentsPost502Response11Exception`](../../doc/models/pts-v2-payments-post-502-response-11-exception.md) |

