
# Merchant Information 18

*This model accepts additional fields of type Object.*

## Structure

`MerchantInformation18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_descriptor` | [`MerchantDescriptor13`](../../doc/models/merchant-descriptor-13.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_information18 = MerchantInformation18.new(
  merchant_descriptor: MerchantDescriptor13.new(
    alternate_name: 'alternateName0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

