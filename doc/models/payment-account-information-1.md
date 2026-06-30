
# Payment Account Information 1

*This model accepts additional fields of type Object.*

## Structure

`PaymentAccountInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `card` | [`Card15`](../../doc/models/card-15.md) | Optional | - |
| `features` | [`Features`](../../doc/models/features.md) | Optional | - |
| `network` | [`Network`](../../doc/models/network.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_account_information1 = PaymentAccountInformation1.new(
  card: Card15.new(
    type: 'type4',
    brand_name: 'brandName8',
    currency: 'currency6',
    max_length: 'maxLength4',
    credential_type: 'credentialType4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  features: Features.new(
    account_funding_source: 'accountFundingSource0',
    account_funding_source_sub_type: 'accountFundingSourceSubType6',
    card_product: 'cardProduct8',
    message_type: 'messageType6',
    acceptance_level: 'acceptanceLevel8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  network: Network.new(
    id: 'id4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

