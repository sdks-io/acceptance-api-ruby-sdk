# Credit

A credit is a stand-alone transaction that is not linked to any previous transactions. It takes money from
your merchant bank account and returns it to the customer.

```ruby
credit_api = client.credit
```

## Class Name

`CreditApi`


# Create Credit

POST to the credit resource to credit funds to a specified credit card.

```ruby
def create_credit(body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCreditRequest`](../../doc/models/create-credit-request.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2CreditsPost201Response`](../../doc/models/pts-v2-credits-post-201-response.md).

## Example Usage

```ruby
body = CreateCreditRequest.new(
  client_reference_information: ClientReferenceInformation.new(
    code: '12345678'
  ),
  payment_information: PaymentInformation5.new(
    card: Card4.new(
      number: '4111111111111111',
      expiration_month: '03',
      expiration_year: '2031',
      type: '001'
    )
  ),
  order_information: OrderInformation8.new(
    amount_details: AmountDetails9.new(
      total_amount: '200',
      currency: 'usd'
    ),
    bill_to: BillTo2.new(
      first_name: 'Test',
      last_name: 'test',
      address1: 'test',
      locality: 'Ann Arbor',
      administrative_area: 'MI',
      postal_code: '48104-2201',
      country: 'US',
      email: 'test@cybs.com',
      phone_number: '9999999999'
    )
  )
)

result = credit_api.create_credit(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CreditsPost400Response1Exception`](../../doc/models/pts-v2-credits-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CreditsPost502Response1Exception`](../../doc/models/pts-v2-credits-post-502-response-1-exception.md) |

