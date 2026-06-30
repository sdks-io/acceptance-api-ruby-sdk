
# Payment Information 21

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `e_wallet` | [`EWallet8`](../../doc/models/e-wallet-8.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information21 = PaymentInformation21.new(
  e_wallet: EWallet8.new(
    account_id: 'accountId4',
    funding_source: 'fundingSource2',
    funding_source_sale: 'fundingSourceSale0',
    user_name: 'userName6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

