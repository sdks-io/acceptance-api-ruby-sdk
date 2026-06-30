
# Error 1

*This model accepts additional fields of type Object.*

## Structure

`Error1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- forbidden |
| `message` | `String` | Optional, Read-only | The detailed message related to the type. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error1 = Error1.new(
  type: 'type8',
  message: 'message8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

