
# Merchant Information 17

*This model accepts additional fields of type Object.*

## Structure

`MerchantInformation17`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_descriptor` | [`MerchantDescriptor11`](../../doc/models/merchant-descriptor-11.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_information17 = MerchantInformation17.new(
  merchant_descriptor: MerchantDescriptor11.new(
    name: 'name2',
    email: 'email4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

