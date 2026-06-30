
# Error Information 17

*This model accepts additional fields of type Object.*

## Structure

`ErrorInformation17`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | `String` | Optional | The reason of the status. |
| `message` | `String` | Optional | The detail message related to the status and reason listed above. |
| `details` | [`Array[Detail27]`](../../doc/models/detail-27.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error_information17 = ErrorInformation17.new(
  reason: 'reason6',
  message: 'message2',
  details: [
    Detail27.new(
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

