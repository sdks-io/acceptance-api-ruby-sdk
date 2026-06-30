
# Payment Information 26

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_type` | [`PaymentType19`](../../doc/models/payment-type-19.md) | Optional | - |
| `tokenized_payment_method` | [`TokenizedPaymentMethod2`](../../doc/models/tokenized-payment-method-2.md) | Optional | - |
| `industry_type` | `String` | Optional | Indicates the industry type. Possible Values:<br><br>- “Events”<br>- "Ticketing"<br>- "Fuel"<br>- "GAMING"<br>- "DIGITAL GOODS"<br>- "TELCO"<br>- "Token Service Providers"<br>- "Gambling"<br>- "CFDs"<br>- "car rental"<br>- "hotel"<br>- "transportation"<br>- "travel package"<br>- "Cruise Line"<br>- "P2P"<br>- "Retail"<br>- "Food"<br>- "Groceries"<br>- "Ride Sharing"<br>- "Taxi"<br>- "Remittance"<br>- "Crypto"<br>- "Marketplaces" |
| `e_wallet` | [`EWallet13`](../../doc/models/e-wallet-13.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information26 = PaymentInformation26.new(
  payment_type: PaymentType19.new(
    name: 'name6',
    method: Method19.new(
      name: 'name6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  tokenized_payment_method: TokenizedPaymentMethod2.new(
    description: 'description0',
    usage_pattern: 'usagePattern8',
    usage_type: 'usageType0',
    allow_multiple_tokens: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  industry_type: 'industryType8',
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

