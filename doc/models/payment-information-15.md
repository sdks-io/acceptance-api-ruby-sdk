
# Payment Information 15

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_type` | [`PaymentType12`](../../doc/models/payment-type-12.md) | Optional | - |
| `e_wallet` | [`EWallet5`](../../doc/models/e-wallet-5.md) | Optional | - |
| `customer` | [`Customer10`](../../doc/models/customer-10.md) | Optional | - |
| `bank` | [`Bank6`](../../doc/models/bank-6.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information15 = PaymentInformation15.new(
  payment_type: PaymentType12.new(
    method: Method12.new(
      type: 'type4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  e_wallet: EWallet5.new(
    name: 'name4',
    funding_source: 'fundingSource2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  customer: Customer10.new(
    customer_id: 'customerId4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bank: Bank6.new(
    account: Account8.new(
      iban_suffix: 'ibanSuffix8',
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

