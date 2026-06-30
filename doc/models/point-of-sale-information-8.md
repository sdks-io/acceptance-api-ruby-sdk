
# Point of Sale Information 8

*This model accepts additional fields of type Object.*

## Structure

`PointOfSaleInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emv` | [`Emv6`](../../doc/models/emv-6.md) | Optional | - |
| `terminal_category` | `String` | Optional | Indicates the type of terminal.<br><br>Possible values:<br><br>- `AFD`: Automated Fuel Dispenser<br><br>**Constraints**: *Maximum Length*: `3` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
point_of_sale_information8 = PointOfSaleInformation8.new(
  emv: Emv6.new(
    tags: 'tags4',
    fallback: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  terminal_category: 'terminalCategory8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

