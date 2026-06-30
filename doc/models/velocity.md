
# Velocity

*This model accepts additional fields of type Object.*

## Structure

`Velocity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `morphing` | [`Array[Morphing]`](../../doc/models/morphing.md) | Optional | List of information codes triggered by the order. These information codes were generated when you created the order and product velocity rules and are returned so that you can associate them with the rules.<br><br>Returned by scoring service. |
| `address` | `Array[String]` | Optional | **Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
velocity = Velocity.new(
  morphing: [
    Morphing.new(
      count: 234,
      field_name: 'fieldName4',
      information_code: 'informationCode8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Morphing.new(
      count: 234,
      field_name: 'fieldName4',
      information_code: 'informationCode8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  address: [
    'address0'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

