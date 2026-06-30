
# Error

*This model accepts additional fields of type Object.*

## Structure

`Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- invalidHeaders<br>- missingHeaders<br>- invalidFields<br>- missingFields<br>- unsupportedPaymentMethodModification<br>- invalidCombination |
| `message` | `String` | Optional, Read-only | The detailed message related to the type. |
| `details` | [`Array[Detail40]`](../../doc/models/detail-40.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error = Error.new(
  type: 'type6',
  message: 'message4',
  details: [
    Detail40.new(
      name: 'name0',
      location: 'location4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Detail40.new(
      name: 'name0',
      location: 'location4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Detail40.new(
      name: 'name0',
      location: 'location4',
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

