
# Error 4

*This model accepts additional fields of type Object.*

## Structure

`Error4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- internalError |
| `message` | `String` | Optional, Read-only | The detailed message related to the type. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error4 = Error4.new(
  type: 'type0',
  message: 'message0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

