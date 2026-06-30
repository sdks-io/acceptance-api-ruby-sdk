
# Intimate Billing Agreement

*This model accepts additional fields of type Object.*

## Structure

`IntimateBillingAgreement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation`](../../doc/models/client-reference-information.md) | Optional | - |
| `installment_information` | [`InstallmentInformation4`](../../doc/models/installment-information-4.md) | Optional | - |
| `merchant_information` | [`MerchantInformation11`](../../doc/models/merchant-information-11.md) | Optional | - |
| `order_information` | [`OrderInformation20`](../../doc/models/order-information-20.md) | Optional | - |
| `payment_information` | [`PaymentInformation16`](../../doc/models/payment-information-16.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
intimate_billing_agreement = IntimateBillingAgreement.new(
  client_reference_information: ClientReferenceInformation.new(
    code: 'code4',
    reconciliation_id: 'reconciliationId2',
    paused_request_id: 'pausedRequestId2',
    transaction_id: 'transactionId6',
    comments: 'comments2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  installment_information: InstallmentInformation4.new(
    alert_preference: 'SMS',
    first_installment_date: '2111',
    identifier: '1000000000',
    last_installment_date: '3110',
    max_amount: '1000',
    min_amount: '100',
    payment_type: '1',
    preferred_day: '1',
    sequence: 2,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  merchant_information: MerchantInformation11.new(
    merchant_descriptor: MerchantDescriptor6.new(
      postal_code: 'postalCode4',
      contact: 'contact0',
      locality: 'locality2',
      name: 'name2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    category_code: 8999,
    administrative_area: 'administrativeArea0',
    transaction_local_date_time: '20211216124549',
    cancel_url: 'cancelUrl8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  order_information: OrderInformation20.new(
    amount_details: AmountDetails5.new(
      total_amount: '00',
      currency: 'INR',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    bill_to: BillTo7.new(
      address1: 'address16',
      address2: 'address20',
      administrative_area: 'administrativeArea4',
      building_number: 'buildingNumber8',
      company: 'company8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_information: PaymentInformation16.new(
    card: Card7.new(
      expiration_month: '12',
      expiration_year: '2031',
      number: '5082302886091',
      security_code: '123',
      type: '061',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    tokenized_card: TokenizedCard5.new(
      cryptogram: 'cryptogram0',
      expiration_month: 'expirationMonth0',
      expiration_year: 'expirationYear4',
      number: 'number2',
      transaction_type: 'transactionType4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    payment_type: PaymentType13.new(
      method: Method13.new(
        name: 'name6',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      name: 'name6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    bank: Bank7.new(
      account: Account9.new(
        number: 'number8',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      iban: 'iban2',
      swift_code: 'swiftCode0',
      scheme: 'scheme8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

