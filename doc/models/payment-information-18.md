
# Payment Information 18

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `e_wallet` | [`EWallet6`](../../doc/models/e-wallet-6.md) | Optional | - |
| `bank` | [`Bank9`](../../doc/models/bank-9.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information18 = PaymentInformation18.new(
  e_wallet: EWallet6.new(
    account_id: 'accountId4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bank: Bank9.new(
    iban: 'iban2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

