
# Payment Information 30

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation30`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenized_payment_method` | [`TokenizedPaymentMethod4`](../../doc/models/tokenized-payment-method-4.md) | Optional | - |
| `e_wallet` | [`EWallet13`](../../doc/models/e-wallet-13.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information30 = PaymentInformation30.new(
  tokenized_payment_method: TokenizedPaymentMethod4.new(
    id: 'id0',
    usage_type: 'usageType0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  e_wallet: EWallet13.new(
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

