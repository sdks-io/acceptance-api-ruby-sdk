
# Error Information 2

*This model accepts additional fields of type Object.*

## Structure

`ErrorInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | `String` | Optional | - |
| `message` | `String` | Optional | - |
| `details` | [`Array[Detail15]`](../../doc/models/detail-15.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error_information2 = ErrorInformation2.new(
  reason: 'reason0',
  message: 'message4',
  details: [
    Detail15.new(
      field: 'field4',
      message: 'message0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Detail15.new(
      field: 'field4',
      message: 'message0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Detail15.new(
      field: 'field4',
      message: 'message0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

