
# Payment Information 20

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation20`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_type` | [`PaymentType1`](../../doc/models/payment-type-1.md) | Optional | - |
| `e_wallet` | [`EWallet7`](../../doc/models/e-wallet-7.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information20 = PaymentInformation20.new(
  payment_type: PaymentType1.new(
    method: Method1.new(
      name: 'name6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  e_wallet: EWallet7.new(
    account_id: 'accountId4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

