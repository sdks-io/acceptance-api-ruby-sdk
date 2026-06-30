
# Merchant Information 16

*This model accepts additional fields of type Object.*

## Structure

`MerchantInformation16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_descriptor` | [`MerchantDescriptor11`](../../doc/models/merchant-descriptor-11.md) | Optional | - |
| `cancel_url` | `String` | Optional | customer would be redirected to this url based on the decision of the transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `success_url` | `String` | Optional | customer would be redirected to this url based on the decision of the transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_information16 = MerchantInformation16.new(
  merchant_descriptor: MerchantDescriptor11.new(
    name: 'name2',
    email: 'email4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  cancel_url: 'cancelUrl8',
  success_url: 'successUrl2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

