
# Modify Billing Agreement

*This model accepts additional fields of type Object.*

## Structure

`ModifyBillingAgreement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agreement_information` | [`AgreementInformation8`](../../doc/models/agreement-information-8.md) | Optional | - |
| `client_reference_information` | [`ClientReferenceInformation28`](../../doc/models/client-reference-information-28.md) | Optional | - |
| `aggregator_information` | [`AggregatorInformation5`](../../doc/models/aggregator-information-5.md) | Optional | - |
| `consumer_authentication_information` | [`ConsumerAuthenticationInformation2`](../../doc/models/consumer-authentication-information-2.md) | Optional | - |
| `device_information` | [`DeviceInformation5`](../../doc/models/device-information-5.md) | Optional | - |
| `installment_information` | [`InstallmentInformation4`](../../doc/models/installment-information-4.md) | Optional | - |
| `merchant_information` | [`MerchantInformation11`](../../doc/models/merchant-information-11.md) | Optional | - |
| `order_information` | [`OrderInformation20`](../../doc/models/order-information-20.md) | Optional | - |
| `payment_information` | [`PaymentInformation16`](../../doc/models/payment-information-16.md) | Optional | - |
| `processing_information` | [`ProcessingInformation20`](../../doc/models/processing-information-20.md) | Optional | - |
| `buyer_information` | [`BuyerInformation7`](../../doc/models/buyer-information-7.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
modify_billing_agreement = ModifyBillingAgreement.new(
  agreement_information: AgreementInformation8.new(
    id: 'G8UD2OKG49UW',
    e_sign_indicator: 'y',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  client_reference_information: ClientReferenceInformation28.new(
    code: 'TC84105-1',
    reconciliation_id: 'reconciliationId2',
    paused_request_id: 'pausedRequestId2',
    transaction_id: 'transactionId6',
    comments: 'comments2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  aggregator_information: AggregatorInformation5.new(
    name: 'aggregatorname',
    sub_merchant: SubMerchant.new(
      card_acceptor_id: 'cardAcceptorId0',
      id: 'id6',
      name: 'rupay',
      address1: 'address16',
      locality: 'locality4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  consumer_authentication_information: ConsumerAuthenticationInformation2.new(
    authentication_transaction_context_id: '100000000000000000000000025253',
    cavv: 'cavv2',
    transaction_token: 'AxjzbwSTcz9aHyOIL490/949UafAxfvksgAxHXa2/+xcVZ0CtA+AbkvF',
    xid: 'xid4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  device_information: DeviceInformation5.new(
    http_accept_browser_value: 'http',
    ip_address: '10.10.10.10',
    user_agent_browser_value: 'safari',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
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
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

