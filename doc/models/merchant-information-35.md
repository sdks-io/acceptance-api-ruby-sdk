
# Merchant Information 35

*This model accepts additional fields of type Object.*

## Structure

`MerchantInformation35`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_descriptor` | [`MerchantDescriptor30`](../../doc/models/merchant-descriptor-30.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_information35 = MerchantInformation35.new(
  merchant_descriptor: MerchantDescriptor30.new(
    name: 'name2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

