
# Payment Information 22

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `card` | [`Card10`](../../doc/models/card-10.md) | Optional | - |
| `bank` | [`Bank11`](../../doc/models/bank-11.md) | Optional | - |
| `e_wallet` | [`EWallet9`](../../doc/models/e-wallet-9.md) | Optional | - |
| `options` | [`Options1`](../../doc/models/options-1.md) | Optional | - |
| `payment_type` | [`PaymentType`](../../doc/models/payment-type.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information22 = PaymentInformation22.new(
  card: Card10.new(
    number: 'number6',
    expiration_month: 'expirationMonth4',
    expiration_year: 'expirationYear0',
    type: 'type4',
    security_code: 'securityCode2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bank: Bank11.new(
    swift_code: 'swiftCode0',
    account: Account12.new(
      number: 'number8',
      iban: 'iban4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  e_wallet: EWallet9.new(
    funding_source: 'fundingSource2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  options: Options1.new(
    id: 'id2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_type: PaymentType.new(
    name: 'name6',
    sub_type_name: 'subTypeName0',
    method: Method.new(
      name: 'name6',
      type: 'type4',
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

