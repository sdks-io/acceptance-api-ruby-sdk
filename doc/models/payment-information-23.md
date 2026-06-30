
# Payment Information 23

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation23`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `e_wallet` | [`EWallet10`](../../doc/models/e-wallet-10.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information23 = PaymentInformation23.new(
  e_wallet: EWallet10.new(
    funding_source: 'fundingSource2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

