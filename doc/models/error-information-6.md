
# Error Information 6

*This model accepts additional fields of type Object.*

## Structure

`ErrorInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | `String` | Optional | The reason of status |
| `message` | `String` | Optional | The detailed message related to the status and reason listed above. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error_information6 = ErrorInformation6.new(
  reason: 'reason0',
  message: 'message4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

