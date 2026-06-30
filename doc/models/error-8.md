
# Error 8

*This model accepts additional fields of type Object.*

## Structure

`Error8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- notAvailable |
| `message` | `String` | Optional, Read-only | The detailed message related to the type. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error8 = Error8.new(
  type: 'type0',
  message: 'message0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

