
# Error 2

*This model accepts additional fields of type Object.*

## Structure

`Error2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- instrumentIdentifierDeletionError<br>- tokenIdConflict<br>- conflict |
| `message` | `String` | Optional, Read-only | The detailed message related to the type. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error2 = Error2.new(
  type: 'type6',
  message: 'message4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

