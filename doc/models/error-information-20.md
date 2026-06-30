
# Error Information 20

*This model accepts additional fields of type Object.*

## Structure

`ErrorInformation20`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | `String` | Optional | 1-word description of why a request succeeded or failed. |
| `message` | `String` | Optional | The user-facing description for why a request succeeded or failed. |
| `details` | [`Array[Detail]`](../../doc/models/detail.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error_information20 = ErrorInformation20.new(
  reason: 'reason0',
  message: 'message4',
  details: [
    Detail.new(
      field: 'field4',
      reason: 'reason6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Detail.new(
      field: 'field4',
      reason: 'reason6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Detail.new(
      field: 'field4',
      reason: 'reason6',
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

