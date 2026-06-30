
# Point of Sale Information 2

*This model accepts additional fields of type Object.*

## Structure

`PointOfSaleInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emv` | [`Emv2`](../../doc/models/emv-2.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
point_of_sale_information2 = PointOfSaleInformation2.new(
  emv: Emv2.new(
    tags: 'tags4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

