# Billing Agreements

A billingAgreement is a stand-alone transaction that is not linked to any previous transactions. It takes money from
your merchant bank account and returns it to the customer.

```ruby
billing_agreements_api = client.billing_agreements
```

## Class Name

`BillingAgreementsApi`

## Methods

* [Billing Agreements Registration](../../doc/controllers/billing-agreements.md#billing-agreements-registration)
* [Billing Agreements De Registration](../../doc/controllers/billing-agreements.md#billing-agreements-de-registration)
* [Billing Agreements Intimation](../../doc/controllers/billing-agreements.md#billing-agreements-intimation)


# Billing Agreements Registration

#### Standing Instruction:

Standing Instruction with or without Token. Transaction amount in case First payment is coming along with registration. Only 2 decimal places allowed

#### Create Mandate:

You can create a mandate through the direct debit mandate flow.
Possible create mandate status values:

- Pending—the create mandate request was successfully processed.
- Failed—the create mandate request was not accepted.

#### Import Mandate:

In the Bacs scheme, a mandate is created with a status of active. Direct debit collections can be made against it immediately.
You can import a mandate to the Visa Acceptance database when:

- You have existing customers with signed, active mandates
- You manage mandates outside of Visa Acceptance.

When you import an existing mandate to the Visa Acceptance database, provide a unique value for the mandate ID or the request results in an error.
If an import mandate request is not accepted, the import mandate status value is failed.

```ruby
def billing_agreements_registration(body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateBillingAgreement`](../../doc/models/create-billing-agreement.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2CreateBillingAgreementPost201Response`](../../doc/models/pts-v2-create-billing-agreement-post-201-response.md).

## Example Usage

```ruby
body = CreateBillingAgreement.new

result = billing_agreements_api.billing_agreements_registration(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`PtsV2CreateBillingAgreementPost400Response1Exception`](../../doc/models/pts-v2-create-billing-agreement-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CreateBillingAgreementPost502Response1Exception`](../../doc/models/pts-v2-create-billing-agreement-post-502-response-1-exception.md) |


# Billing Agreements De Registration

#### Standing Instruction:

Standing Instruction with or without Token.

#### Revoke Mandate:

When you revoke a mandate, any pending direct debits linked to that mandate are canceled. No notifications are sent.
When you revoke a mandate with no pending direct debits, the Bacs scheme or customer’s bank notify you of any subsequent direct debit events.
When you revoke a mandate, you cannot send a direct debit request using the mandate ID. Customer payments cannot be made against a revoked mandate.
You can revoke a mandate when the customer:

- Requests that you revoke the mandate.
- Closes their account with you.
  Possible revoke mandate status values -
- Revoked—the revoke mandate request was successfully processed.
- Failed—the revoke mandate request was not accepted.

#### Update Mandate:

In most cases, the account details of an existing mandate cannot be updated in the Bacs schema,
except by creating a new mandate. However, some very limited customer information, like name and address,
can be updated to the mandate without needing to revoke it first

#### Mandate Status:

After the customer signs the mandate, request that the mandate status service verify the mandate status.
Possible mandate status values:

- Active—the mandate is successfully created. A direct debit can be sent for this mandate ID.
- Pending—a pending mandate means the mandate is not yet signed.
- Failed—the customer did not authenticate.
- Expired—the deadline to create the mandate passed.
- Revoked—the mandate is cancelled.

#### Paypal Billing Agreement:

A billing agreement is set up between PayPal and your customer.
When you collect the details of a customer’s billing agreement, you are able to bill that customer without requiring an authorization for each payment.
You can bill the customer at the same time you process their PayPal Express checkout order, which simplifies your business processes.

```ruby
def billing_agreements_de_registration(id,
                                       body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | ID for de-registration or cancellation of Billing Agreement |
| `body` | [`ModifyBillingAgreement`](../../doc/models/modify-billing-agreement.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2ModifyBillingAgreementPost201Response`](../../doc/models/pts-v2-modify-billing-agreement-post-201-response.md).

## Example Usage

```ruby
id = 'id0'

body = ModifyBillingAgreement.new(
  agreement_information: AgreementInformation8.new(
    id: 'G8UD2OKG49UW',
    e_sign_indicator: 'y'
  ),
  client_reference_information: ClientReferenceInformation28.new(
    code: 'TC84105-1'
  ),
  aggregator_information: AggregatorInformation5.new(
    name: 'aggregatorname',
    sub_merchant: SubMerchant.new(
      name: 'rupay'
    )
  ),
  consumer_authentication_information: ConsumerAuthenticationInformation2.new(
    authentication_transaction_context_id: '100000000000000000000000025253',
    transaction_token: 'AxjzbwSTcz9aHyOIL490/949UafAxfvksgAxHXa2/+xcVZ0CtA+AbkvF'
  ),
  device_information: DeviceInformation5.new(
    http_accept_browser_value: 'http',
    ip_address: '10.10.10.10',
    user_agent_browser_value: 'safari'
  ),
  installment_information: InstallmentInformation4.new(
    identifier: '1000000',
    payment_type: '1'
  ),
  merchant_information: MerchantInformation11.new(
    cancel_url: 'https://www.valid.merchant.redirect.url.from.request.html?actioncancel',
    success_url: 'https://www.valid.merchant.redirect.url.from.request.html?actionsuccess',
    failure_url: 'https://www.valid.merchant.redirect.url.from.request.html?actionfailure'
  ),
  order_information: OrderInformation20.new(
    amount_details: AmountDetails5.new(
      total_amount: '100.00',
      currency: 'INR'
    ),
    bill_to: BillTo7.new(
      address1: '808 Metro Blvd',
      address2: 'Suite A101',
      administrative_area: 'CA',
      company: 'Visa Acceptance Trading Inc.',
      country: 'US',
      county: 'San Francisco',
      district: 'SF',
      email: 'srbuyeroffice@cybs.com',
      first_name: 'Comet',
      middle_name: 'Foster',
      last_name: 'Bowditch',
      locality: 'San Francisco',
      phone_number: '16501234567',
      postal_code: '944041234',
      title: 'Senior Buyer'
    )
  ),
  payment_information: PaymentInformation16.new(
    card: Card7.new(
      expiration_month: '12',
      expiration_year: '2031',
      number: '5082794233463',
      security_code: '123',
      type: '061'
    ),
    payment_type: PaymentType13.new(
      method: Method13.new(
        name: 'SENTENIAL'
      ),
      name: 'directDebitBacs'
    ),
    bank: Bank7.new(
      account: Account9.new(
        number: '1234567890ABCDEFGHIJ0123456789'
      ),
      iban: 'NL51ABNC1122334455',
      swift_code: 'ABNCNL2AGMK',
      scheme: 'bacs'
    )
  ),
  processing_information: ProcessingInformation20.new(
    commerce_indicator: 'rpy',
    action_list: [
      'UPDATE_AGREEMENT'
    ]
  ),
  buyer_information: BuyerInformation7.new(
    date_of_birth: '19990101',
    gender: 'F',
    language: 'en'
  )
)

result = billing_agreements_api.billing_agreements_de_registration(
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
| 400 | Invalid request. | [`PtsV2ModifyBillingAgreementPost400Response1Exception`](../../doc/models/pts-v2-modify-billing-agreement-post-400-response-1-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2ModifyBillingAgreementPost502Response1Exception`](../../doc/models/pts-v2-modify-billing-agreement-post-502-response-1-exception.md) |


# Billing Agreements Intimation

Standing Instruction with or without Token.

```ruby
def billing_agreements_intimation(id,
                                  body)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | ID for intimation of Billing Agreement |
| `body` | [`IntimateBillingAgreement`](../../doc/models/intimate-billing-agreement.md) | Body, Required | - |

## Response Type

**201**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV2CreditsPost201Response1`](../../doc/models/pts-v2-credits-post-201-response-1.md).

## Example Usage

```ruby
id = 'id0'

body = IntimateBillingAgreement.new(
  installment_information: InstallmentInformation4.new(
    alert_preference: 'SMS',
    first_installment_date: '2111',
    identifier: '1000000000',
    last_installment_date: '3110',
    max_amount: '1000',
    min_amount: '100',
    payment_type: '1',
    preferred_day: '1',
    sequence: 2
  ),
  merchant_information: MerchantInformation11.new(
    transaction_local_date_time: '20211216124549'
  ),
  order_information: OrderInformation20.new(
    amount_details: AmountDetails5.new(
      total_amount: '00',
      currency: 'INR'
    )
  ),
  payment_information: PaymentInformation16.new(
    card: Card7.new(
      expiration_month: '12',
      expiration_year: '2031',
      number: '5082302886091',
      security_code: '123',
      type: '061'
    )
  )
)

result = billing_agreements_api.billing_agreements_intimation(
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
| 400 | Invalid request. | [`PtsV2CreditsPost400Response21Exception`](../../doc/models/pts-v2-credits-post-400-response-21-exception.md) |
| 502 | Unexpected system error or system timeout. | [`PtsV2CreditsPost502Response21Exception`](../../doc/models/pts-v2-credits-post-502-response-21-exception.md) |

